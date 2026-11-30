# 0008 — Os testes dos serviços Python morriam antes de começar

**Onde:** `ngo-service`, `volunteer-service` · **Data:** 30/11/2026 · **Fase:** 5

## Sintoma

Rodando os testes do `volunteer-service` num container com `AWS_PROFILE` vazio, o pytest não executou nenhum teste. A única saída foi:

```
CRITICAL - Falha ao conectar no DynamoDB: The config profile () could not be found
```

## Investigação

Os dois serviços Python preparam a conexão **no momento em que o `app.py` é carregado**, fora de qualquer função:

- o `ngo-service` cria o pool de conexões do Postgres e encerra o processo (`sys.exit(1)`) se não houver `DATABASE_URL` ou se a conexão falhar
- o `volunteer-service` cria o recurso do DynamoDB e encerra o processo se o boto3 reclamar da configuração

Um teste precisa carregar o `app.py` para chegar às rotas. Sem preparação, o carregamento tenta conectar no Postgres de verdade, ou, como no sintoma, encerra porque o boto3 não achou o perfil, e o pytest morre junto.

No `volunteer-service`, o boto3 não fala com a AWS ao criar o recurso, só quando a tabela é usada. O que derrubava era o `AWS_PROFILE`: um perfil inexistente na máquina de quem roda os testes basta para o carregamento falhar.

## Causa

Conexão aberta no carregamento do módulo, com encerramento do processo em caso de falha. Esse desenho funciona no container, mas não é carregável num teste.

## Solução

Um `conftest.py` em cada serviço, carregado pelo pytest antes de qualquer teste, sem mudar o código do serviço:

- **`ngo-service`:** define a `DATABASE_URL` e troca o `SimpleConnectionPool` por um objeto falso durante o carregamento do app
- **`volunteer-service`:** define as variáveis e **remove o `AWS_PROFILE`**, que os testes nunca usam. O app carrega de verdade, sem rede, e cada teste troca só a tabela por uma falsa

A alternativa, reestruturar os serviços com uma *app factory*, foi descartada por mexer no código do curso só para testar.

## Como verificar

```bash
docker run --rm -e AWS_PROFILE=perfil-que-nao-existe -v "$PWD/volunteer-service":/src:ro python:3.13-slim \
  sh -c 'cp -r /src /w && cd /w && pip install -q -r requirements.txt pytest==9.1.1 && pytest -q'
```

Saída esperada: `8 passed, 1 xfailed`, mesmo com o perfil inválido.
