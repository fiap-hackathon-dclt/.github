# 0049 — `analytics-service`: o SQS instrumentado só no `DeleteMessage`, as métricas de negócio em português e a lista de causas obrigatória

**Status:** aceita · **Domínio:** Observabilidade · Serviços · **Data:** 07/12/2026 · **Fase:** 5 · **Validação:** validada em 08/12. No compose, três doações processadas não geraram nenhum span `SQS.ReceiveMessage`, e o `SQS.DeleteMessage` saiu dentro do `process` (D7). No cluster, as métricas saíram como `solidarytech_doacoes_valor_total{causa="…"}`, com 20, 30,5 e 5, os mesmos valores do `/totais/causas`, e `solidarytech_doacoes_ong_inexistente_total` igual a 1 (D8). O pod sobe com a lista do gitops, e o teste `TestLoadConfigRequiresKnownCauses` cobre a falta dela (D9)

## Contexto

A [0046](0046-instrumentacao-dos-servicos.md) decidiu o SDK no código dos serviços Go. O que o `analytics-service` emite já estava definido: o span de processamento filho da doação, com link ([0015](0015-processamento-filho-do-trace-da-doacao.md)); um contador do valor arrecadado com o rótulo `causa` ([0010](0010-consumidor-soma-arrecadacao-por-causa.md)); um contador de doações para ONG inexistente ([0014](0014-ong-consultada-por-id-e-causa-desconhecida.md)); e a lista de causas conhecidas no values do gitops ([0013](0013-valor-gravado-no-evento-e-causas-conhecidas-na-metrica.md), I4 da 0046). Três pontos ficaram para a implementação:

- **Leitura da fila:** o consumidor chama o `ReceiveMessage` em laço, com espera de até 20 s. O `otelaws` v0.73.0 não tem filtro: ligado no cliente SQS, cada leitura vira um trace raiz, mesmo com a fila vazia, cerca de 4.300 por dia por pod.
- **Nomes das métricas:** nenhuma ADR os fixou.
- **Lista ausente:** sem a variável com a lista, o código teria de escolher entre não subir e seguir com uma lista vazia.

## Decisão

| # | Decisão |
|---|---|
| **D7** | **`otelaws` no cliente do DynamoDB e só na chamada `DeleteMessage` do SQS**, pela opção que o SDK aceita em cada operação. O `ReceiveMessage` fica sem span |
| **D8** | **As métricas de negócio em português**, como o rótulo `causa` e as rotas `/totais`: `solidarytech.doacoes.valor` (unidade `{BRL}`, rótulo `causa`) e `solidarytech.doacoes.ong_inexistente` |
| **D9** | **`CAUSAS_CONHECIDAS` obrigatória**, como as outras variáveis do serviço, numa lista separada por vírgula. Sem ela, o serviço não sobe |

## Alternativas descartadas

**O `otelaws` no cliente SQS inteiro.** Um trace `SQS.ReceiveMessage` a cada 20 s por pod enterraria as doações na lista do APM.

**Nada no SQS.** Uma falha ao apagar a mensagem só apareceria no log.

**Nomes em inglês, como as métricas do OpenTelemetry.** O rótulo `causa` e os totais em português destoariam do nome da métrica.

**Lista opcional.** Sem ela, toda causa viraria `outras`, e a métrica ficaria errada sem nenhum aviso.

## Consequências

- A lista de traces mostra só doações, e o `DeleteMessage` aparece dentro do processamento
- No Prometheus, as métricas devem aparecer como `solidarytech_doacoes_valor_total{causa="…"}` e `solidarytech_doacoes_ong_inexistente_total`, a conferir no cluster
- Os contadores sobem só depois que a transação do DynamoDB grava: uma mensagem repetida ou uma falha que volta para a fila não conta duas vezes
- O PR do gitops com a lista entra antes do código. Sem ele, o pod novo não sobe, e o antigo continua no ar
- O docker-compose também passa a precisar da lista

## O que esta decisão não resolve

- O span próprio da leitura do lote (*Receive*), em aberto desde a 0015
- O nome da tabela no span do `TransactWriteItems`: o `otelaws` v0.73.0 não o registra nessa operação

## Onde aprofundar

O [guia de middleware do SDK da AWS para Go v2](https://docs.aws.amazon.com/sdk-for-go/v2/developer-guide/middleware.html), que mostra como uma opção vale para um cliente ou para uma operação só, e as [regras de nomes das convenções semânticas do OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/general/naming/).
