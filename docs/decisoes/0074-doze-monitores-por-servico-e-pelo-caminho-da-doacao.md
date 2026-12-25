# 0074 — Doze monitores: os quatro serviços e o caminho da doação pela fila

**Status:** aceita · **Domínio:** SRE · Observabilidade · **Data:** 24/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 25/12, o [PR #31](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/31) criou os 12 no Datadog. Cerca de meia hora depois, com o tráfego normal, todos estavam em OK. Falta provocar uma falha, inclusive a do T1, com o `analytics-service` parado

> Detalha a etapa 1 da [0073](0073-golden-signals-no-datadog.md): os monitores com o dado que já chega ao Datadog.

## Contexto

O ToggleMaster tinha 8 monitores, de taxa de erro e p95 em 4 serviços. O consumidor da fila ficou de fora, com o motivo no [código](https://github.com/fiap-tech-challenge-devops/togglemaster-iac/blob/main/datadog/monitors.tf): ele não tem requisição HTTP e "precisa de query própria".

Aqui, repetir a mesma lista deixaria passar as falhas que ninguém vê:
- o `donation-service` responde 201 sem esperar o envio à fila ([0048](0048-donation-service-banco-fila-e-desligamento.md)). Se o SQS recusar, a doação fica salva, mas nunca entra nos totais;
- a fila tenta 5 vezes, uma a cada 30 s. Depois disso, a doação vai para a DLQ.

O dado para vigiar isso já existe nos traces: o span de envio e o de processamento são marcados como erro quando falham.

## Decisão

| # | Monitor | Quantos | A falha que ele pega |
|---|---|---|---|
| **L1** | p95 de cada serviço | 4 | Banco lento, serviço sobrecarregado |
| **L2** | p95 do processamento da fila | 1 | `ngo-service` ou DynamoDB lentos, vistos pela doação |
| **E1** | Taxa de 5xx de cada serviço | 4 | Banco fora, permissão perdida, deploy com defeito |
| **E2** | Doação que não chegou à fila | 1 | O SQS recusa o envio, com a resposta em 201 e o SLO em 100% |
| **E3** | Doação que falhou no processamento | 1 | `ngo-service` fora do ar |
| **T1** | Doações publicadas × processadas | 1 | `analytics-service` parado |

## Alternativas descartadas

**Só os 8 por serviço, como no ToggleMaster.** Não enxergam a fila: a doação perdida passaria em silêncio.

**Mais 4, de queda de tráfego por serviço.** Todo o tráfego daqui vem do k6. Se ele para, os 4 disparam sem falha nenhuma, o mesmo motivo que tirou o alerta de "sem tráfego" da [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md). O que só eles pegariam é um serviço sem nenhum pod, e a etapa 2 da 0073 cobre isso pelos pods. Com usuários reais, vale revisitar.

**Erro na chamada do `analytics-service` ao `ngo-service`.** Uma ONG inexistente devolve 404, que a instrumentação conta como erro ([desafio 0031](../desafios/0031-ong-inexistente-aparece-como-erro-no-apm.md)). O E3 não tem esse problema.

**p95 do banco no `ngo-service`.** A métrica dá um valor falso ([desafio 0042](../desafios/0042-histograma-do-banco-no-ngo-service.md)). A lentidão do banco aparece no L1.

## Consequências

- **O T1 não depende do volume:** se o k6 para, publicadas e processadas caem juntas
- **O `donation-service` passa a ter alerta nas duas ferramentas:** o acordo no Grafana, o sintoma no Datadog
- **O `volunteer-service` fora do ar só aparece na etapa 2,** porque sem pod não há trace

## O que esta decisão não resolve

- Os limiares e as janelas de cada monitor

  > 25/12/2026 — respondido pela [0078](0078-limiares-dos-doze-monitores.md).
- Como evitar vários alertas para a mesma falha. Com o banco do `donation-service` fora, por exemplo, disparam a sonda, o SLO e a taxa de 5xx dele

  > 25/12/2026 — respondido pela [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md): cada alerta chama ou só informa. Neste exemplo, disparam 5 e chamam 2. Com a [0085](0085-um-incidente-por-falha.md), do mesmo dia, chama 1.
- O tráfego do `volunteer-service`: hoje ninguém o chama, e os 2 monitores dele ficariam sem dado

  > 24/12/2026 — respondido pela [0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md): o cadastro foi publicado, e o k6 passou a usá-lo. O serviço recebe de 32 a 40 requisições a cada 5 min
- A conta do T1 quando uma das séries some. A documentação do Datadog não diz como fica, e esse é justamente o caso do `analytics-service` parado. Precisa de um teste

  > 25/12/2026 — respondido em parte pela [0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md): a página das funções do Datadog diz que, com `as_count()`, o ponto que falta vale zero. O teste continua pendente.

## Onde aprofundar

- As [métricas de trace](https://docs.datadoghq.com/tracing/metrics/metrics_namespace/) do Datadog e a [avaliação de monitores com `as_count()`](https://docs.datadoghq.com/monitors/guide/as-count-in-monitor-evaluations/).
- A [0029 do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0029-dois-golden-signals.md), com os dois sinais que ficaram de fora lá.
