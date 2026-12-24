# 0041 — A mesma consulta no Prometheus dá respostas diferentes

**Onde:** `solidarytech-gitops` (`platform/observability/kube-prometheus-stack`) · **Data:** 24/12/2026 · **Fase:** 5

## Sintoma

Em 24/12, o pod do Collector foi trocado às 16:52 UTC, e medi quanto tempo cada serviço ficou sem métrica nova. A mesma consulta (`target_info{job="otel-collector"}`), no mesmo endereço, deu dois resultados:

| Serviço | Primeira consulta | Segunda consulta |
|---|---|---|
| `donation-service` | 77 s | 90 s |
| `analytics-service` e `volunteer-service` | 47 s | 60 s |
| `ngo-service` | 47 s | 30 s |

## Investigação

- O Prometheus roda com 2 réplicas. Consultando cada pod direto, a réplica 1 dá sempre a primeira coluna, e a réplica 0, a segunda.
- As duas leem o mesmo Collector a cada 30 s, mas em momentos diferentes: antes da troca, a réplica 1 lia aos 23 e 53 s de cada minuto, e a réplica 0, aos 26 e 56 s.
- O Thanos Query, que junta as réplicas, também varia. Para uma troca seguinte, às 18:50 UTC, a mesma consulta deu 65 s e depois 50 s no `donation-service`.

## Causa

O Service do Prometheus manda cada chamada para uma das réplicas, e cada réplica tem as próprias amostras. No Thanos, a deduplicação escolhe uma delas para mostrar, e a escolha não é sempre a mesma.

## Solução

Depende do que se quer ver:

- **Gráficos e SLO: nada muda.** São taxas de 5 min ou mais, e uma diferença de 30 s não aparece.
- **Medir um intervalo curto**, como o de um incidente: consultar o Thanos **sem** deduplicação e juntar as amostras das duas réplicas. O resultado passa a ser um só.

As três trocas do Collector em 24/12, medidas assim:

| Troca (UTC) | `donation` | `ngo` | `analytics` e `volunteer` |
|---|---|---|---|
| 13:33 | 39 s | 39 s | 69 s |
| 16:52 | 74 s | 30 s | 44 s |
| 18:50 | 50 s | 20 s | 33 s |

**Lição:** com réplicas, um número medido em segundos precisa dizer de onde veio. O primeiro que registrei na [ADR 0044](../decisoes/0044-conta-do-datadog-trocavel.md) foi corrigido por isso.

## Como verificar

Repetir a consulta no Thanos com `dedup=false`: as séries aparecem em dobro, uma por réplica, e o resultado não muda entre uma chamada e outra.
