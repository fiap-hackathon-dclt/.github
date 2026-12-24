# 0042 — O histograma do banco no `ngo-service` diz que toda consulta leva segundos

**Onde:** `solidarytech-microservices` (`ngo-service`) · **Data:** 24/12/2026 · **Fase:** 5

## Sintoma

Ao medir os tempos reais para escolher os limiares dos monitores, o p95 das consultas do `ngo-service` ao PostgreSQL deu **4.750 ms**. A rota inteira, que inclui a consulta, tem p95 de **10 ms**.

## Investigação

A métrica é a `db_client_operation_duration_seconds`, enviada pela instrumentação do `psycopg2`. Em 6 h:

- **Todas as 23.194 consultas** caíram na mesma faixa do histograma, a de 0 a 5 segundos.
- A média, que não depende das faixas, é de **1,57 ms**.
- As faixas são 0, 5, 10, 25, 50 … 10.000. No `donation-service`, em Go, elas vão de 0,001 a 10.

## Causa

A métrica é medida em segundos, mas as faixas são as que o SDK do Python usa por padrão, pensadas para milissegundos. A instrumentação do Flask define as próprias (`explicit_bucket_boundaries_advisory`), e por isso a latência HTTP sai certa. A do `dbapi`, que atende o `psycopg2`, não define nenhuma na versão 0.67b1.

Com tudo na primeira faixa, o percentil vira só uma interpolação entre 0 e 5 s: 95% de 5 s dá os 4.750 ms.

## Solução

**Em aberto.** Nenhum painel, regra ou alerta usa essa métrica hoje. Até haver correção:

- a latência do banco sai dos spans do APM, que guardam a duração real;
- desta métrica, só a média (`_sum` dividido por `_count`) e a contagem são confiáveis.

**Lição:** antes de escolher um limiar, comparar o número com outra fonte. Um monitor de p95 sobre esta métrica nasceria disparado.

## Como verificar

No Thanos Query, `sum by (le) (db_client_operation_duration_seconds_bucket{exported_job="solidarytech/ngo-service"})`: enquanto o problema existir, a faixa `5.0` tem o mesmo valor da `+Inf`.
