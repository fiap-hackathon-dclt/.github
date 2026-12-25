# 0072 — O monitor de queda total avisa pela falta de dados

**Status:** aceita · **Domínio:** Observabilidade · SRE · **Data:** 24/12/2026 · **Fase:** 5 · **Validação:** validada em 25/12. Em 24/12, com a aplicação no ar e o envio desligado pelo gitops ([PR #27](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/27)), a métrica parou às 13:52:12, e o monitor foi para `NO DATA` às 14:02:24, 10 min 12 s depois. Religado pelo [PR #28](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/28), o envio voltou às 15:50:27, e o monitor retornou a `OK`. Na [subida de 25/12](https://github.com/fiap-hackathon-dclt/solidarytech-iac/actions/runs/51784026383), ele nasceu às 9h34min56s, recebeu o primeiro dado às 9h38min26s e não avisou nada nesse intervalo

> Detalha a D2 da [0065](0065-stage-datadog-e-monitor-de-queda-total.md) e supera a [0070](0070-stage-datadog-no-apply-e-no-observability.md) em um ponto: a checagem do cluster.

## Contexto

A 0065 decidiu o sinal e o tempo: 10 minutos sem a `otel.datadog_exporter.metrics.running`. Faltava escolher o que o Datadog faz quando a métrica some, e como o monitor não alarma na subida, quando ele nasce antes de o Collector começar a enviar.

Medido no nosso ambiente, em 24/12:

- o Collector envia métricas ao Datadog a cada ~11 s;
- a primeira métrica chega ao Collector de 2 a 3 min depois do fim do `addons` (120, 195 e 165 s nas subidas de 18, 20 e 24/12);
- sem tráfego, elas continuam: em 20/12, mais de 8 min sem nenhuma requisição, e nenhuma falha na série.

A documentação do Datadog diz que um monitor só avisa sobre falta de dados depois de ter avaliado algum dado.

## Decisão

- **Sem dados na janela de 10 min, o monitor vai para `NO DATA` e avisa:** `on_missing_data = "show_and_notify_no_data"`
- **`require_full_window = false`:** com `true`, uma janela incompleta cancela a avaliação
- **O `IaC — Observability` aplica o stage sem checar se o cluster existe**

## Alternativas descartadas

**Tratar a falta de dados como zero.** O monitor iria para `ALERT`, mais visível, e pegaria também o Collector que nunca começou a enviar. Em troca, alarmaria em toda subida, até a primeira métrica chegar.

**Zero, esperando o Collector antes de criar o monitor.** Sem alarme falso, mas com mais um job no Apply e acesso dele ao cluster.

**`notify_no_data` com `no_data_timeframe`.** É a forma antiga. O Datadog recomenda trocá-la pela `on_missing_data`.

**Manter a checagem do cluster, da 0070.** A razão dela era o monitor alarmar com o ambiente desligado. Pela regra da documentação, um monitor que nunca recebeu dados não avisa.

## Consequências

- **O aviso sai de 10 a 11 min depois da queda:** a janela de 10 min, avaliada a cada minuto
- **O estado na lista é `NO DATA`,** e não `ALERT`
- **Um ponto cego:** um ambiente em que o Collector nunca começa a enviar não gera aviso. O Argo CD mostra o erro, e o dashboard de SLO fica vazio, porque as métricas passam pelo Collector. Uma API key inválida é barrada antes, no `IaC — Observability`
- **Ele também dispara com o cluster de pé,** se pararem o Collector, a saída pela internet ou os quatro serviços, que são a origem das métricas. A mensagem do alerta lista as causas na ordem de conferir
- **Um alarme falso raro:** mudar um monitor nos 10 min seguintes a um destroy

## O que esta decisão não resolve

- **A região de DR.** A consulta olha qualquer origem. Uma segunda região mandando métricas para a mesma conta esconderia a queda da primeira
- **O destino e a severidade do aviso:** frente de ITSM

  > 25/12/2026 — respondido: vai para o PagerDuty e para o Slack ([0083](0083-pagerduty-chama-e-slack-recebe-tudo.md)), como SEV1 ([0084](0084-severidade-por-impacto-e-urgencia.md)).

- **Ver acontecer:** o monitor quieto na subida, e avisando numa parada real

  > **24/12/2026: avisando, visto.** Num teste que parou o envio de propósito, o aviso saiu 10 min 12 s depois, e o monitor voltou a `OK` com o envio religado.

  > **25/12/2026: quieto na subida, visto.** Foram 3 min 30 s entre a criação do monitor e o primeiro dado, e a linha do tempo dele no Datadog só tem o evento de criação. **O que isso não prova:** a regra da documentação sozinha. O intervalo foi menor que a janela de 10 min, então o monitor ficaria quieto de qualquer jeito. A regra só seria testada numa subida em que o Collector demorasse mais que isso.

## Onde aprofundar

- [Falta de dados](https://docs.datadoghq.com/monitors/configuration/#no-data) nos monitores do Datadog.
- [A troca de `notify_no_data` por `on_missing_data`](https://docs.datadoghq.com/monitors/guide/on_missing_data/).
