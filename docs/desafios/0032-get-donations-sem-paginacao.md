# 0032 — O `GET /donations` devolve a tabela inteira, sem paginação

**Onde:** `solidarytech-microservices` (`donation-service`) · **Data:** 14/12/2026 · **Fase:** 5

## Sintoma

Ao planejar o tráfego sintético da frente de SRE, a leitura do código mostrou que a listagem de doações não tem limite:

```go
rows, err := a.DB.QueryContext(ctx, "SELECT id, ngo_id, amount, donor_name, status, created_at FROM donations ORDER BY id DESC")
```

Cada chamada lê e serializa todas as doações já gravadas.

## Investigação

- Com um gerador de carga criando doações de forma constante, a tabela cresce sem parar, e o custo de cada `GET /donations` cresce junto: mais linhas lidas no banco, mais memória no serviço, uma resposta maior na rede.
- A latência do `GET` vai piorar com o tempo sem nenhuma mudança de código, e o SLI de latência do `donation-service` vai registrar isso.
- O código veio assim do repositório oficial do hackathon.
- **24/12/2026 — a degradação apareceu nas métricas.** Num dia de tráfego sintético, com a tabela vazia às 8h26 e nenhuma mudança na rota:

  | Hora (Brasília) | Doações na tabela | p95 do `GET /donations` |
  |---|---|---|
  | 9h | 232 | 8 ms |
  | 11h | 1.295 | 19 ms |
  | 13h | 2.341 | 26 ms |
  | 15h | 3.434 | 49 ms |
  | 17h | 4.512 | 97 ms |
  | 19h | 5.596 | 172 ms |
  | 20h | 6.156 | 202 ms |

  O `POST` ficou entre 5 e 9 ms o dia inteiro. O `GET` consumiu o budget de latência do mês e disparou o aviso de 50% às 19h15 ([0062](../decisoes/0062-sete-alertas-do-slo-no-grafana.md)).
- **Só o aviso de budget disparou.** Às 21h, o burn rate estava em 4,5 na janela de 1 h e em 2,2 na de 6 h, abaixo dos limiares de 14,4 e 6. É o esperado num vazamento lento.
- **24/12/2026, 21h — onde o tempo é gasto.** Com 6.705 doações, cada `GET` devolve 946 KB. Da média de ~68 ms, ~22 ms são a consulta e a leitura das linhas (descontados 2,5 ms por `INSERT`, porque a métrica do banco junta os dois). O resto é montar o JSON e esperar CPU: cada `GET` gasta ~29 ms de CPU de uma vez, e o limite de `250m` libera 25 ms a cada janela de 100 ms. Quem passa disso fica parado até a janela seguinte.

  | Hora (Brasília) | Janelas estranguladas por `GET` | `GET` acima de 100 ms |
  |---|---|---|
  | 14h30 | 0 | 0% |
  | 16h | 0,1 | 0,6% |
  | 17h30 | 0,2 | 6,3% |
  | 19h | 0,3 | 9,7% |
  | 20h30 | 0,7 | 18,2% |

  Na última hora, 32% dos `GET` levaram até 50 ms, nenhum ficou entre 50 e 75 ms e 68% passaram de 75 ms: o buraco é a espera pela janela seguinte. O uso médio de CPU era de 3 milicores, e sozinho não mostraria nada.

## Causa

A rota não tem paginação nem limite de linhas. O limite de CPU não cria o problema, mas o amplifica: sem esperar CPU, o `GET` responde em até 50 ms; esperando, entre 75 e 250 ms.

## Solução

**De 14/12 a 24/12, em aberto por escolha do usuário:** o código ficou como estava, com o `GET /donations` dentro do SLI de latência, para a degradação aparecer nas métricas e a análise dela decidir a correção.

**25/12/2026 — a rota passou a devolver páginas de 50** ([ADR 0077](../decisoes/0077-get-donations-paginado-por-marcador.md), [PR #21](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/21)). `?before=<id>` traz as anteriores, e o cabeçalho `Link` aponta a próxima página.

No Docker, com PostgreSQL 17, o limite de `250m` do pod e 80 chamadas em 40 s:

| | Doações | p95 | Resposta |
|---|---|---|---|
| Antes | 6.156 | 75,9 ms | 849 KB |
| Depois | 6.156 | 4,1 ms | 7 KB |
| Depois | 1 milhão | 4,1 ms | 7 KB |

Os números do Docker valem para comparar as duas versões entre si. No cluster, o "antes" foi pior: 202 ms.

## Linha do tempo

Horários de Brasília.

| Quando | O que aconteceu | Etapa |
|---|---|---|
| 14/12 | A leitura do código mostra a rota sem limite. O risco é registrado e aceito | Risco conhecido |
| 17/12 | Primeira medição: o p95 do GET sobe de 22 para 48 ms em 5 h | Sinal |
| 18/12 | O SLO nasce com a rota dentro: 99% das requisições em até 100 ms | Preparação |
| 24/12, 8h26 | O ambiente sobe, com a tabela vazia | Início |
| 24/12, 17h30 | 6,3% dos GET passam de 100 ms | Degradação |
| 24/12, 19h15 | O aviso de budget dispara no Grafana, com 50,2% consumidos | **Detecção** |
| 24/12, 21h | A causa e o amplificador estão medidos. O budget chega a 80% | **Diagnóstico** |
| 24/12, 21h35 | O ambiente é destruído, como toda noite | — |
| 25/12, 2h04 | A correção está testada, no PR #21 | **Correção** |
| Pendente | Merge, deploy e p95 medido no cluster | **Recuperação** |

**Impacto:** só a listagem ficou lenta. O `POST`, que grava a doação, ficou entre 5 e 9 ms o dia inteiro. O budget de latência do mês chegou a 80% consumido.

## O que o caso mostra

- **A observabilidade não descobriu o defeito.** Ele era conhecido desde 14/12. Ela mostrou quando começou a doer, quanto custou e o que o código escondia: o limite de CPU, que levava uma resposta de até 50 ms para a faixa de 75 a 250 ms.
- **O SLO avisou antes de doar ficar mais lento.** O alerta veio do budget, e não de um erro ou de uma reclamação.
- **O uso médio de CPU enganaria.** Era de 3 milicores, enquanto 68% dos GET passavam de 75 ms por esperar CPU.
- **A revisão pegou o que os testes não pegavam.** A primeira versão cortava a lista sem avisar, e quem somasse as doações teria um total errado com HTTP 200. Daí o cabeçalho `Link`.
- **Ninguém foi avisado.** O alerta apareceu só na tela do Grafana: o destino das notificações é da frente de ITSM ([0060](../decisoes/0060-o-alerta-nasce-onde-o-dado-mora.md)).

## Como verificar

A latência do `GET /donations` no Prometheus (`http_server_request_duration_seconds`, rota `/donations`, método `GET`) comparada ao número de linhas da tabela `donations` ao longo dos dias.

Depois da correção, comparar com o mesmo número de doações: com 6.156, o p95 era de 202 ms.

O alerta de budget não serve de prova: ele soma 30 dias e deve continuar disparado, com as requisições lentas de 24/12 ainda na conta.
