# 0032 — O `GET /donations` devolve a tabela inteira, sem paginação

**Onde:** `solidarytech-microservices` (`donation-service`) · **Data:** 14/12/2026 · **Fase:** 5

> A primeira parte conta o caso. Para entender a fundo por que ficava lento e por que a correção resolve, vá para [Estudo a fundo](#estudo-a-fundo).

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
  | 19h | 5.596 | 106 ms |
  | 20h | 6.156 | 106 ms |

  > **Correção de 26/12:** a primeira versão trazia 172 ms às 19h e 202 ms às 20h, estimados pelo Thanos. O Datadog mediu 106 ms nas duas. Acima de 100 ms, a conta do Thanos sai alta, e o motivo está no [desafio 0048](0048-p95-estimado-por-faixas.md). O que piorou das 19h às 20h foi a parcela acima de 100 ms, de 9,7% para 15,5%, e a mediana, de 54 para 85 ms. O número certo também combina com o desenho da [parte 5 do estudo](#5-o-limite-de-cpu-25-ms-a-cada-100-ms), que dá ~104 ms.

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

**Em produção desde 25/12, 10h15.** Pela URL pública, antes e depois da troca:

| | Antes, às 10h09 | Depois, às 10h17 |
|---|---|---|
| Doações na tabela | 271 | 323 |
| Doações na resposta | 271 | 50 |
| Tamanho da resposta | 37.911 bytes | 7.017 bytes |
| Cabeçalho `Link` | não tem | `</donations?before=274>; rel="next"` |
| `?before=abc` | 200, com a lista inteira | 400 |

- **Nada se perde entre as páginas:** seguindo o `Link`, as 326 doações vieram em 7 páginas, sem repetir nem faltar nenhuma.
- **Os marcadores inválidos** (vazio, `abc`, `0`, `-5` e `99999999999`) responderam 400.
- **A troca não derrubou nenhuma requisição.** O ALB recebeu de 64 a 74 por minuto e não registrou nenhum 5xx nem erro de conexão, a sonda ficou em 1, e o k6 não anotou nenhuma falha. É a espera de 15 s do [desafio 0040](0040-deploy-derruba-requisicoes.md) funcionando.

**26/12/2026 — provado no cluster, com a tabela cheia.** Em 25/12, às 10h09, a rota antiga também estava rápida, porque a tabela renasce vazia a cada subida. A comparação justa pedia pelo menos as 6.156 doações de 24/12:

| | Antes: 24/12, 19h às 20h | Depois: 26/12, 12h às 13h | Depois: 26/12, 13h às 14h |
|---|---|---|---|
| Doações na tabela, no fim da hora | 6.156 | 6.319 | 8.893 |
| `GET` na hora | 178 | 2.520 | 2.449 |
| Mediana | 85 ms | 1,6 ms | 1,5 ms |
| p95 | 106 ms | 3,8 ms | 3,7 ms |
| `GET` acima de 100 ms | 15,5% | nenhum | nenhum |
| Janelas de CPU estranguladas por `GET` | 0,58 | 0 | 0 |

O p95 ficou 28 vezes menor. Isso com 14 vezes mais consultas por hora, já que naquele dia o k6 passou a 5 por segundo ([0088](../decisoes/0088-trafego-sintetico-sobe-para-5-por-segundo.md)). E o tempo parou de crescer com a tabela: das 13h às 14h ela ganhou 2.574 doações, e o p95 não subiu. Os tempos e a contagem de `GET` são do Datadog; o resto é do Prometheus.

No Docker, com PostgreSQL 17, o limite de `250m` do pod e 80 chamadas em 40 s por rodada:

| | Doações | Mediana | p95 | Resposta |
|---|---|---|---|---|
| Antes | 6.156 | 12,2 a 14,7 ms | 17,6 a 75,9 ms | 849 KB |
| Depois | 6.156 | 1,6 a 3,1 ms | 2,8 a 4,3 ms | 7 KB |
| Depois | 1 milhão | 1,7 a 1,8 ms | 3,5 a 4,1 ms | 7 KB |

> **Correção de 25/12:** a primeira versão desta tabela trazia só "75,9 ms" para o código antigo. Repetindo o teste, o p95 deu 73,7 e 75,9 ms em duas rodadas e de 17,6 a 19,4 ms em outras quatro. Os números são todos reais. O p95 salta quando mais de 5% das chamadas passam da cota de CPU, e no Docker o código antigo fica bem na beira desse degrau. A explicação está na [parte 5 do estudo](#5-o-limite-de-cpu-25-ms-a-cada-100-ms).

## Linha do tempo

Horários de Brasília.

| Quando | O que aconteceu | Etapa |
|---|---|---|
| 14/12 | A leitura do código mostra a rota sem limite. O risco é registrado e aceito | Risco conhecido |
| 17/12 | Primeira medição: o p95 do GET sobe de 22 para 48 ms em 5 h | Sinal |
| 18/12 | O SLO nasce com a rota dentro: 99% das requisições em até 100 ms | Preparação |
| 24/12, 8h26 | O ambiente sobe, com a tabela vazia e 21% do budget de latência já consumido | Início |
| 24/12, 17h30 | 6,3% dos GET passam de 100 ms | Degradação |
| 24/12, 19h15 | O aviso de budget dispara no Grafana, com 50,2% consumidos | **Detecção** |
| 24/12, 21h | A causa e o amplificador estão medidos. O budget chega a 80% | **Diagnóstico** |
| 24/12, 21h30 | Última medida do dia: 90,5% do budget consumido, 10 pontos a mais em meia hora | — |
| 24/12, 21h35 | O ambiente é destruído, como toda noite | — |
| 25/12, 2h04 | A correção está testada, no PR #21 | **Correção** |
| 25/12, 9h35 | O ambiente sobe de novo, ainda com o código antigo e a tabela vazia | — |
| 25/12, 10h07min22s | Merge do PR #21 | — |
| 25/12, 10h11min56s | Testes, varreduras e imagem prontos. A esteira grava a tag nova no gitops | — |
| 25/12, 10h14min16s | O Argo CD vê a tag e começa a trocar os pods, um de cada vez | — |
| 25/12, 10h15min05s | O último pod antigo sai, 7 min 43 s depois do merge | **Recuperação** |
| 26/12, 13h | Com 6.319 doações na tabela e a correção no ar, o p95 é de 3,8 ms. Em 24/12, com 6.156, era de 106 ms | **Prova final** |

**Os tempos do caso:** da detecção ao diagnóstico, 1 h 45 min. Do merge à produção, 7 min 43 s. Da detecção à recuperação, 15 h de relógio, com o ambiente desligado durante 12 delas.

**Impacto:** só a listagem ficou lenta. O `POST`, que grava a doação, ficou entre 5 e 9 ms o dia inteiro. O serviço não devolveu nenhum 5xx no dia. O budget de latência do mês foi de 21% para 90,5% consumido, com 132 requisições lentas em cerca de 9.250.

## O que o caso mostra

- **A observabilidade não descobriu o defeito.** Ele era conhecido desde 14/12. Ela mostrou quando começou a doer, quanto custou e o que o código escondia: o limite de CPU, que levava uma resposta de até 50 ms para a faixa de 75 a 250 ms.
- **O SLO avisou antes de doar ficar mais lento.** O alerta veio do budget, e não de um erro ou de uma reclamação.
- **O uso médio de CPU enganaria.** Era de 3 milicores, enquanto 68% dos GET passavam de 75 ms por esperar CPU.
- **A revisão pegou o que os testes não pegavam.** A primeira versão cortava a lista sem avisar, e quem somasse as doações teria um total errado com HTTP 200. Daí o cabeçalho `Link`.
- **Um teste rodado uma vez só engana.** O p95 de 75,9 ms parecia a medida do código antigo, e era um dos dois resultados possíveis. Repetir mostrou o degrau.
- **Ninguém foi avisado.** O alerta apareceu só na tela do Grafana: o destino das notificações é da frente de ITSM ([0060](../decisoes/0060-o-alerta-nasce-onde-o-dado-mora.md)).

## Como verificar

A latência do `GET /donations` no Prometheus (`http_server_request_duration_seconds`, rota `/donations`, método `GET`) comparada ao número de linhas da tabela `donations` ao longo dos dias. As consultas prontas estão na [parte 9 do estudo](#9-refaça-você-mesmo).

Depois da correção, comparar com o mesmo número de doações: com 6.156, o p95 era de 106 ms no Datadog; com 6.319, na rota corrigida, foi de 3,8 ms. As duas medidas precisam sair da mesma ferramenta e da mesma conta, que é o p95 da hora inteira:

```
p95:trace.http.server.request{service:donation-service,env:prod,resource_name:get_/donations}.rollup(3600)
```

A média dos p95 de cada intervalo engana: para a mesma hora de 24/12, ela dá 64 ms, e não 106.

O alerta de budget não serve de prova: ele soma 30 dias, com as requisições lentas de 24/12 ainda na conta, e pode apagar só porque o tráfego aumentou ([0088](../decisoes/0088-trafego-sintetico-sobe-para-5-por-segundo.md)).

---

## Estudo a fundo

O caso inteiro em uma frase: **cada chamada fazia um trabalho do tamanho da tabela, a tabela só crescia, e a partir de certo ponto o trabalho deixou de caber na cota de CPU do pod.**

### 1. O que uma chamada fazia

```
quem chama ──> ALB ──> pod do donation-service ──> PostgreSQL
                       │
                       ├─ 1. pede TODAS as doações ao banco
                       ├─ 2. recebe linha por linha e guarda na memória
                       ├─ 3. transforma a lista inteira em texto JSON
                       └─ 4. envia tudo pela rede
```

Os quatro passos crescem junto com a tabela. Em 24/12, às 21h, com 6.705 doações, uma única chamada lia 6.705 linhas e devolvia 946 KB, para alguém que talvez quisesse ver só as últimas.

### 2. Por que piorava sem ninguém mexer

Uma doação ocupa cerca de 140 bytes no JSON (37.911 bytes ÷ 271 doações). O k6 cria cerca de 540 doações por hora. Então, a cada hora, **toda** chamada seguinte ficava uns 75 KB maior.

O tráfego não aumentou e nenhum código mudou. O que mudou foi o tamanho dos dados. É um tipo de defeito que passa em qualquer teste com a tabela vazia, e por isso só aparece com o tempo.

### 3. No banco: a lentidão não era falta de índice

A primeira suspeita de quem vê uma consulta lenta costuma ser o índice. O `EXPLAIN` mostra o que o banco fez de verdade. "Blocos" são pedaços de 8 KB que ele precisou abrir:

| Consulta | Com 6.156 doações | Com 1 milhão |
|---|---|---|
| **Antiga:** tudo | 6.156 linhas · 105 blocos · 0,67 ms | 1.000.000 linhas · 16.824 blocos · 84 ms |
| **Nova:** 51 a partir do marcador | 51 linhas · 3 blocos · 0,08 ms | 51 linhas · 4 blocos · 0,08 ms |
| **Por número de página** (`OFFSET`) | 3.151 linhas · 54 blocos · 0,34 ms | 900.051 linhas · 15.142 blocos · 74 ms |

Três coisas para notar:

- **A consulta antiga já usava o índice** (`Index Scan Backward using donations_pkey`). Criar outro não ajudaria: ela pedia tudo, e o banco entregava tudo.
- **Com 6.156 doações, o banco gastava menos de 1 ms** para achar as linhas. O custo estava depois: mandar pela rede, ler no Go e montar o JSON.
- **A consulta nova custa o mesmo com 6 mil ou com 1 milhão.** O índice é como o de um livro: vai direto ao ponto e lê as próximas 51.

### 4. No serviço: para onde ia a CPU

O mesmo código antigo, com a tabela nos volumes de 24/12, no Docker com `250m`:

| Doações | Resposta | CPU por chamada | Mediana |
|---|---|---|---|
| 232 | 32 KB | 3,3 ms | 2,7 ms |
| 1.295 | 178 KB | 5,4 ms | 4,3 ms |
| 2.341 | 322 KB | 7,5 ms | 6,0 ms |
| 3.434 | 473 KB | 12,8 ms | 8,8 ms |
| 4.512 | 622 KB | 14,1 ms | 9,5 ms |
| 5.596 | 772 KB | 15,6 ms | 13,3 ms |
| 6.156 | 849 KB | 16,9 ms | 14,7 ms |
| **6.156, código novo** | **7 KB** | **2,5 ms** | **2,8 ms** |

A CPU por chamada inclui o gasto de fundo do serviço. Ela sobe junto com o tamanho da resposta, porque converter cada linha em texto custa CPU.

No cluster era pior: ~29 ms de CPU por chamada, com 6.705 doações. Lá o processador é outro e a telemetria fica ligada, o que não acontece no teste. Quanto cada um pesa não foi medido, mas o total decide a próxima parte.

### 5. O limite de CPU: 25 ms a cada 100 ms

O pod tem `limits.cpu: 250m`. Isso **não** quer dizer "roda a 25% da velocidade". O Linux divide o tempo em janelas de 100 ms e dá ao pod 25 ms de CPU em cada uma. Gastou os 25 ms, o pod **para** até a janela seguinte, mesmo com o nó ocioso.

```
                    janela 1 (100 ms)              janela 2 (100 ms)
gasta 16 ms   |████················|                                responde em ~16 ms
gasta 29 ms   |███████ parado 75 ms ·············|█                 responde em ~104 ms
               25 ms                              4 ms
```

É um desenho simplificado, com a chamada começando junto com a janela. Ele mostra a ideia central: **4 ms a mais de trabalho viram 75 ms a mais de espera.** A lentidão não cresce em rampa, ela cresce em degrau. Por isso, em 24/12 às 21h, nenhum `GET` ficou entre 50 e 75 ms: ou cabia na cota, ou esperava.

A prova, com o mesmo código antigo e as mesmas 6.156 doações, mudando só a cota:

| Cota de CPU | CPU por chamada | Janelas estranguladas, em 80 chamadas | Mediana | p95 |
|---|---|---|---|---|
| Sem limite | 17,6 ms | 0 | 12,8 ms | 16,7 ms |
| `0.25` (25 ms por janela), 3 rodadas | 15,9 a 18,4 ms | 0 a 5 | 12,2 a 14,2 ms | 17,6 a 19,4 ms |
| `0.15` (15 ms por janela) | 15,7 ms | 25 | 11,9 ms | **106,4 ms** |
| `0.10` (10 ms por janela), 2 rodadas | 17,5 a 18,7 ms | 93 a 101 | 28,1 a 46,7 ms | **131 a 152 ms** |
| **`0.10`, código novo** | **2,4 ms** | **0** | **2,3 ms** | **3,4 ms** |

O que ler nessa tabela:

- **O trabalho é o mesmo em todas as linhas do código antigo,** de 16 a 19 ms de CPU. O que muda é quanto tempo ele fica esperando.
- **De `0.25` para `0.15`, a mediana não mexeu, e o p95 foi de no máximo 19,4 para 106,4 ms.** Quem olha só a média ou a mediana não vê o problema. É por isso que o SLO conta as requisições lentas, uma a uma.
- **O código novo nem encosta na cota,** mesmo na menor delas.
- **No cluster, cada chamada gastava mais CPU** (~29 ms contra ~17 ms), então lá o código antigo já passava da cota de `250m`. No Docker, foi preciso apertar a cota para ver o mesmo efeito.

### 6. Do GET lento até o alerta

Às 21h de 24/12, na janela de 1 hora:

```
18,07% dos GET passaram de 100 ms
× 25,3% das requisições eram GET
= 4,57% de todas as requisições lentas
÷ 1% que o SLO permite
= burn rate de 4,57
```

Burn rate é a velocidade do gasto: 1 quer dizer que o budget dura exatamente os 30 dias. Com 4,57, ele acaba 4,57 vezes mais rápido.

- **Os alertas de burn rate não dispararam,** e é o esperado: eles pedem 14,4 em 1 h ou 6 em 6 h, que são os sinais de uma quebra brusca. Aqui era um vazamento lento.
- **Quem pegou foi o aviso de 50% do budget,** que soma o mês inteiro. Ele existe justamente para o vazamento que nunca chega a ser rápido ([0062](../decisoes/0062-sete-alertas-do-slo-no-grafana.md)).

### 7. A correção, linha por linha

**Antes:**

```go
rows, err := a.DB.QueryContext(ctx, "SELECT id, ngo_id, amount, donor_name, status, created_at FROM donations ORDER BY id DESC")
```

**Depois:**

```go
rows, err := a.DB.QueryContext(ctx,
    "SELECT id, ngo_id, amount, donor_name, status, created_at FROM donations WHERE id < $1 ORDER BY id DESC LIMIT $2",
    before, pageSize+1,
)
```

| Trecho | O que faz | Sem ele |
|---|---|---|
| `LIMIT $2` | Para a leitura na 51ª linha | A chamada volta a ter o tamanho da tabela |
| `WHERE id < $1` | Começa logo depois do marcador, direto pelo índice | Só daria para ver a primeira página |
| `ORDER BY id DESC` | Da mais nova para a mais antiga, sempre na mesma ordem | As páginas poderiam repetir ou pular doações |
| `pageSize+1` | Pede 51 para devolver 50. Se a 51ª vier, existe próxima página | Seria preciso contar a tabela toda para saber se acabou |

**O marcador, com o caso real de hoje.** Havia 323 doações. A primeira página trouxe da 323 à 274 e avisou:

```
Link: </donations?before=274>; rel="next"
```

A chamada seguinte, com `before=274`, começa na 273. Na última página não vem o `Link`, e quem percorre sabe que acabou.

**Por que o marcador, e não `?page=3`:** a página numerada (`OFFSET`) manda o banco ler e jogar fora tudo o que vem antes. Na tabela da parte 3, com 1 milhão de doações, ela leu 900.051 linhas para entregar 51. O defeito voltaria no fim da lista. E, se uma doação nova entra enquanto alguém navega, tudo anda uma posição e um item se repete. O marcador aponta para uma doação, e ela não muda de lugar.

**Por que o marcador inválido dá 400:** a coluna `id` tem 32 bits. Sem a conferência, `before=99999999999` chegaria ao banco e voltaria como erro 500. Um 500 conta contra o SLO de disponibilidade, então quem digitasse um número errado gastaria o nosso budget. Com 400, o erro é de quem chamou.

### 8. Por que não as outras saídas

| Ideia | Por que não resolve |
|---|---|
| Criar um índice | A consulta antiga já usava o da chave primária (parte 3) |
| Aumentar o limite de CPU | Tira a espera, mas não o trabalho: a CPU por chamada continua subindo com a tabela (parte 4). Com 1 milhão de doações, cada resposta teria ~140 MB |
| Aumentar o número de pods | Cada chamada continua lendo a tabela inteira, só que em outro pod |
| Guardar a resposta em cache | A lista muda a cada doação, e a resposta continuaria enorme |

As alternativas que chegaram a ser avaliadas para a decisão estão na [ADR 0077](../decisoes/0077-get-donations-paginado-por-marcador.md).

### 9. Refaça você mesmo

**No Grafana.** Em *Explore*, fonte `Prometheus`, que responde pelo Thanos. Com o horário em 24/12/2026, 20h, as três dão 6.148, 202 ms e 0,58. O 202 é uma estimativa que sai alta: o medido foi 106 ms, e o [desafio 0048](0048-p95-estimado-por-faixas.md) explica por quê. A diferença para as 6.156 da tabela do começo é de menos de um minuto de doações:

```promql
# Doações criadas no dia
sum(http_server_request_duration_seconds_count{exported_job="solidarytech/donation-service", http_route="/donations", http_request_method="POST"})
```

```promql
# p95 do GET, em ms
1000 * histogram_quantile(0.95, sum by (le) (rate(http_server_request_duration_seconds_bucket{exported_job="solidarytech/donation-service", http_route="/donations", http_request_method="GET"}[1h])))
```

```promql
# Janelas de CPU estranguladas por GET
sum(increase(container_cpu_cfs_throttled_periods_total{namespace="solidarytech", container="donation-service"}[1h]))
/ sum(increase(http_server_request_duration_seconds_count{exported_job="solidarytech/donation-service", http_route="/donations", http_request_method="GET"}[1h]))
```

Vale pôr as três num gráfico do dia 24 inteiro: a primeira sobe em linha reta, e as outras duas ficam baixas e disparam no fim da tarde.

**Na sua máquina.** Com Docker e Git Bash, as duas versões lado a lado, com a cota em `0.10` para o efeito aparecer:

```bash
git clone https://github.com/fiap-hackathon-dclt/solidarytech-microservices && cd solidarytech-microservices
docker build -t don-depois donation-service
git checkout 5fdf6c3 && docker build -t don-antes donation-service

docker network create estudo
docker run -d --name pg --network estudo -e POSTGRES_PASSWORD=local -e POSTGRES_DB=donation_db postgres:17-alpine
sleep 8
docker exec -i pg psql -U postgres -d donation_db < donation-service/db/init.sql
docker exec pg psql -U postgres -d donation_db -c "INSERT INTO donations (ngo_id, amount, donor_name, status) SELECT 1+i%5, 50, 'Teste', 'APPROVED' FROM generate_series(1,6156) i"

BANCO='postgres://postgres:local@pg:5432/donation_db?sslmode=disable'
docker run -d --name antes  --network estudo -p 8091:8082 --cpus 0.10 -e OTEL_SDK_DISABLED=true -e DATABASE_URL="$BANCO" don-antes
docker run -d --name depois --network estudo -p 8092:8082 --cpus 0.10 -e OTEL_SDK_DISABLED=true -e DATABASE_URL="$BANCO" don-depois
sleep 5

# 8091 é o código antigo, 8092 é o novo
for i in $(seq 20); do curl -s -o /dev/null -w '%{time_total} s  %{size_download} bytes\n' localhost:8091/donations; sleep 0.5; done
```

Experimentos que valem a pena, com o que saiu aqui em 25/12:

1. **Rode o laço nas duas portas.** No 8091, a maioria ficou entre 12 e 52 ms, e três das 20 saltaram para 119 a 134 ms. No 8092, quase todas ficaram perto de 5 ms.
2. **Solte a CPU do antigo,** com `docker update --cpus 1 antes`, e repita. Os saltos somem, e a mais lenta das 20 leva 32 ms. A lista continua inteira: a espera sumiu, o defeito não.
3. **Siga as páginas** com `curl -i localhost:8092/donations` e chame o endereço que vier no `Link`.
4. **Veja o plano do banco,** pondo `EXPLAIN (ANALYZE, BUFFERS)` na frente de cada consulta no `psql`.

Para limpar: `docker rm -f pg antes depois && docker network rm estudo && docker rmi don-antes don-depois`.

### 10. Perguntas para se testar

<details><summary>Se o tráfego não aumentou, por que o serviço ficou mais lento?</summary>

Porque o trabalho de cada chamada depende do tamanho da tabela, e não do número de chamadas. A tabela cresceu ~540 doações por hora.
</details>

<details><summary>O uso médio de CPU era de 3 milicores, com limite de 250. Como faltava CPU?</summary>

A média espalha o gasto por todo o tempo, e a cota vale a cada 100 ms. O `GET` gasta 29 ms de uma vez e passa dos 25 daquela janela. No resto do tempo o pod fica parado, e a média desaba.
</details>

<details><summary>Qual métrica mostra isso, então?</summary>

`container_cpu_cfs_throttled_periods_total`: quantas janelas o pod terminou bloqueado.
</details>

<details><summary>Por que aumentar o limite de CPU não é a correção?</summary>

Ela empurra o degrau para mais longe, e a tabela chega lá do mesmo jeito. O trabalho por chamada continua crescendo.
</details>

<details><summary>Por que nenhum alerta de burn rate disparou?</summary>

O gasto estava em 4,57 na janela de 1 h, abaixo de 14,4, e em 2,2 na de 6 h, abaixo de 6. Era um vazamento lento, e quem cobre esse caso é o aviso de 50% do budget.
</details>

<details><summary>O alerta de budget continua disparado depois da correção. Ela falhou?</summary>

Não. Ele soma 30 dias, e as lentas de 24/12 ainda estão na conta. Elas saem aos poucos, conforme entram requisições rápidas e a janela anda. A melhora se prova pelo p95 da rota.
</details>

<details><summary>Por que pedir 51 linhas para devolver 50?</summary>

A 51ª responde "tem mais?" sem contar a tabela. Ela não vai na resposta, só decide se o `Link` aparece.
</details>

### 11. Para ler depois

- [*Resource Management for Pods and Containers*](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/), do Kubernetes: a diferença entre `requests` e `limits` de CPU.
- [*CFS Bandwidth Control*](https://docs.kernel.org/scheduler/sched-bwc.html), do kernel do Linux: a cota e a janela de 100 ms, na fonte.
- [*Using EXPLAIN*](https://www.postgresql.org/docs/current/using-explain.html), do PostgreSQL: como ler os planos da parte 3.
- [*We need tool support for keyset pagination*](https://use-the-index-luke.com/no-offset), do *Use The Index, Luke*: por que o marcador ganha do número de página.
- [*Alerting on SLOs*](https://sre.google/workbook/alerting-on-slos/), do SRE Workbook: burn rate e janelas, a base da parte 6.
