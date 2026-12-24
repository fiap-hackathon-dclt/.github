# 0044 — A conta do Datadog trocável: um liga/desliga no Collector, o Reloader e nada feito à mão

**Status:** aceita, exceto em qual esteira aplica o Terraform do Datadog e no nome do stage, superada pela [0070](0070-stage-datadog-no-apply-e-no-observability.md) · **Domínio:** Observabilidade · GitOps · **Data:** 04/12/2026 · **Fase:** 5 · **Validação:** validada em 24/12. Em 04/12, com `datadog.enabled: true`, o `ExternalSecret` `datadog-account` ficou `SecretSynced`, o pod recebeu a conta pelo `envFrom`, e o exporter validou a key no Datadog. O Reloader detectou a mudança do ConfigMap no merge do PR #6 do gitops e reiniciou o Collector 2 min depois do merge, e a Application continuou `Synced`. Em 24/12, a conta foi trocada sem PR no gitops: o `ExternalSecret` leu a key nova 2 min 11 s depois de ela ser gravada na AWS, o Reloader trocou o pod, e o exporter a validou 14 s mais tarde. A `otel.datadog_exporter.metrics.running` apareceu valendo 1 no console da conta nova. No mesmo dia, das 13:52 às 15:50, a plataforma rodou com `datadog.enabled: false`: o Argo CD tirou a conta do cluster, o Collector nasceu sem ela, e o Prometheus, o Loki e as 13 Applications seguiram saudáveis. Na volta, a conta ficou pronta antes da troca do pod, e a key foi aceita. Nas três trocas do Collector do dia, as métricas de cada serviço ficaram de 20 a 74 s sem amostra nova ([desafio 0041](../desafios/0041-mesma-consulta-duas-respostas.md))

> **24/12/2026, superada em parte pela [0070](0070-stage-datadog-no-apply-e-no-observability.md).**
> - **O que caiu:** na O6d, a stage `observability/` aplicada só pelo `IaC — Observability`. O stage se chama `datadog/`, e o `IaC — Apply` também o aplica.
> - **O que continua valendo:** o Reloader, o `datadog.enabled` e a regra de não fazer nada à mão no Datadog.

## Contexto

A conta do Datadog vai ser um trial de 14 dias, trocado a cada vencimento. Ela ainda não existe. A key e o site entram pelo environment `production` e são gravados no Secrets Manager pelo `IaC — Observability` ([0040](0040-segredo-digitado-entra-pelo-github.md) e [0041](0041-workflow-proprio-para-a-observabilidade.md)).

Faltava decidir três coisas: como o Collector percebe uma key nova; como a plataforma de observabilidade sobe sem conta; e o que existe dentro do Datadog.

O Datadog exporter do Collector não valida sem key. Com ele sempre ligado e sem conta, o Collector não sobe, e o Prometheus e o Loki ficam sem dados junto.

## Decisão

| # | Decisão |
|---|---|
| **O6b** | O **Reloader** reinicia o Collector quando o Secret da conta ou a configuração dele mudam. A troca de trial vale em minutos, sem PR |
| **O6c** | Uma chave, **`datadog.enabled`**, no values do chart embrulho do Collector (`platform/observability/otel-collector/values.yaml` no `solidarytech-gitops`). Ela liga e desliga junto o `ExternalSecret` da conta, o exporter e o connector do Datadog nos pipelines e as variáveis `DD_API_KEY` e `DD_SITE` do pod. A configuração do Collector é montada num template do embrulho, porque values do Helm não aceitam `if`, e o chart oficial a lê por `configMap.existingName` |
| **O6d** | **Nada é feito à mão no Datadog.** Os dados chegam pelo Collector; monitores, SLOs, dashboards e integrações vêm do Terraform, numa stage `observability/` aplicada pelo `IaC — Observability`, como a stage `datadog/` do ToggleMaster. Uma conta nova se remonta sozinha |

Ligar pela primeira vez: cadastrar a key, rodar o `IaC — Observability` e um PR trocando `datadog.enabled` para `true`. Nas trocas de trial seguintes, só os dois primeiros passos.

## Alternativas descartadas

**Esperar o ambiente subir de novo para a key nova valer, como no ToggleMaster.** Até um dia de dados indo para a conta velha.

**Um PR mexendo numa anotação para reiniciar o Collector.** São dois passos, e o PR pode entrar antes de o segredo ser atualizado.

**O Datadog sempre ligado.** Sem conta, o Collector não sobe, e derruba o Prometheus e o Loki junto.

**A chave na Application do Argo CD, em parâmetros do Helm.** Espalha a configuração do Collector em dois lugares.

**Configurar o Datadog pela interface.** A cada 14 dias, tudo teria de ser refeito à mão.

## Consequências

- A plataforma de observabilidade sobe e é validada sem conta, só com Prometheus, Loki e Grafana
- O histórico não passa de um trial para o outro: cada conta nova começa vazia. A janela dos SLOs precisa caber num trial, e o vídeo precisa ser gravado dentro de um
- Mais um componente no cluster: o Reloader

## O que esta decisão não resolve

- A stage `observability/` em si: provider, state, plan nos PRs e o encaixe no destroy, que não pode bloquear o destroy da AWS ([0041](0041-workflow-proprio-para-a-observabilidade.md)), na frente de SRE

## Onde aprofundar

As ADRs 0021, 0023 e 0027 do [registro do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/tree/main/docs/decisoes), sobre a conta, o Datadog como código e o ciclo de vida da stage.
