# 0046 — Instrumentação: SDK no Go, zero-code no Python, logs por OTLP e a telemetria ligada pelo chart

**Status:** aceita · **Domínio:** Observabilidade · Serviços · GitOps · **Data:** 07/12/2026 · **Fase:** 5 · **Validação:** validada em 08/12. Os quatro serviços estão instrumentados no cluster, ligados pelo bloco `otel` do chart. No compose, uma doação virou um trace só, com 11 spans no `donation`, no `analytics` e no `ngo-service`. No cluster, os logs chegam ao Loki com o `trace_id` nos serviços Python e Go, os quatro emitem a mesma métrica HTTP ([0047](0047-metricas-http-no-padrao-estavel.md)), e as métricas de negócio batem com os totais. No Datadog, o catálogo do APM mostra o `ngo-service`, o `donation-service` e o `analytics-service` com `env:prod`. O Flow Map, montado a partir dos traces, liga o `donation-service` à fila, a fila ao `analytics-service`, e este ao `ngo-service` e ao `ngo_db`. Na lista de spans, cada doação aparece em sequência, do `POST /donations` ao `SQS.DeleteMessage`

## Contexto

A [0038](0038-observabilidade-collector-no-meio-pilha-no-gitops.md) pôs a plataforma antes do código, e ela está no ar: o Collector recebe por OTLP e reparte para o Prometheus, o Loki e o Datadog. Nenhum serviço tem OpenTelemetry. O que instrumentar já está decidido: o trace atravessa a fila ([0009](0009-consumidor-da-fila-de-doacoes.md)), o processamento é filho do trace da doação, com link ([0015](0015-processamento-filho-do-trace-da-doacao.md)), e o consumidor emite as métricas de arrecadação por causa e de doações para ONG inexistente ([0010](0010-consumidor-soma-arrecadacao-por-causa.md), [0013](0013-valor-gravado-no-evento-e-causas-conhecidas-na-metrica.md) e [0014](0014-ong-consultada-por-id-e-causa-desconhecida.md)).

São dois serviços em Go (`donation`, `analytics`) e dois em Python (`ngo`, `volunteer`). No ToggleMaster, os em Go usaram o SDK no código, e os em Python, o `opentelemetry-instrument`. O Collector deste cluster é um Deployment que só recebe OTLP: não lê arquivo de log de nó.

Ler o código antes de decidir mostrou dois pontos que quebrariam a demonstração. O `donation-service` envia para a fila numa goroutine, depois da resposta, quando o contexto da requisição já foi cancelado. E o `ngo-service` passa `cursor_factory` a cada cursor, o que desliga os spans do banco em silêncio, como no desafio 2 do `flag-service` do ToggleMaster.

## Decisão

| # | Decisão |
|---|---|
| **I1** | **Go: SDK no código**, como o `otel.go` do ToggleMaster, com as bibliotecas oficiais de instrumentação do HTTP, do SQS e do DynamoDB, e uma da comunidade para o PostgreSQL, que não tem oficial ([0048](0048-donation-service-banco-fila-e-desligamento.md)) |
| **I2** | **Python: zero-code**, com `opentelemetry-instrument` no `CMD` e os pacotes fixados no `requirements.txt` |
| **I3** | **Logs por OTLP**, do SDK para o Collector. No stdout, para o `kubectl logs`: JSON nos serviços Go, e o `donation-service` passa do `log` para o `slog`; texto com o `trace_id` nos serviços Python |
| **I4** | **Dois contadores no `analytics-service`:** valor arrecadado, com o rótulo `causa`, e doações para ONG inexistente. A lista de causas conhecidas fica no values do serviço, no gitops, e começa com "Proteção Animal", "Educação", "Fome" e `desconhecida`; qualquer outra vira `outras` |
| **I5** | **Um bloco `otel` no chart base**, desligado por padrão e ligado no values de cada serviço. O PR do gitops entra antes do código |
| **I6** | **Um Collector no docker-compose**, com o exporter `debug`, para validar cada serviço antes do cluster |
| **I7** | **100% dos traces, com o `/health` fora deles** |

A implementação vai em sub-etapas, com parada entre elas: o chart; os dois serviços Python e o Collector local; o `donation-service`; o `analytics-service` com as métricas; e a prova no cluster.

## Alternativas descartadas

**Auto-instrumentação por eBPF no Go.** Imatura em Go e exige privilégio no nó.

**Biblioteca do Datadog nos serviços.** Prende o código ao fornecedor, o mesmo motivo da 0038.

**OTel Operator injetando a instrumentação no Python.** Mais um componente no cluster para o que um prefixo no `CMD` resolve.

**O Collector lendo os logs do nó (`filelog`).** Exige um segundo Collector em DaemonSet, com acesso ao disco do nó.

**A lista de causas no código.** Cada causa nova exigiria build e deploy.

**Variáveis OTel soltas no values de cada serviço.** O endereço do Collector ficaria repetido quatro vezes.

**Desligar a telemetria no ambiente local.** Nada poderia ser validado fora do cluster, onde cada tentativa leva cerca de 10 minutos entre CI, CD e sync.

**Amostrar os traces.** No volume da demonstração, o trace procurado poderia não existir.

## Consequências

- Uma doação vira um trace só no APM, do `POST /donations` à transação no DynamoDB, passando pelo `ngo-service`
- Os logs chegam ao Loki e ao Datadog com o `trace_id`, sem depender do formato do texto
- Mudar a lista de causas é um PR no gitops, sem build
- O gunicorn fica com 1 worker: com mais, o SDK precisa ser iniciado no hook `post_fork`
- Com 100%, o volume de traces cresce junto com o teste de carga da frente de SRE

> 07/12/2026 — descoberto na validação da 2b ([desafio 0027](../desafios/0027-service-instance-id-sobrescrito-no-fork.md)): nos serviços Python, o SDK troca o `service.instance.id` do chart por um UUID depois do `fork` do gunicorn. Lá, o pod se identifica pelo `k8s.pod.name`, que o Collector acrescenta.

## O que esta decisão não resolve

- Os SLIs, os SLOs e os dashboards: a frente de SRE
- O span próprio da leitura do lote (*Receive*), em aberto na 0015
- Mais de um worker no gunicorn

## Onde aprofundar

O desafio `05-instrumentacao-otel.md` do [`flag-service` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/flag-service), sobre o `cursor_factory`, e o `otel.go` do [`evaluation-service`](https://github.com/fiap-tech-challenge-devops/evaluation-service).
