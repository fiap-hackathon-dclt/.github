# 0083 — O PagerDuty chama e guarda o incidente, e o Slack recebe tudo

**Status:** aceita, exceto em de onde sai o MTTR, superada pela [0091](0091-mttr-sai-do-registro-de-cada-incidente.md) · **Domínio:** ITSM · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** não validada

> Responde para onde vai cada alerta, em aberto desde a [0060](0060-o-alerta-nasce-onde-o-dado-mora.md).

> **26/12/2026, superada em parte pela [0091](0091-mttr-sai-do-registro-de-cada-incidente.md).**
> - **O que caiu:** o MTTR sair do PagerDuty. Ele passa a sair do registro de cada incidente, com o começo e a volta tirados das métricas.
> - **O que continua valendo:** o PagerDuty chama, guarda quando avisou e quem assumiu, e o Slack recebe tudo.

## Contexto

São 3h da manhã, e o banco do `donation-service` cai. Cinco alertas disparam: dois chamam e três informam ([0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md)). Hoje, nenhum sai da tela do Datadog ou do Grafana.

Ao todo, 14 alertas chamam e 18 só informam. Cada grupo pede uma coisa diferente do destino:

- **Chamar** é tocar até alguém assumir, e guardar quando o incidente abriu, foi assumido e fechou. É daí que sai o MTTR do relatório
- **Informar** é deixar uma mensagem para ler depois

## Decisão

| # | Decisão |
|---|---|
| **N1** | **O PagerDuty recebe só o que chama.** Ele abre o incidente, toca até alguém assumir e guarda os horários |
| **N2** | **O Slack recebe tudo:** o que chama, o que só informa e, depois, o diagnóstico do AIOps ([0032](0032-copiloto-de-troubleshooting-com-ia.md)) |

A conta do PagerDuty é a mesma do ToggleMaster, no plano gratuito.

## Alternativas descartadas

**Só o Slack.** Uma mensagem às 3h avisa uma vez e não insiste. Também não guarda quem assumiu nem quando, e o MTTR teria de ser contado à mão.

**Só o Datadog, com o On-Call e o Incident Management.** Não pede conta nova e já calcula o MTTR. Mas a conta do Datadog é trocada a cada 14 dias ([0044](0044-conta-do-datadog-trocavel.md)), e o histórico de incidentes iria junto. A sonda também mora no Grafana, e precisaria de outro caminho para chamar.

**Uma conta nova do PagerDuty em trial, com os recursos pagos.** Juntaria os dois chamados da mesma queda e traria os relatórios de MTTR prontos. Mas ela [para de funcionar no 14º dia](https://www.pagerduty.com/terms-of-service/), sem acesso aos dados, e a entrega está a um mês. O histórico de incidentes iria junto. O [teste de 30 dias do pacote de AIOps](https://docs.pagerduty.com/ai-automation/aiops#pagerduty-aiops-trials), dentro da conta atual, também ficou de fora: o usuário escolheu seguir só com o plano gratuito.

**Jira Service Management.** Gratuito para 3 agentes, com alertas e escala de plantão. Seria uma ferramenta nova, e o par escolhido já funcionou no ToggleMaster. Fica como plano B.

**AWS Incident Manager e Grafana OnCall.** O primeiro [não aceita contas novas](https://docs.aws.amazon.com/incident-manager/latest/userguide/incident-manager-availability-change.html) desde 07/11/2025. O [repositório do segundo](https://github.com/grafana/oncall) foi arquivado em março de 2026.

## Consequências

- **O Terraform do ToggleMaster serve de base.** Lá, em 30/10, um incidente abriu com o alerta e fechou sozinho ([0033 de lá](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0033-pagerduty-em-stage-proprio.md))
- **O plano gratuito pode acabar.** O PagerDuty o tirou da página de preços [entre 14 e 21/12/2026](https://pricingsaas.com/companies/pagerduty/diffs/2026W52). Em 25/12, a conta seguia nele, a US$ 0. [O contrato](https://www.pagerduty.com/terms-of-service/) deixa o PagerDuty encerrá-lo sem aviso. Se ele acabar, as saídas são pagar US$ 25 por usuário por mês ou ir para o plano B
- **Os limites desse plano moldam o resto da frente:** uma política de escalonamento, 5 usuários, todos ocupados, e nenhum agrupamento de alertas, que é pago
- **O MTTR é conta nossa.** Os [relatórios prontos](https://docs.pagerduty.com/incident-management/analytics/insights) não estão na lista do plano gratuito. Os horários de cada incidente saem pela [API](https://docs.pagerduty.com/developer/api/reference/rest/incidents/list-incidents)
- **O Slack gratuito guarda 90 dias de mensagens,** o bastante até a entrega

## O que esta decisão não resolve

- **A severidade:** o que acorda alguém e o que espera a manhã

  > 25/12/2026 — respondido pela [0084](0084-severidade-por-impacto-e-urgencia.md): o PagerDuty recebe 16 situações, das quais 8 tocam e 8 avisam uma vez.
  >
  > 26/12/2026 — pela [0094](0094-pagerduty-recebe-so-o-que-toca.md), ele recebe só as que tocam, que hoje são 9.

- **Os dois chamados da mesma queda.** Sem agrupamento no plano gratuito, o Datadog e a sonda abrem dois incidentes

  > 25/12/2026 — respondido pela [0085](0085-um-incidente-por-falha.md): o corte vem antes do PagerDuty. O alerta filho não toca se o pai já falhou, e o que escapar se junta à mão.

- **Onde o PagerDuty mora no Terraform.** No ToggleMaster, ele caía toda noite com o ambiente. Só que os incidentes de um serviço apagado [somem do relatório de atividade](https://docs.pagerduty.com/incident-management/analytics/insights/incident-activity). Falta conferir se a API ainda os devolve. Se não, o MTTR iria junto

  > 26/12/2026 — respondido pela [0092](0092-pagerduty-em-stage-propria-fora-do-destroy.md): numa stage própria, que o destroy não toca.

- **Como o Datadog chega ao Slack.** A integração nativa pede uma autorização à mão em cada conta nova, e a 0044 não deixa nada à mão no Datadog

  > 26/12/2026 — respondido pela [0093](0093-datadog-chega-ao-slack-por-webhook.md): por webhook, todo no Terraform do lado do Datadog.

## Onde aprofundar

- O [guia de resposta a incidentes](https://response.pagerduty.com/) do PagerDuty: papéis, severidade, comunicação e post-mortem, aberto e gratuito.
- As ADRs [0028](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0028-slack-para-chatops.md) e [0035](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0035-o-disparo-do-self-healing-fica-no-datadog.md) do ToggleMaster: por que Slack, e por que o PagerDuty é destino e não orquestrador.
- Os [preços do PagerDuty](https://www.pagerduty.com/pricing/incident-management/) e do [Jira Service Management](https://www.atlassian.com/software/jira/service-management/pricing).
