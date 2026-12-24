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

  O `POST` ficou entre 5 e 9 ms o dia inteiro. O `GET` gastou o budget de latência do mês e disparou o aviso de 50% às 19h15 ([0062](../decisoes/0062-sete-alertas-do-slo-no-grafana.md)).

## Causa

A rota não tem paginação nem limite de linhas.

## Solução

Em aberto, por escolha do usuário: o código fica como está, e o SLI de latência inclui o `GET /donations`. A degradação deve aparecer nas métricas ao longo do tempo; a análise dela decide a correção (paginação, limite ou índice), e a melhoria medida mostra a observabilidade trazendo ganho real, como em produção.

## Como verificar

A latência do `GET /donations` no Prometheus (`http_server_request_duration_seconds`, rota `/donations`, método `GET`) comparada ao número de linhas da tabela `donations` ao longo dos dias.
