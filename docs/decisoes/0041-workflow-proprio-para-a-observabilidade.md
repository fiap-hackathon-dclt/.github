# 0041 — Um workflow próprio para as ferramentas de observabilidade

**Status:** aceita · **Domínio:** CI/CD · Observabilidade · **Data:** 04/12/2026 · **Fase:** 5 · **Validação:** validada em 04/12, pelo push. No merge do PR #14 do `solidarytech-iac` (`4404c7d`), o job `secrets` do `IaC — Observability` gravou a senha do Grafana e a conta do Datadog (`solidarytech/datadog/account`, site `datadoghq.com`), com a key validada antes, sem rodar o Terraform da `foundation`. Os dois segredos ficaram com a tag `ManagedBy=iac-observability`

## Contexto

A [0040](0040-segredo-digitado-entra-pelo-github.md) pôs no `IaC — Foundation` os jobs que gravam na AWS os segredos digitados, inclusive a conta do Datadog.

A conta do Datadog é um trial de 14 dias. Na troca, duas coisas precisam acontecer juntas: gravar a key nova e recriar na conta nova o que foi construído na antiga (monitores, SLOs, dashboards e integrações com PagerDuty ou Slack). Esses objetos vão entrar como Terraform na frente de SRE, como a stage `datadog/` do ToggleMaster, que teve workflow próprio pelo mesmo motivo ([0024 de lá](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0024-encaixe-do-stage-datadog-na-esteira.md)).

## Decisão

- **Workflow novo, `iac-observability.yml` (`IaC — Observability`)**, para as contas das ferramentas de observabilidade. Ele roda pelo botão e no push em `observability/**` ou nele mesmo
- **O job `secrets` dele grava a conta do Datadog** (key e site juntos), com as mesmas regras da 0040: o environment `production`, secret vazio não apaga nada, a key validada no site antes de gravar. O PagerDuty e o Slack entram nele quando vierem
- **O Terraform dos monitores e SLOs entra depois dele, na frente de SRE**, numa stage `observability/`
- **A divisão é por tema:** a plataforma AWS fica no `IaC — Foundation`; as ferramentas de observabilidade, no `IaC — Observability`. O lugar de digitar continua um só, o environment `production`

## Alternativas descartadas

**A conta do Datadog no `IaC — Foundation`, como na 0040.** Trocar a key rodaria o Terraform da `foundation`, que não tem relação com ela, e a troca de trial passaria a exigir dois workflows quando os monitores existirem.

## Consequências

- Na frente de SRE, a troca de trial vira um clique: atualizar o secret e rodar o `IaC — Observability`, que grava a key e remonta a conta
- Os segredos digitados passam a ser gravados por dois workflows, um por tema
- Quando houver Terraform de observabilidade, o destroy dele não pode bloquear o destroy da AWS: com o trial vencido, a credencial falha ([0027 do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0027-ciclo-de-vida-do-stage-datadog.md))

## O que esta decisão não resolve

- A stage `observability/` em si: o provider, o state, o plan nos PRs e o encaixe no destroy, na frente de SRE

## Onde aprofundar

A [0040](0040-segredo-digitado-entra-pelo-github.md), sobre a regra dos segredos digitados.
