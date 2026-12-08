# 0048 — `donation-service`: `otelpgx` no banco, span de envio à fila e desligamento gracioso

**Status:** aceita · **Domínio:** Observabilidade · Serviços · **Data:** 07/12/2026 · **Fase:** 5 · **Validação:** validada em 08/12. No compose, uma doação gerou `POST /donations`, `query INSERT` (com `prepare INSERT` no primeiro uso), `send solidary-donations` e `SQS.SendMessage` no mesmo trace. A mensagem no ElasticMQ levou o `traceparent` do span de envio, e o span do banco não trouxe os valores da consulta. No `docker compose stop`, o serviço parou em 591 ms sem perder o span de uma doação feita logo antes. No cluster, as duas réplicas usam 7 Mi cada, o log de erro chega ao Loki com o `trace_id`, e o `analytics-service` continuou somando as doações. Na 2d, também no compose, o span `process` do `analytics-service` saiu com o span de envio como pai e com link para ele, no mesmo trace da doação

## Contexto

A [0046](0046-instrumentacao-dos-servicos.md) decidiu o SDK no código dos serviços Go (I1). Ler o `donation-service` e o código-fonte das bibliotecas antes de escrever deixou quatro pontos sem resposta:

- **Banco:** não existe biblioteca oficial do OpenTelemetry para PostgreSQL em Go. As opções são da comunidade: o `otelpgx` (v0.14.0, 03/12), um tracer do próprio driver pgx, e o `otelsql` (v0.44.0, 09/2026), que envolve qualquer driver do `database/sql`.
- **Fila:** o `otelaws` v0.73.0 cria um span de cliente (`SQS.SendMessage`) e injeta o `traceparent` só no cabeçalho HTTP da chamada à AWS, não nos atributos da mensagem. O consumidor não o veria.
- **Goroutine:** o envio à fila roda numa goroutine com `context.Background()`, e por isso sai do trace. Com o contexto da requisição, ele seria cancelado quando a resposta termina.
- **Encerramento:** o serviço não tem desligamento gracioso, só um `log.Fatal(http.ListenAndServe(...))`. No SIGTERM, a telemetria ainda não exportada se perde.

## Decisão

| # | Decisão |
|---|---|
| **D3** | **`otelpgx` no banco**, ligado pelo `stdlib.OpenDB`. O serviço continua com um `*sql.DB`, e os parâmetros das consultas ficam fora dos spans |
| **D4** | **Um span `PRODUCER` manual em volta do envio**, e o contexto dele vai nos atributos da mensagem. O span do `otelaws` fica como filho dele |
| **D5** | **A goroutine recebe `context.WithoutCancel(r.Context())`**: continua no trace e não é cancelada quando a resposta termina |
| **D6** | **Desligamento gracioso no SIGTERM:** o servidor termina as requisições em andamento (até 10 s) e depois exporta a telemetria pendente |

## Alternativas descartadas

**`otelsql`.** É genérico, mas não vê os eventos do driver, e a última versão saiu três meses antes desta decisão.

**Só o span do `otelaws`, com o contexto do span HTTP na mensagem.** Seria menos código, mas o processamento ficaria pendurado no HTTP, sem nada no trace marcando a passagem pela fila.

**Enviar à fila antes de responder.** O trace ficaria mais limpo, mas o `POST` passaria a esperar o SQS: o comportamento do serviço mudaria por causa da telemetria.

**Manter o encerramento abrupto.** Cada deploy perderia, nas duas réplicas, o último lote de spans e logs e até 60 s de métricas.

## Consequências

- No `donation-service`, uma doação vira os spans `POST /donations`, `query INSERT`, `send <fila>` e `SQS.SendMessage`. No primeiro uso do comando em cada conexão, um `prepare INSERT` aparece dentro da consulta
- O span de envio pode terminar depois do span HTTP, porque o envio continua depois da resposta
- O `donor_name` não chega ao Datadog pelos spans do banco
- O processamento no `analytics-service` (2d) será filho do span de envio, como pede a [0015](0015-processamento-filho-do-trace-da-doacao.md)

## O que esta decisão não resolve

- Uma doação respondida logo antes do SIGTERM ainda pode perder o envio, porque a goroutine não é esperada. Isso já acontece hoje, e o desligamento gracioso só diminui a janela
- Os exportadores fixos em gRPC não leem o `OTEL_EXPORTER_OTLP_PROTOCOL` do chart. Hoje os dois dizem gRPC, então não há efeito

## Onde aprofundar

O `otel.go`, o `sqs.go` e o `main.go` do [`evaluation-service` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/evaluation-service), e a convenção de [spans de mensageria do OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/).
