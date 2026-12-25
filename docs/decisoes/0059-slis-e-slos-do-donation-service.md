# 0059 — SLIs e SLOs do `donation-service`: 99,9% de disponibilidade e 99% em até 100 ms, em 30 dias

**Status:** aceita · **Domínio:** SRE · Observabilidade · **Data:** 18/12/2026 · **Fase:** 5 · **Validação:** não validada

## Contexto

A frente de SRE do enunciado pede:
- pelo menos dois SLIs de golden metrics do `donation-service`, cada um com um SLO;
- o error budget calculado e apresentado;
- um dashboard só com SLI, SLO e budget;
- o SLA e o MTTR no relatório.

A métrica HTTP é a mesma nos quatro serviços ([0047](0047-metricas-http-no-padrao-estavel.md)): `http_server_request_duration_seconds`, com o serviço em `exported_job="solidarytech/donation-service"`. Ela tem um bucket em 0,1 s. O único tráfego do ambiente é o do k6 ([0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md)).

A medição de 17/12 no Thanos Query cobriu ~5 h (12:09–16:00 e 17:08–18:07 UTC):

| | POST /donations | GET /donations |
|---|---|---|
| Requisições | 2646 | 855 |
| p50 / p95 / p99 | 2 / 7 / 45 ms | 13 / 30 / 85 ms |
| Até 50 ms | 99,13% | 98,48% |
| Até 100 ms | 99,58% | 99,53% |
| Até 250 ms | 99,96% | 100% |

A disponibilidade foi de 100%. O p95 do GET subiu de 22 para 48 ms em 5 h, porque a lista não tem paginação.

## Decisão

| # | Decisão |
|---|---|
| **L1** | **Dois SLIs contados por requisição, no `/donations` (POST e GET):** disponibilidade = requisições sem 5xx ÷ total; latência = requisições em até 100 ms ÷ total. Um 4xx não gasta budget. O GET sem paginação fica dentro de propósito, porque a degradação dele é o que o SLO precisa mostrar. *Em 25/12, depois de aparecer no SLO, ela foi corrigida ([0077](0077-get-donations-paginado-por-marcador.md))* |
| **L2** | **As metas: 99,9% de disponibilidade e 99% das requisições em até 100 ms** |
| **L3** | **Janela de 30 dias corridos, calculada no Thanos Query.** Com o ambiente no ar ~10 h por dia, são ~300 h de operação. As horas desligadas não entram na conta, nem a favor nem contra |
| **L4** | **O SLO é código no gitops:** regras ([0061](0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md)), alertas ([0062](0062-sete-alertas-do-slo-no-grafana.md)) e dashboard ([0066](0066-dashboard-sre-com-cinco-paineis-por-slo.md)). A definição formal, o SLA e o MTTR ficam no relatório, como manda a [0004](0004-documentos-de-entrega-no-relatorio.md), e o relatório repete estes números |

## Alternativas descartadas

**Limite de 50 ms.** Só 98,48% do GET ficou abaixo dele na medição, então a meta de 99% nasceria descumprida.

**Limite de 250 ms.** Na medição, 99,96% e 100% das requisições ficaram abaixo dele. Com tanta folga, o SLO não enxergaria a degradação do GET.

**Deixar o GET sem paginação de fora.** Melhoraria o número e esconderia justamente o problema que o SLO existe para mostrar.

**Latência por percentil (p95 abaixo de X).** Um percentil não se converte em budget de requisições, e a conta deixaria de ser "eventos bons ÷ total".

## Consequências

- **Budget estimado para o mês:** ~700 requisições por hora no `/donations` × ~300 h ≈ 210 mil requisições. Isso permite ~210 erros e ~2.100 requisições lentas. É uma projeção a partir da medição de 17/12
- **No ritmo medido** (0,43% de lentas), o mês gasta ~43% do budget de latência. Se o GET continuar piorando, esse consumo sobe
- O SLO mede o uso simulado pelo k6 ([0054](0054-trafego-sintetico-com-k6-no-fargate.md))

## O que esta decisão não resolve

- **O valor do SLA e o MTTR:** ficam para o relatório
- **Um ponto cego da métrica do servidor:** um 502 ou 503 gerado pelo próprio ALB não aparece nela. A sonda da [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md) cobre parte disso
- **SLOs dos outros serviços**

## Onde aprofundar

[*Implementing SLOs*](https://sre.google/workbook/implementing-slos/), do SRE Workbook, sobre SLI como razão de eventos bons e sobre a escolha das metas. A [0047](0047-metricas-http-no-padrao-estavel.md), sobre a métrica, e a [0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md), sobre o tráfego.
