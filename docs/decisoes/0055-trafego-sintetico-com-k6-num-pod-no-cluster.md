# 0055 — Tráfego sintético: k6 num pod no cluster, pela URL pública

**Status:** aceita · **Domínio:** Observabilidade · GitOps · FinOps · **Data:** 16/12/2026 · **Fase:** 5 · **Validação:** parcial. A P1 e a P3 foram validadas em 16/12, às 19:05 UTC. Cerca de 5 minutos depois do merge no gitops, a Application `trafego-sintetico` estava `Synced` e `Healthy`. O pod subiu no nó `role=baseline`, com 0 reinícios, a imagem pelo digest, 8m de CPU e 10 MiB. A P2 foi validada em parte: o script chega pelo ConfigMap, idêntico ao arquivo, e o log ficou vazio, sem nenhuma falha. Pela API pública, as doações do k6 subiram 11 em 60 s, para cerca de 9 esperadas. Falta validar o Reloader reiniciando o pod quando o script muda (P2) e o liga e desliga pelas réplicas (P4)

## Contexto

A [0054](0054-trafego-sintetico-com-k6-no-fargate.md) pôs o k6 numa task do ECS Fargate. Antes do código, o usuário questionou se o ECS não era demais para um container só e perguntou por algo que subisse apenas um container, num plano básico.

Na análise, caiu a premissa que tinha descartado o k6 no cluster. Um pod que chama a URL pública faz o mesmo caminho da task do Fargate: sai pelo NAT, volta pelo Internet Gateway e passa pelo DNS público, pelo security group com a allowlist, pelo TLS e pelas regras do ALB até o pod do serviço. As duas opções testam as mesmas peças de rede. A diferença é só onde o container roda.

## Decisão

| # | Decisão |
|---|---|
| **P1** | **O k6 roda num Deployment de 1 réplica no EKS, entregue pelo Argo CD.** Um chart próprio em `platform/trafego-sintetico/`, com a Application em `applications/` e namespace próprio. Sobe com o sync que já acontece depois do apply e morre com o cluster no destroy |
| **P2** | **O script é um arquivo `.js` dentro do chart, montado no pod por um ConfigMap.** Mudar o script é um PR no gitops, e o Reloader reinicia o pod, como no Collector ([0044](0044-conta-do-datadog-trocavel.md)). O mesmo arquivo roda na máquina de quem testa, com `k6 run` |
| **P3** | **O pod fica no node group on-demand** (`role: baseline`), com requests pequenos, pelo mesmo motivo que descartou o Fargate Spot: uma interrupção abriria buracos no SLI |
| **P4** | **O liga e desliga é o número de réplicas no values** (0 ou 1), ligado por padrão. Desligar é um PR |

Continuam valendo da 0054: a T2 (o tráfego pela URL pública), a T3 (o IP do NAT do dia na allowlist, gravado e removido pelo `infra`), a T4 (1 req/s em taxa fixa, com o mix) e, na T5, a imagem oficial `grafana/k6` fixada por digest, sem imagem própria.

## Alternativas descartadas

**Manter o Fargate da 0054.** O caminho de rede é o mesmo, mas exige um segundo orquestrador para um container só, com cluster, task definition, service, role, log e security group no `infra`, por cerca de US$ 3/mês. E nasceria no apply do `infra`, antes da API, registrando falhas até ela subir.

**Lightsail Containers (Nano, 0,25 vCPU e 0,5 GB).** É o "container num plano básico" da AWS, a US$ 0,0094/h, mas roda fora da nossa VPC. Não sai pelo NAT, então a T3 não serve, e o IP de saída teria de ser descoberto de outro jeito.

**EC2 `t4g.nano`.** É a opção mais barata, a US$ 0,0042/h mais o disco, mas é um servidor para manter: sistema, atualizações, user-data e Docker.

**O k6 chamando o serviço pelo nome interno** (`*.svc.cluster.local`). Não passa pelo DNS público, pelo TLS, pelo ALB nem pela allowlist.

**k6-operator.** Foi feito para testes distribuídos, e cada `TestRun` é um teste executado uma vez. Seria um operador a mais para manter um pod contínuo.

**CronJob a cada minuto.** Tem o mesmo problema da Lambda: um ciclo por minuto, com um pod novo a cada disparo.

**Nós spot do Karpenter.** Uma interrupção deixaria o tráfego parado e abriria buracos no SLI.

## Consequências

- O custo a mais fica perto de zero, porque o pod cabe na sobra do node group. Em 16/12, os dois `t3.large` tinham 43% e 38% da CPU reservada e 22% e 24% da memória. O NAT continua cobrando US$ 0,045 por GB, o que dá centavos por dia
- O gerador não cria nenhum recurso na AWS. O `infra` guarda só a entrada do NAT na allowlist (T3 da 0054), e o pod fica no gitops. O gerador passa a ter uma peça em cada repositório
- O gerador sobe com o sync do Argo CD, junto com a API, e não espera por ela. Até o ALB e o registro DNS existirem, as requisições falham no log do k6 e não chegam ao serviço, então não entram no SLI
- O gerador cai junto com o cluster. Nesse caso o serviço e o Prometheus caem também, e o SLI não teria o que medir de qualquer forma
- O script fica no gitops, que é público. Ele tem a URL da API, que já está no README, e os IDs das ONGs do seed. Não há nenhum segredo nele

## O que esta decisão não resolve

- Os testes de carga e de estresse, que continuam com o k6 pontual, na máquina de quem testa
- As metas do SLO, definidas depois de algumas horas de medição
- Uma forma de provocar falhas para queimar error budget numa demonstração
- A ordem de subida: o gerador não espera a API ficar pronta, e as falhas dos primeiros minutos ficam só no log

## Onde aprofundar

O [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) montado como arquivo no pod, o [Reloader](https://github.com/stakater/Reloader) e o [k6-operator](https://github.com/grafana/k6-operator), para quando o projeto precisar de testes distribuídos.
