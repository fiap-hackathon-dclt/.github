# 0075 — A lista de voluntários usa um índice por ONG e lê todas as páginas

**Status:** aceita · **Domínio:** Serviços · IaC · **Data:** 24/12/2026 · **Fase:** 5 · **Validação:** validada em 24/12. No cluster, três cadastros em duas ONGs, e cada lista trouxe só os inscritos dela. O índice levou 8 min 37 s para ficar pronto, com a tabela vazia. A lista de mais de uma página foi validada só no Docker

## Contexto

O `GET /volunteers/<ngo_id>` lia a tabela inteira com `Scan` e filtrava pela ONG. O DynamoDB entrega no máximo 1 MB por chamada, e o código não pedia o resto. Com mais de uns 8 mil cadastros na tabela, faltavam pessoas na lista, com HTTP 200 ([desafio 0043](../desafios/0043-lista-de-voluntarios-incompleta-sem-erro.md)).

O próprio código do enunciado avisa, num comentário para os alunos, que a produção exigiria um índice secundário global (GSI).

## Decisão

| # | Decisão | Por quê |
|---|---|---|
| **V1** | A `SolidaryTechVolunteers` ganha o índice `ngo_id-index`, com todos os atributos | A consulta lê só os inscritos da ONG |
| **V2** | O serviço usa `Query` no índice e só responde depois da última página | Uma ONG com mais de 1 MB de inscritos também recebe a lista completa |
| **V3** | A role troca o `Scan` na tabela por `Query`, só no índice | Listar uma ONG não exige poder ler a tabela inteira |

## Alternativas descartadas

**Deixar como está.** O defeito só aparece com volume, e nenhum dos monitores da [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md) o pegaria: a resposta é 200.

**Completar o serviço, com login, aviso à ONG, cancelamento e campanhas.** O enunciado entrega o código pronto e avalia a operação, não funcionalidade nova.

**Manter o `Scan` e só ler as outras páginas.** Corrige a lista sem mexer na infra, mas cada consulta continua lendo a tabela inteira. O custo e o tempo cresceriam com o total de cadastros, e não com os da ONG.

**Trocar a chave da tabela para ONG + pessoa.** Dispensaria o índice e a segunda gravação. Em troca, recria a tabela, e achar uma pessoa pelo id passaria a exigir também a ONG.

## Consequências

- **Medido no Docker, com 20 mil cadastros:** a ONG com 10 inscritos recebe os 10, em 9 ms; a ONG com 9.995 recebe todos, em 283 ms
- **Cada cadastro grava duas vezes:** na tabela e no índice
- **Quem acabou de se inscrever pode demorar um instante a aparecer na lista,** porque a leitura de um GSI é eventualmente consistente
- **O índice e a permissão vêm antes do código,** com folga: a permissão nova levou 4 min 33 s para valer, e nesse tempo a lista respondeu 500 ([desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md))

## O que esta decisão não resolve

- A resposta traz a lista inteira de uma vez, sem paginação para quem chama, como no `GET /donations` ([desafio 0032](../desafios/0032-get-donations-sem-paginacao.md))

  > 25/12/2026 — o `GET /donations` ganhou páginas na [0077](0077-get-donations-paginado-por-marcador.md). A lista de voluntários continua inteira
- O serviço continua aceitando cadastro repetido, ONG inexistente e e-mail inválido, e não tem rota para sair da lista
- O módulo `dynamodb` na `v1.3.0` declara o índice com `hash_key`, que o provider AWS 6.74 marca como obsoleto em favor do `key_schema`. O plan mostra o aviso, e a troca depende de uma versão nova do módulo

## Onde aprofundar

- Os [índices secundários globais](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) e a [paginação da `Query`](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html), na documentação do DynamoDB.
