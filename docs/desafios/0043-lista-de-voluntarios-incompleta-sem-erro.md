# 0043 — A lista de voluntários vem incompleta, sem nenhum erro

**Onde:** `solidarytech-microservices` (`volunteer-service`) · **Data:** 24/12/2026 · **Fase:** 5

## Sintoma

Com o serviço da `main` rodando no Docker, com o DynamoDB Local, uma ONG com 10 inscritos recebeu **2** no `GET /volunteers/<ngo_id>`. A resposta foi HTTP 200. A tabela tinha 20 mil cadastros, somando todas as ONGs.

## Investigação

A mesma chamada, com a tabela crescendo:

| Cadastros na tabela | Inscritos na ONG 1 | A API devolve | Tempo (p50) |
|---|---|---|---|
| 1.000 | 501 | 501 | 42 ms |
| 5.000 | 2.501 | 2.501 | 102 ms |
| 7.000 | 3.501 | 3.501 | 115 ms |
| 10.000 | 5.001 | **4.014** | 160 ms |
| 20.000 | 10.001 | **3.925** | 164 ms |

Até uns 8 mil cadastros na tabela inteira, a lista vem completa. Daí em diante faltam pessoas.

## Causa

A rota faz um `Scan`, que lê a tabela inteira, e filtra pela ONG. Uma chamada de `Scan` lê no máximo 1 MB, e o filtro só é aplicado depois dessa leitura ([documentação da AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html)). Quando há mais dados, a resposta traz a `LastEvaluatedKey`, e o cliente precisa pedir a página seguinte. O código não pede.

O comentário do código oficial avisa que o `Scan` é uma simplificação e que a produção exigiria um índice secundário global (GSI). Ele não diz que a lista fica errada.

## Solução

**Decidida na [ADR 0075](../decisoes/0075-lista-de-voluntarios-por-indice-e-com-todas-as-paginas.md), ainda não aplicada.** Um protótipo local usou um índice por `ngo_id`, com `Query` no lugar do `Scan` e a leitura de todas as páginas. Comparação da chamada ao banco, com 20 mil cadastros:

| ONG | Hoje | Com o índice |
|---|---|---|
| Com 10 inscritos | 2 pessoas, 128,5 unidades de leitura, 80 ms | 10 pessoas, 0,5 unidade, 3 ms |
| Com 10.001 inscritos | 3.923 pessoas, 128,5 unidades, 156 ms | 10.001 pessoas, 163 unidades, 273 ms |

**Armadilha:** o índice precisa existir antes do código novo. Sem ele, a `Query` falha com `The table does not have the specified index`.

**Lição:** um 200 com a lista errada não dispara monitor de erro nem de latência. Só um teste com volume mostra.

## Como verificar

Com mais de 1 MB na tabela, comparar o tamanho da lista da API com a contagem do AWS CLI, que lê todas as páginas: `aws dynamodb scan --table-name SolidaryTechVolunteers --select COUNT --filter-expression "ngo_id = :o" --expression-attribute-values '{":o":{"N":"1"}}'`.
