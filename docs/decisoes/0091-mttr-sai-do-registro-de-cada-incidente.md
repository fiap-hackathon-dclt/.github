# 0091 — O MTTR sai do registro de cada incidente, e não do PagerDuty

**Status:** aceita · **Domínio:** SRE · ITSM · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. O primeiro registro com os quatro horários é o da falha provocada: 17 min, do começo à volta ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md#o-resultado-em-30122026))

> Muda em parte a [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md), que dava como certo que o MTTR sairia do PagerDuty. O usuário notou que as alternativas nunca tinham sido discutidas.

## Contexto

O enunciado pede para o relatório mostrar como a observabilidade e as automações **reduzem** o MTTR, o tempo médio até a recuperação. Um número só não mostra isso: é preciso ver onde o tempo foi gasto.

O PagerDuty marca quando o **alerta** abriu e fechou, e não quando o **serviço** caiu e voltou. Dois casos reais:

| Caso | O serviço | O PagerDuty |
|---|---|---|
| ToggleMaster, 30/10 ([0033 de lá](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0033-pagerduty-em-stage-proprio.md)) | Voltou uns 2 min depois do alerta, com o self-healing | Fechou o incidente em 16 min |
| `GET /donations`, 24/12 ([desafio 0032](../desafios/0032-get-donations-sem-paginacao.md)) | Saiu da meta às 17h, e a correção entrou às 10h15 do dia seguinte | Não teria incidente: quem avisou foi um alerta de SLO, que vai só para o Slack ([0084](0084-severidade-por-impacto-e-urgencia.md)) |

No primeiro caso, o monitor olha os últimos minutos e demora a ver a melhora. No número do PagerDuty, o ganho da automação quase sumiria.

## Decisão

| # | Decisão |
|---|---|
| **Q1** | **Cada incidente guarda quatro horários:** começou, avisou, assumiu e voltou |
| **Q2** | **"Começou" e "voltou" vêm das métricas:** a primeira medida fora da meta e a primeira de volta a ela, na métrica que o alerta vigia |
| **Q3** | **"Avisou" e "assumiu" vêm do PagerDuty.** Nos alertas que só vão para o Slack, quem pegar o caso anota a hora |
| **Q4** | **O MTTR é a média do tempo entre "começou" e "voltou".** Os outros dois horários mostram onde ele foi gasto |
| **Q5** | **O preenchimento é à mão até o AIOps existir** ([0032](0032-copiloto-de-troubleshooting-com-ia.md)). Um painel no Grafana pode vir com ele |
| **Q6** | **As horas com o ambiente desligado não contam,** no MTTR nem em nenhuma outra métrica: é como se não houvesse tráfego. O SLO já era assim ([0059](0059-slis-e-slos-do-donation-service.md)) |

| Pedaço | De onde até onde | O que encurta |
|---|---|---|
| Detectar | começou → avisou | Os alertas e o Watchdog |
| Assumir | avisou → assumiu | O PagerDuty, que toca até alguém assumir |
| Resolver | assumiu → voltou | O diagnóstico do AIOps, a esteira e o Argo CD: em 25/12, foram 7 min 43 s do merge à produção |

## Alternativas descartadas

**O PagerDuty, como a 0083 previa.** É automático e sabe quem assumiu. Mas mede o alerta, e só vê o que chega nele.

**O Datadog.** Calcula sozinho, com o Incident Management. Mas a conta é trocada a cada 14 dias ([0044](0044-conta-do-datadog-trocavel.md)), e o histórico vai junto.

**Um painel no Grafana desde já.** Ficaria pronto para mostrar. Mas alguém precisa gravar cada incidente numa métrica, e esse seria o trabalho do AIOps.

## Consequências

- **O caso de 24/12 fica em 5 h 15 min.** Foram 2 h 15 min do começo ao aviso, às 19h15, e 3 h do aviso à volta. A hora em que alguém assumiu não ficou registrada, porque o alerta só aparecia na tela
- **Num incidente que atravessa a noite, o intervalo desligado é descontado.** Em 24/12, foram 12 h, das 21h35 às 9h35. O relógio do PagerDuty contaria todas
- **Num vazamento lento, o começo é aproximado.** Naquele dia, a parcela de requisições lentas passou de 1% às 17h, oscilou e só ficou acima a partir das 18h15
- **O atraso do "resolvido" deixa de pesar.** O Grafana pode levar até 5 min para avisar que passou ([0087](0087-o-mesmo-aviso-uma-vez-por-subida.md)), e isso não entra mais na conta

  > 30/12/2026 — em parte. O erro é medido numa janela de 5 min, e a medida só voltou à meta 5 min depois de o defeito sair dos pods. Esse atraso continua na conta.

- **Os horários têm prazo para ser copiados.** O Thanos guarda 30 dias, e os prazos de post-mortem da 0084 cabem nisso
- **A precisão é de 1 a 2 min,** porque a métrica sai a cada 60 s e é lida a cada 30 s
- **A média, sozinha, engana.** Serão poucos incidentes, e um [relatório do Google](https://sre.google/resources/practices-and-processes/incident-metrics-in-sre/) mostra que o MTTR serve mal para ver tendência. O relatório leva a média e os pedaços de cada caso

## O que esta decisão não resolve

- **Onde o registro mora.** É uma das perguntas em aberto na 0032. Até lá, ele fica nos [desafios](../desafios/README.md), como o de 24/12

## Onde aprofundar

- [*Incident Metrics in SRE*](https://sre.google/resources/practices-and-processes/incident-metrics-in-sre/), do Google: simula incidentes e mostra por que uma média melhor nem sempre quer dizer que algo melhorou.
- A [linha do tempo do desafio 0032](../desafios/0032-get-donations-sem-paginacao.md#linha-do-tempo): o caso inteiro, da primeira medida à prova final.
