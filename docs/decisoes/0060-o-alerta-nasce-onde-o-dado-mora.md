# 0060 — Prometheus e Datadog com papéis separados: o alerta nasce onde o dado mora

**Status:** aceita · **Domínio:** SRE · Observabilidade · **Data:** 18/12/2026 · **Fase:** 5 · **Validação:** não validada

## Contexto

O enunciado pede as duas pilhas:
- Prometheus, Grafana, Loki e OTel na Fundação;
- um APM com tracing e a IA dele (Watchdog) na frente de ITSM.

O dashboard SRE pode ficar em qualquer uma delas. As duas se sobrepõem, e a dúvida era como aproveitar o melhor de cada uma sem que uma contradissesse a outra.

O Collector já manda a mesma métrica OTel para os dois lados: o pipeline `metrics` exporta para o Prometheus e para o Datadog ([0045](0045-collector-envia-pelo-exporter-do-datadog.md)). O Alertmanager está desligado.

No ToggleMaster, os alertas eram monitores do Datadog em Terraform ([0023 de lá](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0023-datadog-como-codigo.md)). A 0005 de lá registra: *"Por ser externo ao cluster, o Datadog é o caminho recomendado para o alerta que precisa sobreviver a um incidente."*

## Decisão

| # | Decisão |
|---|---|
| **F1** | **Cada ferramenta responde uma pergunta.** O Prometheus, o Thanos e o Grafana respondem "estamos cumprindo o acordo?": SLI, SLO, budget de 30 dias e dashboard. O Datadog responde "o que está quebrando agora, e por quê?": APM, traces, Watchdog, monitores e incidentes |
| **F2** | **O alerta nasce onde o dado mora.** O dado do Prometheus (SLO, budget e sonda) alerta no **Grafana**, que consulta o Thanos Query ([0062](0062-sete-alertas-do-slo-no-grafana.md)). O dado do Datadog (APM, Watchdog e ausência de telemetria) alerta no **Datadog** |
| **F3** | **A queda total é responsabilidade do Datadog.** O alerta do Grafana roda dentro do cluster e cai junto com ele. Quem cobre essa queda é o monitor de ausência da [0065](0065-stage-datadog-e-monitor-de-queda-total.md) |
| **F4** | **Um destino só.** O Grafana e o Datadog notificam o mesmo canal. O canal (Slack, PagerDuty ou os dois), a severidade e o roteamento ficam para a frente de ITSM, junto com o ciclo de incidente. Até lá, o estado dos alertas aparece nas telas das duas ferramentas |

## Alternativas descartadas

**Tudo de SRE no Prometheus, com o Alertmanager.** Seria preciso ligar o Alertmanager para notificar e para não disparar em dobro, já que são duas réplicas do Prometheus. Uma regra no Prometheus só enxerga o dia, então o alerta de consumo do budget do mês não existiria. O Grafana já consulta o Query, que deduplica as réplicas, sem componente novo.

**O SLO nativo do Datadog, com burn rate.** Exigiria ligar os percentis na métrica e usar uma *threshold query* para contar as requisições até 100 ms. Também criaria um segundo budget, de no máximo 14 dias, porque a conta é um trial ([0044](0044-conta-do-datadog-trocavel.md)). O de 30 dias só existe no Thanos.

**O Datadog no centro, com o Grafana só replicando.** O SLO de 30 dias não cabe num trial de 14 dias, e o histórico some a cada troca de conta.

**Alertar o SLO com as métricas de APM, como no ToggleMaster** (`trace.http.server.request.*`). Elas são derivadas dos spans, não do histograma HTTP. O número do alerta não bateria com o do dashboard.

**Escolher agora um destino provisório, como um canal do Slack.** A frente de ITSM provavelmente refaria tudo, com severidade e roteamento.

## Consequências

- Os alertas ficam em dois lugares, e a regra F2 diz onde procurar cada um
- O Grafana roda com 1 réplica e sem persistência. Se o pod reinicia, o estado dos alertas zera, mas as regras voltam provisionadas
- A restrição da 0044 ("a janela dos SLOs precisa caber num trial") deixa de pesar, porque o SLO não está no Datadog
- Até a frente de ITSM, nenhum alerta "toca": a demonstração da frente de SRE usa as telas

## O que esta decisão não resolve

- **O destino, a severidade e o roteamento:** frente de ITSM

  > 25/12/2026 — o destino foi respondido pela [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md): o PagerDuty recebe o que chama, e o Slack recebe tudo. A severidade, pela [0084](0084-severidade-por-impacto-e-urgencia.md): quatro níveis, por impacto e urgência.

- **A correlação entre ferramentas:** um mesmo incidente pode disparar a sonda no Grafana e um monitor de APM no Datadog

  > 25/12/2026 — respondido em parte pela [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md): cada alerta chama ou só informa. Os dois deste exemplo continuam chamando, e juntá-los num incidente fica para a frente de ITSM.
  >
  > 25/12/2026 — respondido pela [0085](0085-um-incidente-por-falha.md): cada alerta olha só o seu trecho. Com o banco fora, toca o do Datadog, e a sonda espera 15 min.

## Onde aprofundar

- A 0005 e a [0023](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0023-datadog-como-codigo.md) do ToggleMaster.
- O [SLO](https://docs.datadoghq.com/service_management/service_level_objectives/), o [SLO por métrica](https://docs.datadoghq.com/service_management/service_level_objectives/metric/) e o [burn rate](https://docs.datadoghq.com/service_management/service_level_objectives/burn_rate/) do Datadog.
- O [provisionamento de alertas do Grafana](https://grafana.com/docs/grafana/latest/alerting/set-up/provision-alerting-resources/).
