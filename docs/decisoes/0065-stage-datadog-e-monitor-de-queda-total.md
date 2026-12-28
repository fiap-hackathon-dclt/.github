# 0065 — Stage `datadog` no IaC e o monitor de queda total do cluster

**Status:** aceita, exceto em de onde o Terraform lê as keys, superada pela [0069](0069-terraform-do-datadog-le-as-keys-da-aws.md), e na ordem do apply, superada pela [0106](0106-datadog-ao-lado-da-addons.md) · **Domínio:** IaC · CI/CD · Observabilidade · SRE · **Data:** 18/12/2026 · **Fase:** 5 · **Validação:** validada em 25/12. O [PR #29](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/29) criou o stage, com o plan na matriz e o job depois do `addons`, e o merge criou o monitor no Datadog, em 24/12. No mesmo dia, num teste que parou o envio de propósito, o monitor avisou 10 min 12 s depois ([0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md)). O [destroy de 24/12](https://github.com/fiap-hackathon-dclt/solidarytech-iac/actions/runs/51695065977) seguiu a ordem: `datadog` (27 s), `addons` e `infra`. Na [subida de 25/12](https://github.com/fiap-hackathon-dclt/solidarytech-iac/actions/runs/51784026383), o monitor nasceu 3 min 30 s antes do primeiro dado e ficou quieto

> **24/12/2026, superada em parte pela [0069](0069-terraform-do-datadog-le-as-keys-da-aws.md).**
> - **O que caiu:** na D3, as keys lidas do environment `production`. O Terraform passa a ler as duas do Secrets Manager.
> - **O que foi precisado:** na D1, a "esteira própria" é o `IaC — Observability`, pela [0070](0070-stage-datadog-no-apply-e-no-observability.md).
> - **O que continua valendo:** o stage próprio, a ordem no apply e no destroy, o monitor de queda total e o uso da Application key.

> **28/12/2026, superada em parte pela [0106](0106-datadog-ao-lado-da-addons.md).** Caiu: na D1, o apply depois do `addons`. A `datadog` passa a rodar ao lado dele, depois da `infra`. Continua valendo: a ordem no destroy e todo o resto.

## Contexto

A [0060](0060-o-alerta-nasce-onde-o-dado-mora.md) deixou a queda total do cluster com o Datadog. Com a allowlist fechada, ela só pode ser detectada por **ausência** ([0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md)).

O sinal de vida existe sem código novo. O exporter do Datadog manda a métrica `otel.datadog_exporter.metrics.running`, com valor 1, a cada envio de métricas. Conferi isso no código que o contrib v0.166.0, o Collector em uso, chama para enviar métricas (`consumer_collector.go`, no repositório `datadog-agent`), e no catálogo oficial do Datadog. Ela sai junto com as métricas, uma por host ([0045](0045-collector-envia-pelo-exporter-do-datadog.md)).

Hoje o `solidarytech-iac` não tem stage `datadog`. A Application key, que o provider do Datadog exige além da API key, está no environment `production` desde 04/12 (`DATADOG_APP_KEY`), mas nenhum código a usa.

O ToggleMaster resolveu o mesmo problema assim:
- os monitores ficavam num stage Terraform próprio (0023 de lá);
- o plan rodava na matriz do PR, e o apply era um job e uma esteira própria (0024);
- o stage era destruído **primeiro**, para um monitor não sobreviver ao ambiente e disparar por falta de dado a noite toda (0027).

## Decisão

| # | Decisão |
|---|---|
| **D1** | **Stage `solidarytech-iac/datadog/`, com provider do Datadog e state próprio, no padrão do ToggleMaster:**<br>• o plan entra na matriz do `iac-plan.yml`;<br>• o apply é um job depois do `addons` no `iac-apply.yml`, mais uma esteira própria para `datadog/**`;<br>• no `iac-destroy.yml`, ele cai **primeiro** (`datadog → addons → infra`) |
| **D2** | **Monitor de queda total:** ausência da `otel.datadog_exporter.metrics.running` por **10 min** |
| **D3** | **A Application key passa a ser usada pela esteira**, lida do environment `production`, ao lado da API key |
| **D4** | **O mesmo stage recebe depois** os outros monitores do Datadog e as integrações da frente de ITSM |

## Alternativas descartadas

**Datadog Operator, com o CRD `DatadogMonitor` no gitops.** Tudo passaria pelo Argo CD, mas com um operator novo guardando as duas keys dentro do cluster. Ele também não cobre integrações como PagerDuty, Slack e webhook. É a mesma objeção da 0023 do ToggleMaster.

**Monitor criado no console.** Some a cada troca de trial e não passa por revisão.

**Usar uma métrica de tráfego como sinal de vida,** como as de APM. Ela depende do k6, e é o alerta de "sem tráfego" que ficou de fora na [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md).

**Ausência por 5 min ou por 15 min.** Com 5 min, um reinício do Collector já gera alarme falso. Com 15 min, uma queda real demora mais para aparecer.

## Consequências

- **A troca de trial ([0044](0044-conta-do-datadog-trocavel.md)) fica trivial:** o stage é recriado toda manhã com as keys do momento
- **Três workflows mudam:** plan, apply e destroy, mais a esteira nova
- **Se o destroy do `datadog` falhar e o cluster cair mesmo assim,** o monitor acusa queda total. É o sinal certo de um destroy quebrado

## O que esta decisão não resolve

- **A validar:**
  - a métrica chega mesmo sem tráfego, porque os serviços exportam métricas periodicamente;

    > **24/12/2026: chega.** Em 20/12, foram mais de 8 min sem nenhuma requisição, e as métricas continuaram passando pelo Collector.

  - o monitor não dispara alarme falso na subida, se nascer antes de o Collector começar a enviar

    > **24/12/2026:** pela documentação do Datadog, não dispara, porque um monitor só avisa sobre falta de dados depois de ter recebido algum ([0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md)).
    >
    > **25/12/2026:** não disparou. O primeiro dado chegou 3 min 30 s depois de o monitor nascer.

- **O destino da notificação:** frente de ITSM

  > **25/12/2026:** respondido pela [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md). A queda total chama, então vai para o PagerDuty e para o Slack.

## Onde aprofundar

- As ADRs [0023](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0023-datadog-como-codigo.md), 0024 e 0027 do ToggleMaster.
- A métrica de execução do exporter, no [código](https://github.com/DataDog/datadog-agent/blob/4fcf7d423463/comp/otelcol/otlp/components/exporter/serializerexporter/consumer_collector.go) e no [catálogo oficial](https://github.com/DataDog/integrations-core/blob/master/otel/metadata.csv).
