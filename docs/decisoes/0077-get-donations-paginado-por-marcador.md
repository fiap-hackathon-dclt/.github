# 0077 — O `GET /donations` devolve páginas de 50, por marcador

**Status:** aceita · **Domínio:** Serviços · SRE · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** validada em 26/12. No cluster, com 6.319 doações na tabela, o p95 foi de 3,8 ms; em 24/12, com 6.156 e o código antigo, era de 106 ms. Em produção desde 25/12, 10h15: a página, o `Link` e o 400 conferidos pela URL pública, e nenhuma requisição perdida na troca

## Contexto

O `GET /donations` lia a tabela inteira a cada chamada. O defeito era conhecido desde 14/12, pela leitura do código, e ficou no ar de propósito: o SLI de latência inclui a rota para mostrar a degradação ([0059](0059-slis-e-slos-do-donation-service.md), L1).

Em 24/12, ela apareceu. Com 6.156 doações, o p95 da rota chegou a 106 ms, e o aviso de budget disparou às 19h15 ([desafio 0032](../desafios/0032-get-donations-sem-paginacao.md)). O `POST` ficou entre 5 e 9 ms o dia inteiro: doar não ficou mais lento.

## Decisão

| # | Decisão | Por quê |
|---|---|---|
| **P1** | **A rota devolve as 50 doações mais recentes, e `?before=<id>` traz as 50 anteriores àquele id** | O banco vai direto ao ponto, pelo índice da chave primária. O tempo não depende do tamanho da tabela |
| **P2** | **Se houver mais, o cabeçalho `Link` traz o endereço da próxima página** | Sem ele, a lista viria cortada em silêncio, com HTTP 200, o mesmo defeito do [desafio 0043](../desafios/0043-lista-de-voluntarios-incompleta-sem-erro.md). O corpo continua sendo uma lista |
| **P3** | **Marcador inválido responde 400,** inclusive vazio, malformado ou acima de 32 bits | A coluna `id` tem 32 bits. Sem o limite, um número grande viraria 500 no banco e gastaria o error budget por erro de quem chama |

## Alternativas descartadas

**Página numerada (`?page=3`).** É mais familiar, mas o banco lê e descarta tudo o que vem antes da página pedida: a lentidão volta no fim da lista. E uma doação nova, no meio da navegação, faz itens se repetirem.

**Só um teto de 50.** É a menor mudança, mas as doações antigas deixariam de aparecer na API.

**Aumentar o limite de CPU do pod.** O limite de `250m` amplifica o problema, mas não é a causa. Com mais CPU, a rota continuaria piorando a cada doação.

**Só documentar a próxima página no README.** Dispensa o `Link`, mas quem não lê soma 50 doações achando que são todas.

## Consequências

- **Medido no Docker,** com o limite de `250m` e 80 chamadas em 40 s por rodada:

  | | Doações | Mediana | p95 | Resposta |
  |---|---|---|---|---|
  | Antes | 6.156 | 12,2 a 14,7 ms | 17,6 a 75,9 ms | 849 KB |
  | Depois | 6.156 | 1,6 a 3,1 ms | 2,8 a 4,3 ms | 7 KB |
  | Depois | 1 milhão | 1,7 a 1,8 ms | 3,5 a 4,1 ms | 7 KB |

  O p95 do código antigo varia tanto porque salta quando mais de 5% das chamadas passam da cota de CPU. A explicação está no [desafio 0032](../desafios/0032-get-donations-sem-paginacao.md#5-o-limite-de-cpu-25-ms-a-cada-100-ms)

- **Nada se perde entre as páginas:** no Docker, seguindo o `Link`, as 6.156 doações vieram em 124 páginas, sem repetir nem faltar nenhuma, com uma doação nova entrando no meio. Em produção, 326 em 7 páginas
- **Nenhuma mudança no banco:** a chave primária já atende o filtro e a ordem
- **Quem consumia a lista inteira precisa seguir o `Link`.** Nos nossos repositórios, só o k6 chama a rota, e ele confere apenas o status
- **O aviso de budget deve continuar disparado depois do deploy.** Ele soma 30 dias, e as requisições lentas de 24/12 seguem na conta. A melhora se prova pelo p95 da rota
- **O GET continua no SLI.** O motivo da 0059 para incluí-lo se cumpriu, e agora ele conta como qualquer outra requisição

## O que esta decisão não resolve

- **A medida no cluster com o mesmo volume.** A tabela nasce vazia a cada subida, e o k6 levou o dia todo para chegar a 6.156 doações

  > 26/12/2026 — medida: 3,8 ms com 6.319 doações e 3,7 ms com 8.893, sem nenhuma consulta acima de 100 ms. A tabela completa está no [desafio 0032](../desafios/0032-get-donations-sem-paginacao.md).

- **O `GET /ngos` e a lista de voluntários,** que também devolvem tudo de uma vez
- **O k6 nunca pede a segunda página:** uma falha nela não apareceria no tráfego sintético
- **Uma doação em gravação pode ficar fora de um percurso.** Com duas réplicas, a de id 101 pode aparecer antes da 100. São milissegundos, no topo da lista, e recarregar resolve. A rota não serve para sincronizar outro sistema

## Onde aprofundar

- [*Pagination*](https://use-the-index-luke.com/no-offset), do *Use The Index, Luke*: por que o marcador ganha do número de página.
- A [paginação da API do GitHub](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api), com o mesmo cabeçalho `Link`, definido na [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288).
