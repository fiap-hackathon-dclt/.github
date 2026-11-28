# 0013 — O evento leva o valor gravado, e a métrica só as causas conhecidas

**Status:** aceita · **Domínio:** Serviços · FinOps · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

## Contexto

Ao modelar os totais da [0010](0010-consumidor-soma-arrecadacao-por-causa.md) e da [0012](0012-totais-do-consumidor-no-dynamodb.md), apareceram duas falhas de dado.

**O valor do evento não é o valor gravado.** O `donation-service` grava o `amount` numa coluna `NUMERIC(10,2)`, mas publica e responde o valor como recebeu, porque o `RETURNING` traz só `id` e `created_at`. Uma doação de `10.555` é gravada como `10.56`, mas chega à fila e à resposta da API como `10.555`. Somados, os totais divergem do `donation_db`.

**A causa é texto livre.** O `ngo-service` aceita qualquer texto em `cause`, e o `POST /ngos` não tem autenticação. "Educação" e "educação" são causas diferentes, e cada causa nova vira uma série nova da métrica da 0010, e no APM cada série customizada é cobrada.

## Decisão

- **Valor:** o `INSERT` do `donation-service` passa a devolver o `amount` gravado (`RETURNING id, amount, created_at`), e o evento e a resposta passam a carregar esse valor. A mudança entra junto com a injeção do `traceparent` da [0009](0009-consumidor-da-fila-de-doacoes.md)
- **Causa na métrica:** o rótulo aceita só as causas de uma lista conhecida, e qualquer outra vira `outras`. O número de séries fica limitado, seja o que for cadastrado
- **Causa nos totais:** não é tratada. Os totais guardam a causa como ela vem do `ngo-service`

## Alternativas descartadas

**O consumidor arredondar o valor para duas casas.** Teria de imitar a regra de arredondamento do Postgres. Corrige o sintoma, não a origem, e a resposta da API continuaria errada.

**Recusar com 400 os valores com mais de duas casas.** Muda o contrato da API.

**Uma lista fixa de causas validada no `ngo-service`.** É o lugar certo para essa regra, mas é regra de produto, fora do foco do hackathon.

**Normalizar a causa no consumidor.** Cria uma versão da causa diferente da fonte e ainda deixa passar variações como "Educacional".

## Consequências

- A resposta do `POST /donations` passa a mostrar o valor gravado: quem envia `10.555` recebe `10.56`
- A lista de causas da métrica é uma configuração a manter. Uma causa nova legítima fica em `outras` até entrar na lista
- Nos totais, uma causa digitada de dois jeitos aparece como duas. É uma limitação conhecida; nos dados da demonstração, quem cadastra as ONGs é a equipe
- O custo de observabilidade fica protegido contra entrada não autenticada

## O que esta decisão não resolve

- Onde a lista de causas é configurada
- Se o `donation-service` passa a recusar valor menor ou igual a zero, que a 0010 apontou como erro de entrada

## Onde aprofundar

O [desafio 0004](../desafios/0004-erro-do-banco-some-do-log.md), sobre o comportamento atual do `donation-service`.
