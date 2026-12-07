# 0011 — O consumidor da fila em Go, pelo custo de execução

**Status:** aceita · **Domínio:** Serviços · FinOps · **Validação:** parcial · **Data:** 28/11/2026 · **Fase:** 5

## Contexto

A [0010](0010-consumidor-soma-arrecadacao-por-causa.md) definiu o que o consumidor da fila faz e deixou a linguagem em aberto, entre as duas do projeto: Go, do `donation-service`, e Python, do `ngo-service` e do `volunteer-service`.

O consumidor tem um formato misto: um laço que consome a fila o tempo todo e um servidor HTTP, para o `/health` e a rota de leitura dos totais, no mesmo processo.

A frente de FinOps do enunciado exige rightsizing de requests e limits com base em métricas medidas, e um forecast mensal. O cenário fala em picos imprevisíveis, ou seja, em réplicas extras quando a fila cresce.

Os serviços atuais foram medidos em 28/11/2026, no docker-compose local, parados, sem carga e sem OTel:

| | Go (`donation-service`) | Python + psycopg2 (`ngo-service`) | Python + boto3 (`volunteer-service`) |
|---|---|---|---|
| Imagem (`docker image ls`) | 26,6 MB | 93,4 MB | 137 MB |
| Memória parada (`docker stats`) | 3,8 MiB | 41 MiB | 62 MiB |

Em Python, o consumidor precisaria de boto3 e de um cliente HTTP: o `volunteer-service` é o piso dele.

## Decisão

O consumidor é escrito em **Go 1.27**, como na [0006](0006-go-1-27-python-3-13.md), com imagem distroless `static` e usuário `nonroot`, como na [0005](0005-imagens-minimas-com-cache.md), e com o `aws-sdk-go-v2` que o projeto já usa.

O motivo principal é o **custo de execução**:

- **Memória.** O request de memória decide quantos pods cabem num nó. Parado, o Go usa cerca de 16 vezes menos memória que o piso em Python. Requests menores põem mais pods por nó e exigem menos nós, e a diferença se multiplica a cada réplica extra nos picos
- **Imagem.** Ela é cerca de 5 vezes menor. O ECR cobra armazenamento por GB-mês, e cada commit na `main` gera uma imagem nova. Além disso, cada nó novo baixa a imagem antes de subir o pod: menos dado trafegado e escala mais rápida

Os motivos secundários são dois. A imagem distroless deixa menos para o Trivy acusar. E laço de consumo mais servidor HTTP é o caso natural das goroutines, sem servidor de aplicação no meio.

## Alternativas descartadas

**Python.** Tinha a favor um consumidor de referência pronto no `analytics-service` do ToggleMaster, com span link e `MessageAttributeNames`, e a instrumentação OTel quase automática. Contra ele pesaram:

- o piso de 62 MiB e 137 MB;
- o padrão do ToggleMaster, que inicia o laço na importação do app. O gunicorn importa o app uma vez por worker, então são vários laços por pod, e o `/health` não enxerga se algum deles morreu;
- mais pacotes de sistema para o Trivy.

## Consequências

- Mais código de instrumentação do que em Python: `otelhttp`, `otelaws` e a propagação manual pelos atributos da mensagem. O molde é o `evaluation-service` do ToggleMaster
- É o primeiro serviço do projeto a tratar o SIGTERM
- O Dockerfile reaproveita o do `donation-service`
- A manutenção exige Go na equipe. Esse risco foi levantado antes da decisão
- Os números medidos são piso. O rightsizing da frente de FinOps mede de novo com o serviço instrumentado e sob carga, e é esse número que vai para os requests, os limits e o forecast

## O que esta decisão não resolve

- Os valores de requests e limits
- O nome e a localização do consumidor no repositório
- Se o `otelaws` injeta sozinho o `traceparent` nos atributos da mensagem, ou se a propagação continua manual

  > 07/12/2026 — não injeta. O `otelaws` v0.73.0 põe o `traceparent` só no cabeçalho HTTP da chamada à AWS. Nos atributos da mensagem, a propagação é manual ([0048](0048-donation-service-banco-fila-e-desligamento.md)).

- O tempo de inicialização e a transferência da imagem, que não foram medidos

## Onde aprofundar

O `sqs.go` e o `otel.go` do [`evaluation-service` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/evaluation-service), para a propagação e a instrumentação em Go.
