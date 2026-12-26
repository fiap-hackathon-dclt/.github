# 0048 — O p95 do Thanos saiu quase o dobro do real

**Onde:** `donation-service` (histograma de latência) e as consultas no Thanos · **Data:** 26/12/2026 · **Fase:** 5

## Sintoma

A mesma rota, na mesma hora, com dois números. Em 24/12, das 19h às 20h (Brasília), o p95 do `GET /donations` era de 202 ms no Thanos e de 106 ms no Datadog. O 202 já estava no [desafio 0032](0032-get-donations-sem-paginacao.md) e na [ADR 0077](../decisoes/0077-get-donations-paginado-por-marcador.md), que vão alimentar o relatório.

## Investigação

- **O 202 é impossível.** A requisição mais lenta daquela hora levou 121 ms, pelo Datadog.
- **Até 100 ms, os dois concordam. Acima, não:**

  | Hora até as | p95 no Thanos | p95 no Datadog | Requisições em até 100 ms |
  |---|---|---|---|
  | 13h | 26 ms | 25 ms | 100% |
  | 17h | 97 ms | 96 ms | 96,4% |
  | 19h | 172 ms | 106 ms | 90,3% |
  | 20h | 202 ms | 106 ms | 84,5% |

- **Os dois contam as mesmas requisições.** Às 19h, o Thanos diz que 90,3% levaram até 100 ms, e o Datadog, que 90% levaram até 99 ms. A diferença está só no cálculo do p95.

## Causa

O Prometheus não guarda o tempo de cada requisição. Guarda quantas caíram em cada faixa. As faixas que vêm da instrumentação OpenTelemetry vão de 75 a 100 ms e, depois, direto de 100 a 250.

Para dar um número, o `histogram_quantile` supõe que as requisições se espalham por igual dentro da faixa. Às 20h, 84,5% levaram até 100 ms, e o p95 caiu na faixa seguinte:

```
100 + 150 × (95 − 84,5) ÷ (100 − 84,5) = 202 ms
```

Só que elas não estavam espalhadas: ficaram todas entre 100 e 121 ms.

## Solução

- **Os textos foram corrigidos.** O desafio 0032 e a ADR 0077 trazem agora o número do Datadog.
- **Para um p95 em milissegundos, vale o Datadog.** O do Thanos serve enquanto fica abaixo de 100 ms.
- **O SLO não muda.** Ele não usa p95: conta quantas requisições passaram de 100 ms, e 100 é o limite exato de uma faixa.
- **Nenhum alerta ou painel nosso muda.** Os limites de latência, de 250 e 500 ms, estão no Datadog, e nada no gitops usa `histogram_quantile`.

**Em aberto:** criar faixas entre 100 e 250 ms, com uma configuração no código de cada serviço. Só compensa se alguém precisar do p95 no Grafana.

## Como verificar

No Grafana, em *Explore*, com o horário em 24/12/2026, 20h, esta consulta dá 84,5. É uma contagem, e não uma estimativa:

```promql
100 * sum(rate(http_server_request_duration_seconds_bucket{exported_job="solidarytech/donation-service", http_route="/donations", http_request_method="GET", le="0.1"}[1h]))
/ sum(rate(http_server_request_duration_seconds_count{exported_job="solidarytech/donation-service", http_route="/donations", http_request_method="GET"}[1h]))
```

Se der menos de 95, o p95 passou de 100 ms, e o número do Thanos em milissegundos é só uma estimativa.

O Prometheus explica esse erro em [*Errors of quantile estimation*](https://prometheus.io/docs/practices/histograms/#errors-of-quantile-estimation).
