# 0065 — Stage `datadog` no IaC e o monitor de queda total do cluster

**Status:** aceita · **Domínio:** IaC · CI/CD · Observabilidade · SRE · **Data:** 18/12/2026 · **Fase:** 5 · **Validação:** não validada

## Contexto

A [0060](0060-o-alerta-nasce-onde-o-dado-mora.md) deixou a queda total do cluster com o Datadog. Com a allowlist fechada, ela só pode ser detectada por **ausência** ([0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md)).

O sinal de vida existe sem código novo. O exporter do Datadog manda a métrica `otel.datadog_exporter.metrics.running`, com valor 1, a cada envio de métricas. Conferi isso em `internal/metrics/series.go` do contrib v0.166.0, que é o Collector em uso ([0045](0045-collector-envia-pelo-exporter-do-datadog.md)).

Hoje o `solidarytech-iac` não tem stage `datadog` nem guarda a Application key, que o provider do Datadog exige além da API key.

O ToggleMaster resolveu o mesmo problema assim:
- os monitores ficavam num stage Terraform próprio (0023 de lá);
- o plan rodava na matriz do PR, e o apply era um job e uma esteira própria (0024);
- o stage era destruído **primeiro**, para um monitor não sobreviver ao ambiente e disparar por falta de dado a noite toda (0027).

## Decisão

| # | Decisão |
|---|---|
| **D1** | **Stage `solidarytech-iac/datadog/`, com provider do Datadog e state próprio, no padrão do ToggleMaster:**<br>• o plan entra na matriz do `iac-plan.yml`;<br>• o apply é um job depois do `addons` no `iac-apply.yml`, mais uma esteira própria para `datadog/**`;<br>• no `iac-destroy.yml`, ele cai **primeiro** (`datadog → addons → infra`) |
| **D2** | **Monitor de queda total:** ausência da `otel.datadog_exporter.metrics.running` por **10 min** |
| **D3** | **A Application key entra como segredo novo** no environment `production`, ao lado da API key |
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
  - o monitor não dispara alarme falso na subida, se nascer antes de o Collector começar a enviar
- **O destino da notificação:** frente de ITSM

## Onde aprofundar

- As ADRs [0023](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0023-datadog-como-codigo.md), 0024 e 0027 do ToggleMaster.
- A [métrica de execução do exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/datadogexporter/internal/metrics/series.go).
