# 0016 — O ranking lê só o dia: chave da causa invertida e marcador com expiração de 15 dias

**Status:** aceita · **Domínio:** Serviços · FinOps · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

## Contexto

A [0012](0012-totais-do-consumidor-no-dynamodb.md) definiu a chave do total da causa como `CAUSA#<causa>` · `DIA#<data>` e o marcador da doação como `DOACAO#<id>`, sem expiração. Ela admitia que o ranking das causas leria a tabela inteira, "aceitável enquanto ela for pequena".

Ao desenhar a rota de leitura, ficou claro que a tabela não fica pequena. Ela ganha um marcador a cada doação, e o ranking do dia teria de ler todos eles. No modo sob demanda, a leitura é cobrada pelo volume lido.

O marcador só serve enquanto uma entrega duplicada ainda pode chegar, e o SQS guarda uma mensagem por no máximo 14 dias.

## Decisão

Na tabela `SolidaryTechAnalytics`:

| Item | Chave (`PK` · `SK`) | Mudança |
|---|---|---|
| Total da ONG no dia | `ONG#<id>` · `DIA#<data>` | nenhuma |
| Total da causa no dia | `DIA#<data>` · `CAUSA#<causa>` | chave invertida |
| Marcador da doação | `DOACAO#<id>` · `MARCADOR` | atributo `expira_em`, 15 dias após a soma |

O ranking do dia é uma consulta à partição `DIA#<data>`, que lê só as causas daquele dia. A tabela tem a expiração (TTL) ligada no atributo `expira_em`, e o DynamoDB apaga os marcadores vencidos sozinho.

## Alternativas descartadas

**Manter a chave da 0012 e ler a tabela inteira.** O custo e a latência do ranking cresceriam com o número de doações, não com o de causas.

**Um índice secundário por dia.** Resolve a leitura, mas cada escrita passa a gravar também no índice, e são três escritas por doação.

**Marcador sem expiração.** A tabela cresceria para sempre, com armazenamento cobrado por algo que deixa de ter uso em 14 dias.

**Expiração menor que a retenção do SQS.** Uma duplicata entregue depois da expiração seria somada de novo.

## Consequências

- O ranking lê só as causas do dia, e o custo da leitura não cresce com o volume de doações
- A exclusão por TTL não é cobrada. O armazenamento fica limitado aos totais mais os marcadores de 15 dias
- Todas as somas de causa de um dia caem na mesma partição, que aguenta na casa de mil escritas por segundo, muito acima do volume da SolidaryTech
- A expiração precisa continuar maior que a retenção da fila. Se a retenção mudar, esta decisão é revista

## O que esta decisão não resolve

- O ranking de uma semana ou de um mês, que exige uma consulta por dia
- O DR da tabela, que continua em aberto desde a 0012

## Onde aprofundar

A [0017](0017-analytics-se-declara-doente-quando-o-laco-para.md), sobre como o consumidor opera.
