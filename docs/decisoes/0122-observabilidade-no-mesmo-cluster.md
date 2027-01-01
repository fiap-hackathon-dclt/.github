# 0122 — A observabilidade fica no mesmo cluster da aplicação

**Status:** aceita · **Domínio:** Observabilidade · FinOps · **Data:** 01/01/2027 · **Fase:** 5

## Contexto

O Prometheus, o Thanos, o Loki e o Grafana rodam no mesmo EKS dos microsserviços. Em produção, com vários clusters, é comum o armazenamento e as telas ficarem fora: quem observa não deveria cair junto com o que é observado. A dúvida era se vale separar aqui.

O enunciado pede a "stack completa rodando (Prometheus, Grafana, Loki e/ou OpenTelemetry)" e um APM. Não diz em qual cluster.

O risco que a separação resolve é ficar cego numa queda do cluster. Hoje, nessa queda:

| Peça | O que acontece |
|---|---|
| Datadog | Continua no ar, com as métricas, os logs e os traces recebidos até a queda. O monitor de queda total avisa em 10 a 11 min ([0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md)) |
| Histórico de métricas | Fica no S3 ([0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md)). Só se perde o trecho que o Thanos ainda não enviou |
| Grafana e Loki | Saem do ar. Os logs do Loki se perdem, porque ficam em disco temporário; a cópia está no Datadog |

## Decisão

**A pilha continua no cluster da aplicação, e o vigia da queda continua fora dele, no Datadog.** Pesou também o prazo: a entrega está próxima.

## Alternativas descartadas

**Um segundo cluster na mesma região.** Custaria pelo menos US$ 0,27 por hora: US$ 0,10 do EKS e US$ 0,17 de dois nós `t3.large`, sem contar rede e balanceador. É cerca de metade a mais que os US$ 0,54 por hora do ambiente ([0110](0110-destroy-so-pelo-botao.md)). Também pediria outro Argo CD, outra exposição e outra validação de dashboards e alertas que já funcionam. E cairia junto numa queda da região.

**Um segundo cluster em outra região.** Sobreviveria à queda da região, com o mesmo custo e trabalho, mais a transferência de toda a telemetria entre regiões.

## Consequências

- Uma queda do cluster leva o Grafana, e com ele o dashboard e os alertas de SLO. A investigação segue no Datadog
- A pilha disputa CPU e memória com os microsserviços. Os `requests` e `limits` de cada peça são o que contém isso
- O caminho para separar fica meio pronto: o Prometheus já envia as métricas ao Thanos pela rede, por `remote_write`

## O que esta decisão não resolve

- **O vigia de fora depende de uma conta ativa do Datadog** ([0044](0044-conta-do-datadog-trocavel.md)). Sem ela, nada fora do cluster percebe a queda
- **Como separar, se o projeto crescer.** O desenho provável é o Collector e o Prometheus perto da aplicação, e o Thanos, o Loki e o Grafana fora. Faltaria decidir onde, e como proteger o envio, que hoje é HTTP sem senha dentro do cluster

## Onde aprofundar

- [*Practical Alerting*](https://sre.google/sre-book/practical-alerting/), no livro de SRE do Google: um coletor por cluster e um par no nível global, acima deles.
- [Thanos Receive](https://thanos.io/tip/components/receive.md/): a peça que recebe o `remote_write`.
- [Comunicação do Thanos entre clusters, com TLS](https://thanos.io/tip/operating/cross-cluster-tls-communication.md/).
