# 0029 — O `otel.go` do ToggleMaster reprova no lint com o `otel` v1.48.0

**Onde:** `solidarytech-microservices` (`donation-service`) · **Data:** 07/12/2026 · **Fase:** 5

## Sintoma

O `otel.go` do `donation-service` foi escrito a partir do `evaluation-service` do ToggleMaster ([ADR 0046](../decisoes/0046-instrumentacao-dos-servicos.md), I1). Compilou e passou nos testes, mas o golangci-lint v2.14.0, o mesmo do CI, reprovou:

```
otel.go:14:2: SA1019: go.opentelemetry.io/otel/log/global is deprecated: Use the equivalent APIs in [go.opentelemetry.io/otel]. (staticcheck)
otel.go:59:2: SA1019: go.opentelemetry.io/otel/log/global.SetLoggerProvider is deprecated: Use [otel.SetLoggerProvider] instead. (staticcheck)
```

## Investigação

- O ToggleMaster usava o `otel` v1.46.0. No v1.48.0 (03/12), a API de logs passou para o pacote principal: `otel.SetLoggerProvider` e `otel.GetLoggerProvider`.
- Trocar só a chamada não bastava: se o `otelslog` continuasse lendo o provedor do pacote antigo, os logs deixariam de chegar ao Collector sem erro nenhum.
- No código-fonte do `otelslog` v0.21.1 (05/12), o handler lê `otel.GetLoggerProvider()`, o mesmo lugar onde o `otel.SetLoggerProvider` grava.

## Causa

A referência foi escrita para uma versão anterior da biblioteca, e o lint do CI trata API obsoleta como erro.

## Solução

`otel.SetLoggerProvider(loggerProvider)` no lugar do `global.SetLoggerProvider`, e o import do `log/global` removido. O lint passou a dar 0 problemas.

**Lição:** código copiado de um projeto anterior passa pelo lint da versão atual antes de ir para o PR. Numa troca de API de telemetria, também é preciso conferir que a outra ponta lê do mesmo lugar, porque a falha é silenciosa.

## Como verificar

No compose, um log de erro do `donation-service` chega ao Collector com o `Trace ID` e o `Span ID` da requisição. Conferido em 07/12.
