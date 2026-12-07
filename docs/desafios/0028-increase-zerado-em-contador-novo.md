# 0028 — Num contador recém-criado, o `increase()` do Prometheus dá zero

**Onde:** `solidarytech-gitops` (`platform/observability`) · **Data:** 07/12/2026 · **Fase:** 5

## Sintoma

Na validação da [ADR 0047](../decisoes/0047-metricas-http-no-padrao-estavel.md), 16 requisições foram feitas ao `ngo-service` e ao `volunteer-service`. A consulta dos últimos 5 minutos deu zero em todas as séries:

```
sum by (exported_job, http_route, http_request_method, http_response_status_code) (increase(http_server_request_duration_seconds_count[5m]))

{exported_job="solidarytech/ngo-service", http_route="/ngos", http_request_method="GET", http_response_status_code="200"} => 0
{exported_job="solidarytech/volunteer-service", http_route="/volunteers", http_request_method="POST", http_response_status_code="400"} => 0
```

Na mesma hora, o valor bruto do contador batia com o tráfego:

```
{exported_job="solidarytech/ngo-service", http_route="/ngos", http_request_method="GET", http_response_status_code="200"} => 5
{exported_job="solidarytech/volunteer-service", http_route="/volunteers", http_request_method="POST", http_response_status_code="400"} => 1
```

## Investigação

- As séries nasceram com o teste. Depois do rollout (15:11 e 15:14 UTC), só o `/health` tinha sido chamado, e ele fica fora da telemetria (`OTEL_PYTHON_FLASK_EXCLUDED_URLS`).
- O SDK acumula o contador e o exporta a cada 60 s, o Collector expõe o acumulado, e o Prometheus raspa a cada 30 s. A primeira amostra que o Prometheus vê já vale 5, e as seguintes também.
- O `increase()` e o `rate()` calculam a diferença entre as amostras dentro da janela. Sem uma amostra anterior valendo 0, o salto de 0 para 5 fica de fora.

## Causa

É um comportamento conhecido do Prometheus: quando um contador já nasce com valor, a primeira contagem de cada série não entra no `increase()` nem no `rate()`.

Cada combinação de rota, método e status é uma série, e cada pod novo cria séries novas, porque o `exported_instance` muda. Num serviço com pouco tráfego, as primeiras requisições depois de cada deploy somem das taxas.

## Solução

Em aberto. Na validação, a prova passou a ser o valor bruto do contador. O efeito sobre os SLIs de latência e de taxa de erro entra na análise da etapa 3, quando eles forem escritos.

**Lição:** num serviço sem movimento, o tráfego de teste se confere pelo valor bruto do contador. O `increase()` só mostra tudo quando a série já existia antes do teste.

## Como verificar

Gerar tráfego num serviço recém-implantado, esperar duas raspagens e comparar o `increase(...[5m])` com o valor bruto do `..._count`.
