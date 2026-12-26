# 0045 — O monitor composto nasceu sem estado, porque um dos dois nunca mediu nada

**Onde:** `solidarytech-iac` (`datadog`) · **Data:** 25/12/2026 · **Fase:** 5

## Sintoma

Depois do merge do [iac #32](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/32), 14 dos 15 monitores estavam em OK. O composto da fila ([ADR 0085](../decisoes/0085-um-incidente-por-falha.md)) estava em **No Data**, e continuava assim 12 min depois. Os dois monitores que ele combina apareciam em OK.

## Investigação

Além da cor, a API mostra os grupos que cada monitor já avaliou:

| Monitor | Cor | Grupos avaliados |
|---|---|---|
| Falhas no processamento (E3), um dos dois do composto | OK | nenhum |
| Falhas no envio (E2) | OK | nenhum |
| Pai do composto, o outro dos dois | OK | 1 |
| Os outros 11 | OK | 1 cada |
| Composto | No Data | nenhum |

O E2 e o E3 são os únicos que contam só erros. Em 6 h, foram 3.295 doações processadas e nenhum erro: a métrica `trace.Consumer.errors` não teve nenhum ponto. As consultas abaixo, dos últimos 5 min, mostram a diferença:

| Consulta | Séries | Valor |
|---|---|---|
| `errors` | 0 | — |
| `errors + 0 * hits` | 1 | 0 |
| `errors / hits`, de um serviço que não existe | 0 | — |
| A mesma, `+ 0 * hits` do `analytics-service` | 1 | 0 |

## Causa

**Um monitor que nunca recebeu dado não é avaliado.** O verde do E3 era a cor padrão, e não uma medida. A [documentação](https://docs.datadoghq.com/monitors/configuration/#no-data) avisa que o monitor precisa ter avaliado algum dado antes de reagir à falta dele.

O composto combina o estado dos dois. Quando um deles não tem dado, ele [fica no último estado conhecido](https://docs.datadoghq.com/monitors/types/composite/#computing-trigger-conditions), e um composto recém-criado não tem nenhum.

A mesma causa tem um caso pior, que não aparece na tela. Numa manhã em que o `ngo-service` não sobe, quem nunca recebeu dado é o pai. Pela tabela da documentação, o composto também fica parado, e **não tocaria** com as doações falhando.

## Solução

As duas consultas, a do E3 e a do pai, passam a somar `0 ×` as doações processadas ([iac #33](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/33)). A métrica das doações tem dado sempre que há doação na fila, então passa a existir um valor para avaliar.

O zero não muda a conta. Nos 43 erros reais do `volunteer-service` em 24/12, a contagem e a taxa deram o mesmo resultado com e sem ele.

O Datadog tem uma função para isso, a `default_zero()`, mas a [documentação](https://docs.datadoghq.com/dashboards/functions/interpolation/#default-zero) pede para evitá-la em taxa de erro, que é o caso do pai.

Deu certo em 25/12: 2 min 30 s depois do apply, o E3 tinha um grupo avaliado, e o composto passou de No Data a OK, sem nenhuma falha. O E2 ficou como estava, porque nenhum composto depende dele.

**Lição:** monitor verde não quer dizer monitor medindo. No Datadog, a diferença está nos grupos avaliados, e não na cor.

## Como verificar

- **O E3:** o composto fica em OK poucos minutos depois do apply, sem precisar de nenhuma falha. Confirmado na subida de 26/12: às 08:43, 15 min depois do apply, os 15 monitores estavam em OK
- **O pai:** o ambiente sobe com o `ngo-service` parado, e o composto dispara. Falta fazer, no teste de falha provocada
