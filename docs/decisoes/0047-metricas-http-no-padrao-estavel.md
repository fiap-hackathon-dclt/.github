# 0047 — Métricas HTTP no padrão estável do OpenTelemetry, nos quatro serviços

**Status:** aceita · **Domínio:** Observabilidade · FinOps · **Data:** 07/12/2026 · **Fase:** 5 · **Validação:** validada em 07/12. No cluster, o `ngo` e o `volunteer` passaram a emitir só a `http_server_request_duration_seconds`, com `http_route`, `http_request_method` e `http_response_status_code`, sem `http_host`, e com os limites do histograma em segundos (0,005 a 10). As contagens bateram com o tráfego do teste (5, 2, 3, 5 e 1), e a métrica antiga não tem mais séries ativas. No `donation-service`, em Go, o `otelhttp` v0.73.0 emite a mesma métrica com os mesmos rótulos, e as contagens também bateram com o tráfego (3, 3 e 1)

## Contexto

Na validação da 2b ([ADR 0046](0046-instrumentacao-dos-servicos.md)), o Flask emitiu as métricas HTTP no padrão antigo das convenções semânticas do OpenTelemetry:

```
http_server_duration_milliseconds{http_target, http_status_code, http_method, http_host, net_host_name, http_server_name, ...}
```

O padrão estável, que as bibliotecas atuais do Go usam, é outro:

```
http_server_request_duration_seconds{http_route, http_response_status_code, http_request_method, ...}
```

A instrumentação do Python troca de padrão pela variável `OTEL_SEMCONV_STABILITY_OPT_IN`: `http` emite só o estável, e `http/dup`, os dois.

O rótulo `http_host` do padrão antigo guarda o cabeçalho `Host` de quem chamou. No teste, ele gravou `localhost:18081`, vindo do port-forward: cada `Host` diferente vira uma série nova.

## Decisão

**`OTEL_SEMCONV_STABILITY_OPT_IN=http` nos serviços Python**, no `extraEnv` do values de cada um e no docker-compose. Os quatro serviços passam a emitir a mesma métrica, com os mesmos rótulos.

## Alternativas descartadas

**Manter o padrão antigo no Python.** Cada consulta de SLI e cada painel teria de tratar dois nomes de métrica e dois conjuntos de rótulos.

**`http/dup`, os dois padrões ao mesmo tempo.** Dobra as séries, e no Datadog cada série customizada é cobrada.

> 07/12/2026 — o Datadog fica sempre no plano gratuito, e o custo dele deixa de ser argumento. O descarte continua valendo: as séries HTTP do `ngo` e do `volunteer` dobrariam no Prometheus, e cada consulta teria de escolher entre os dois nomes.

## Consequências

- Um SLI de latência ou de taxa de erro é uma consulta só para os quatro serviços
- A unidade passa a ser segundos, a convenção do Prometheus
- Sem o `http_host`, um cliente não cria séries novas só por mandar outro `Host`
- Os atributos dos spans também mudam de nome (`http.request.method`, `http.response.status_code`), e o Datadog lê os dois padrões
- As séries antigas do `ngo` e do `volunteer` param de crescer e somem com a retenção, ou no próximo destroy

## O que esta decisão não resolve

- Se o Go usa mesmo o padrão estável por padrão: conferido na 2c

  > 07/12/2026 — pelo código-fonte, sim: o `otelhttp` v0.73.0 só registra a `http.server.request.duration`, das convenções v1.45.0. A confirmação no Prometheus fica para a validação da 2c.

## Onde aprofundar

As [convenções semânticas de HTTP do OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/http/http-metrics/) e o guia de migração para o padrão estável.
