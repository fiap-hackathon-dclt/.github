# 0015 — O processamento de cada mensagem é filho do trace da doação, com link

**Status:** aceita · **Domínio:** Observabilidade · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

## Contexto

A [0009](0009-consumidor-da-fila-de-doacoes.md) decidiu que o trace atravessa a fila, e o índice diz "num trace só". A [0010](0010-consumidor-soma-arrecadacao-por-causa.md) deixou em aberto se o trace do consumidor é filho do trace da doação ou um trace separado.

No ToggleMaster, o `analytics-service` usou só span link. O motivo foi que cada leitura da fila traz até 10 mensagens de traces diferentes, e um span tem um pai só.

A [convenção de mensageria do OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/), em status *Development*, diz:

- *"Exclusively for single messages scenarios, the 'Process' span MAY use the message's creation context as its parent"*
- *"the 'Process' or 'Receive' span SHOULD link to the message's creation context"*
- as instrumentações *"SHOULD document whether they use the message creation context as a parent"*

O `analytics-service` desta fase processa cada mensagem num span próprio.

## Decisão

O span de processamento de cada mensagem usa como **pai** o contexto da doação, lido do `traceparent` nos atributos da mensagem, e também tem um **link** para ele.

Esta ADR é o registro que a convenção pede de quem usa o contexto da mensagem como pai.

## Alternativas descartadas

**Só link, como no ToggleMaster.** É o padrão da convenção, mas o APM mostraria dois traces ligados, uma demonstração mais fraca do critério de rastrear requisições entre microsserviços. O motivo do ToggleMaster vale para um span que cobre o lote inteiro; aqui cada mensagem tem o próprio span.

**Só pai, sem link.** A convenção pede o link sempre.

## Consequências

- O APM mostra uma linha do tempo só: `POST /donations`, o envio para a fila, o processamento, o `GET /ngos/<id>` e a transação no DynamoDB
- O "num trace só" da 0009 se sustenta
- A duração total do trace inclui o tempo de espera na fila. A latência do `POST /donations` não muda, porque o span HTTP termina na resposta
- Se a convenção mudar ao se estabilizar, esta decisão é revista

## O que esta decisão não resolve

- Como o APM monta o trace quando os spans do consumidor chegam minutos depois, com a fila acumulada
- Se a leitura do lote ganha um span próprio (*Receive*)

## Onde aprofundar

O desafio `05-instrumentacao-otel.md` do [`analytics-service` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/analytics-service), para o padrão só com link.
