# 0073 — Os quatro golden signals viram monitores no Datadog

**Status:** aceita · **Domínio:** SRE · Observabilidade · **Data:** 24/12/2026 · **Fase:** 5 · **Validação:** parcial. A etapa 1, os 12 monitores, está no ar desde 25/12 ([0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md)). Faltam os pods e a AWS

> Detalha a D4 da [0065](0065-stage-datadog-e-monitor-de-queda-total.md), que previu os outros monitores no stage `datadog`.

## Contexto

O enunciado pede as golden metrics na demonstração. Até aqui, só o `donation-service` tem alerta: os 7 do Grafana ([0062](0062-sete-alertas-do-slo-no-grafana.md)) cobrem o SLO e a sonda dele, e o Datadog tem só o monitor de queda total ([0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md)). Com o `ngo-service` ou o `analytics-service` fora do ar, nenhum alerta dispara.

Duas falhas também passam em silêncio, com o SLO em 100%:
- a doação salva cujo evento não chega à fila, porque a resposta é 201 mesmo assim;
- a doação que falha 5 vezes no processamento e vai para a DLQ, que ninguém vigia.

Os quatro sinais do livro de SRE do Google são latência, tráfego, erros e saturação. O ToggleMaster cobriu dois ([0029 de lá](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0029-dois-golden-signals.md)). O tráfego ficou de fora por falta de linha de base, com 28 requisições por semana. A saturação, porque o Datadog não recebia métrica de infraestrutura.

Aqui o k6 manda 1 requisição por segundo ([0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md)), mas o segundo motivo continua: o Datadog só recebe o que os serviços mandam por OTLP.

## Decisão

| # | Decisão |
|---|---|
| **M1** | **Os monitores dos quatro golden signals ficam no Datadog**, no stage `datadog`, para os 4 serviços e para a fila das doações |
| **M2** | **A saturação também vai para o Datadog.** A dos pods chega pelo Collector; a do RDS e do SQS, pela integração oficial com a AWS, criada por Terraform |
| **M3** | **Em três etapas:** 1) monitores com o dado que já chega; 2) pods; 3) AWS |

## Alternativas descartadas

**Deixar a saturação de fora, como no ToggleMaster.** Nada novo para manter, mas faltaria um dos quatro sinais, e a DLQ continuaria sem ninguém olhando.

**A saturação no Grafana, com o que o Prometheus já tem.** Os pods não pediriam peça nova. Em troca, os monitores ficariam em dois lugares, e o RDS e a fila continuariam de fora, porque o Prometheus não os coleta.

## Consequências

- **O sintoma e a causa provável ficam na mesma ferramenta,** ao lado dos traces, como pede a F1 da [0060](0060-o-alerta-nasce-onde-o-dado-mora.md)
- **A F2 da 0060 continua valendo:** a métrica dos pods passa a morar também no Datadog. O SLO, o budget e a sonda seguem no Grafana
- **Duas peças novas:** a coleta dos pods no Collector, com mais permissão de leitura no cluster, e a integração com a AWS, com uma role que o Datadog assume
- **As métricas da AWS chegam com 10 a 20 min de atraso.** Uma queda aparece antes, nos monitores da etapa 1
- **A integração com a AWS exclui o SQS por padrão.** Sem mudar isso, a fila e a DLQ não aparecem

## O que esta decisão não resolve

- A lista dos monitores, os limiares e como evitar vários alertas para a mesma falha: próximas decisões desta frente

  > 25/12/2026 — respondido, para a etapa 1: a lista na [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md), os limiares na [0078](0078-limiares-dos-doze-monitores.md) e na [0079](0079-janela-maior-com-pouco-trafego-e-carencia-na-subida.md), e os alertas repetidos na [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md).
- Como um Collector só, em Deployment, coleta as métricas dos pods de todos os nós: etapa 2
- O destino e a severidade dos avisos: frente de ITSM

  > 25/12/2026 — respondido, para a etapa 1: o destino na [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md) e a severidade na [0084](0084-severidade-por-impacto-e-urgencia.md).

## Onde aprofundar

- Os [golden signals](https://sre.google/sre-book/monitoring-distributed-systems/) no livro de SRE do Google.
- O [atraso das métricas de nuvem](https://docs.datadoghq.com/integrations/guide/cloud-metric-delay/) e a [integração com a AWS](https://docs.datadoghq.com/integrations/guide/aws-integration-and-cloudwatch-faq/), na documentação do Datadog.
- As [métricas do Kubernetes por OpenTelemetry](https://docs.datadoghq.com/opentelemetry/integrations/kubernetes_metrics/).
