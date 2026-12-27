# 0097 — Uma sonda de health por microsserviço, por dentro do cluster

**Status:** aceita · **Domínio:** Observabilidade · SRE · **Data:** 27/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 27/12, depois do [PR #38](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/38), as seis sondas responderam 200 no cluster, sem nenhuma falha nos primeiros 5 minutos. A leitura de uma queda foi vista só com dados simulados

## Contexto

O dashboard do Blackbox ([0096](0096-dashboard-do-blackbox-com-um-row-por-endereco.md)) nasceu com um endereço só, o `/donations/health`, testado por duas sondas. Faltava escolher os outros.

A primeira proposta foi uma rota pública de cada serviço, como `/ngos` e `/totais/causas`. O usuário não quis testar cada endpoint: o Blackbox deve mostrar uma queda geral. Ele propôs um health por microsserviço.

## Decisão

| # | Decisão |
|---|---|
| **L1** | **Uma sonda por microsserviço, no `/health` que os quatro já têm,** a cada 30 s |
| **L2** | **Por dentro do cluster,** direto no Service. O `/health` continua fora da internet |
| **L3** | **As duas sondas da URL pública ficam como estão.** Os alertas dependem delas ([0085](0085-um-incidente-por-falha.md)) |
| **L4** | **As quatro novas não têm alerta.** Só aparecem no dashboard |

## Por que assim

**As sondas de dentro e as de fora, juntas, dizem onde está a queda:**

| O que aparece | O que caiu |
|---|---|
| Só um serviço em vermelho | Aquele serviço |
| As duas da URL pública em vermelho, e os quatro serviços em verde | A entrada: DNS, certificado ou ALB |
| Tudo em vermelho | As aplicações, todas |
| Tudo vazio | O cluster, e a sonda junto. Quem avisa é o monitor de queda total do Datadog ([0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md)) |

- **Uma sonda pública basta para a entrada.** Os quatro serviços usam o mesmo domínio e o mesmo ALB
- **Nada muda no código.** Os quatro já deixam o `/health` fora das métricas e dos traces, então as sondas não entram no SLI

## Alternativas descartadas

**Uma rota pública de cada serviço.** Testaria também o banco de cada um, mas é mais do que o usuário quer do Blackbox. O `volunteer-service` só aceita cadastro por fora, e a sonda teria de tratar um 405 como sucesso.

**Publicar um health de cada serviço no ALB.** Pediria uma rota nova no código de três serviços, para testar de novo a mesma entrada.

**Sondar também o Grafana e o Argo CD.** Só a equipe usa os dois. A sonda do Grafana apareceria no próprio Grafana, que estaria fora.

## Consequências

- O dashboard passa de dois para seis rows, sem mudar a consulta: o seletor achou as sondas novas sozinho
- **O `/health` não testa o banco.** Com o PostgreSQL fora, os serviços continuam verdes. Quem percebe é a `donation-health`, no `donation-service`, e os monitores de erro do Datadog
- Num endereço sem HTTPS, o painel do certificado mostra um traço. Antes, o "sem dados" saía em vermelho e parecia falha
- O nome da sonda é o do serviço, porque `donation-health` já era a da URL pública

## O que esta decisão não resolve

- **Uma falha só na regra do ALB de um serviço.** Por dentro ele responde, e a sonda pública só passa pela regra do `donation-service`
- **A leitura numa queda de verdade.** Fica para a falha provocada ([0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md))

## Onde aprofundar

- [Blackbox exporter](https://github.com/prometheus/blackbox_exporter): o módulo `http_2xx`, que as quatro usam.
- [DNS para Services](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/), no Kubernetes: de onde vem o endereço `<serviço>.<namespace>.svc.cluster.local`.
