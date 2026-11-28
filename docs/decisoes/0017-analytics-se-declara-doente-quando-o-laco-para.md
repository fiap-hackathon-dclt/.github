# 0017 — O analytics-service se declara doente quando o laço para, e a fila faz o retry

**Status:** aceita · **Domínio:** Serviços · Observabilidade · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

## Contexto

O `analytics-service` roda, num processo só, um laço que consome a fila e um servidor HTTP. No ToggleMaster, o `/health` do consumidor respondia pela parte HTTP e não enxergava o laço: se o laço morresse, o pod continuava saudável, sem consumir nada.

A [0014](0014-ong-consultada-por-id-e-causa-desconhecida.md) deixou em aberto o timeout e as tentativas da chamada ao `ngo-service`. Os serviços atuais registram logs em texto livre.

## Decisão

- **Saúde:** o laço registra um batimento a cada volta, e o `/health` responde 503 quando não há batimento há 60 s. O laço bate mesmo quando a leitura da fila falha. A sonda detecta um processo travado, não uma dependência fora do ar
- **`ngo-service`:** timeout de 3 s, sem retentativa no código. A retentativa é a volta da mensagem pela fila
- **Lote:** as mensagens de cada leitura são processadas uma por vez. A escala vem das réplicas
- **SIGTERM:** o serviço para de ler a fila, termina a mensagem em andamento com prazo próprio, deixa o resto do lote voltar para a fila e desliga o HTTP
- **Logs:** em JSON, com `log/slog`

## Alternativas descartadas

**`/health` sempre 200, como no ToggleMaster.** Um pod travado continuaria saudável.

**`/health` que testa o SQS e o DynamoDB.** Com uma dependência fora do ar, todos os pods seriam reiniciados em sequência, sem consertar nada.

**Retentativa com espera dentro do código.** Seguraria a mensagem além do tempo de invisibilidade dela, que voltaria para a fila em duplicata, sendo que a fila já faz o retry.

**Processar o lote em paralelo.** Mais vazão por pod, mais complexidade, e as réplicas bastam.

**Logs em texto livre.** O Loki e o APM teriam de extrair os campos por expressão regular.

## Consequências

- A *liveness probe* do Kubernetes usa o `/health`, e um laço travado reinicia o pod
- No pior caso, um lote leva 10 × 3 s = 30 s, o mesmo tempo de invisibilidade da mensagem. Uma mensagem pode voltar enquanto o lote ainda roda, e a duplicata é absorvida pelo marcador da [0012](0012-totais-do-consumidor-no-dynamodb.md)
- Até a frente de observabilidade, o `analytics-service` é o único serviço com logs em JSON

## O que esta decisão não resolve

- Os valores da sonda no manifesto: intervalo e número de falhas
- Uma *readiness probe* separada da *liveness*
- Logs em JSON nos outros serviços

## Onde aprofundar

O desafio `05-instrumentacao-otel.md` do [`analytics-service` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/analytics-service), para o consumidor que inspirou este.
