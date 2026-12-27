# 0092 — O PagerDuty mora numa stage própria, que nunca é destruída

**Status:** aceita · **Domínio:** IaC · ITSM · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** validada em 27/12. A stage foi criada em 26/12, às 20h49, e o ambiente foi destruído às 21h13. Na manhã seguinte, com tudo recriado, a mesma chave abriu um incidente no mesmo serviço

> Responde onde o PagerDuty mora no Terraform, em aberto desde a [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md).

## Contexto

O ambiente é destruído toda noite, e das stages só a `foundation` fica ([0027](0027-esteira-de-iac-e-stage-foundation.md)).

No ToggleMaster, o PagerDuty tinha [stage própria](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0033-pagerduty-em-stage-proprio.md) e caía junto com o ambiente. O histórico de incidentes ia embora, o que foi aceito porque não havia plantão de verdade.

Aqui o histórico importa: dele saem a hora do aviso e a hora em que alguém assumiu ([0091](0091-mttr-sai-do-registro-de-cada-incidente.md)). E os incidentes de um serviço apagado [somem do relatório de atividade](https://docs.pagerduty.com/incident-management/analytics/insights/incident-activity) do PagerDuty.

## Decisão

| # | Decisão |
|---|---|
| **Y1** | **Uma stage `pagerduty` no `solidarytech-iac`, com state próprio e fora do destroy** |
| **Y2** | **O plan dela não reprova PR,** como já acontece com o `addons` e o `datadog` |

## Por que assim

- **Deixar ligado não custa nada.** O destroy existe para parar de pagar a AWS à noite, e o plano do PagerDuty é gratuito
- **O plano gratuito pode acabar sem aviso** (0083). Numa stage própria, só ela quebra
- **As chaves não mudam toda manhã.** O Datadog e o Grafana usam as mesmas de um dia para o outro

## Alternativas descartadas

**Na `foundation`.** Também nunca é destruída, e a esteira já existe. Mas o plan dela é obrigatório: com o PagerDuty fora do ar ou a conta encerrada, nenhum PR do `iac` entraria.

**Stage própria, destruída toda noite, como no ToggleMaster.** Já provada. Mas apagaria o histórico toda noite e trocaria as chaves toda manhã.

## Consequências

- **Um incidente aberto na hora do destroy pode continuar aberto no PagerDuty.** O monitor que o fecharia é apagado com o ambiente
- **Uma pasta, um state e uma esteira a mais,** no molde da `foundation`

  > 26/12/2026 — **sem esteira a mais.** Essa frase contrariava a [0041](0041-workflow-proprio-para-a-observabilidade.md), que já punha o PagerDuty na esteira de observabilidade, e o usuário notou. A stage segue própria e fora do destroy, e quem a aplica é o `IaC — Observability`. Numa execução só, o PagerDuty cria a chave e o Datadog a recebe, na ordem certa. Uma falha do PagerDuty não segura os monitores: o token recusado vira aviso, e o job do Datadog roda mesmo assim.

- **No fim do projeto, ela sai à parte,** como a `foundation`

## O que esta decisão não resolve

- **Em quanto tempo o PagerDuty fecha um incidente esquecido.** Se o Terraform não disser nada, são [4 h](https://github.com/PagerDuty/terraform-provider-pagerduty/blob/v3.38.0/pagerduty/resource_pagerduty_service.go#L152-L156). Fica para quando o código for escrito

  > 26/12/2026 — respondido pela [0094](0094-pagerduty-recebe-so-o-que-toca.md): em 4 h, contadas mesmo depois que alguém assume.

- **Como a chave da integração chega ao Datadog e ao Grafana.** No ToggleMaster, as duas pontas ficavam na mesma stage. Aqui a conta do Datadog é trocada a cada 14 dias ([0044](0044-conta-do-datadog-trocavel.md)), e o Grafana mora no cluster

  > 26/12/2026 — a [0040](0040-segredo-digitado-entra-pelo-github.md) já responde: o Terraform cria a integração e guarda a chave na AWS, e o Datadog e o Grafana leem de lá.

- **Como o Datadog chega ao Slack,** também em aberto na 0083

  > 26/12/2026 — respondido pela [0093](0093-datadog-chega-ao-slack-por-webhook.md): por webhook.

## Onde aprofundar

- A [0027 do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0027-ciclo-de-vida-do-stage-datadog.md): por que a stage do Datadog cai toda noite. Um monitor que sobrevive ao destroy fica olhando um ambiente morto e dispara. O PagerDuty não olha nada, só recebe, e por isso pode ficar.
