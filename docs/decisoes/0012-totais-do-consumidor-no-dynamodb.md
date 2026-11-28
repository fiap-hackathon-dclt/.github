# 0012 — Totais e marcadores do consumidor no DynamoDB, sob demanda

**Status:** aceita, exceto no modelo da causa e do marcador, superado pela 0016 · **Domínio:** Serviços · IaC · FinOps · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

> **28/11/2026 — superada em parte pela [0016](0016-ranking-le-so-o-dia-e-marcador-expira.md).** Caiu: a chave do total da causa (`CAUSA#<causa>` · `DIA#<data>`) e o marcador sem expiração. Continua valendo: o DynamoDB sob demanda, a transação que soma cada doação uma vez só, o total da ONG e o acesso pelo papel IAM do pod.

## Contexto

Pela [0010](0010-consumidor-soma-arrecadacao-por-causa.md), o consumidor grava um marcador por doação e soma o valor nos totais por ONG e por causa, a cada dia, numa operação atômica. As leituras são os totais por ONG, os totais por causa e o ranking das causas.

O consumidor escala com a fila, e a fila enche nos picos de doação. É o mesmo momento em que o `donation-service` mais precisa do próprio banco, e o SLO de latência das doações é exigência do enunciado.

As doações e as ONGs estão no Postgres. Um banco novo na mesma instância não custaria outra instância, mas dividiria a carga com o caminho crítico.

No ToggleMaster, o `analytics-service` gravava no DynamoDB, e aqui o `volunteer-service` também o usa. O módulo `dynamodb` da organização cria tabelas sob demanda e com PITR por padrão.

## Decisão

Uma tabela DynamoDB em modo sob demanda (`PAY_PER_REQUEST`), criada pelo módulo `dynamodb`, com chave composta e três tipos de item:

| Item | Chave | Conteúdo |
|---|---|---|
| Total da ONG no dia | `ONG#<id>` · `DIA#<data>` | valor e contagem |
| Total da causa no dia | `CAUSA#<causa>` · `DIA#<data>` | valor e contagem |
| Marcador da doação | `DOACAO#<id>` | apenas a existência |

Cada doação é uma transação (`TransactWriteItems`). Ela grava o marcador com a condição de ele ainda não existir e soma o valor nos dois totais. Uma entrega duplicada cancela a transação inteira, e nada é somado.

O consumidor acessa a tabela pelo papel IAM do pod, sem senha.

## Alternativas descartadas

**Postgres, num banco novo na mesma instância das doações.** Custo marginal perto de zero, SQL familiar e consultas livres. Mas as escritas do consumidor competiriam com as doações justamente nos picos.

**Postgres numa instância própria.** Isola o caminho crítico, mas é mais uma instância paga 24 horas por dia, com ou sem doação.

**Redis/ElastiCache.** O contador atômico é natural nele, mas é cache: pode perder dados, e o nó é pago 24 horas por dia.

## Consequências

- O custo acompanha o uso: é quase zero com a tabela parada e cresce com as doações. Cada item escrito numa transação custa o dobro de uma escrita comum, e são três itens por doação
- O caminho crítico não divide banco com o consumidor
- Sem senha para guardar: a permissão é uma política IAM no papel do pod, pelo módulo `iam-irsa`
- As leituras se limitam ao que foi modelado. O ranking de todas as causas lê a tabela inteira, o que é aceitável enquanto ela for pequena
- O DynamoDB Local do docker-compose atende o ambiente local
- Os totais são dado derivado. Podem ser recalculados a partir do `donation_db` e do `ngo-service`, mas não há rotina para isso

## O que esta decisão não resolve

- O nome da tabela

  > 28/11/2026 — respondido pela [0016](0016-ranking-le-so-o-dia-e-marcador-expira.md): `SolidaryTechAnalytics`.

- Em que fuso o "dia" começa, que vem da 0010

  > 28/11/2026 — respondido na 0010: horário de Brasília.

- O ranking quando a tabela crescer: índice secundário ou leitura completa

  > 28/11/2026 — respondido pela [0016](0016-ranking-le-so-o-dia-e-marcador-expira.md): nenhum dos dois. A chave da causa foi invertida, e o ranking do dia é uma consulta a uma partição.

- O DR da tabela, conforme a [0003](0003-dr-em-warm-standby-em-outra-regiao.md): replicar para a região secundária ou reconstruir
- A proteção contra exclusão, que no módulo vem desligada por padrão

## Onde aprofundar

O módulo `dynamodb` no `terraform-aws-modules` e a [0013](0013-valor-gravado-no-evento-e-causas-conhecidas-na-metrica.md), para o tratamento do valor e da causa.
