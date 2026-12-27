# 0051 — Com a DATABASE_URL mal escrita, o `ngo-service` escrevia a senha do banco no log

**Onde:** `solidarytech-microservices`, em `ngo-service/app.py` · **Data:** 27/12/2026 · **Fase:** 5

## Sintoma

Nenhum no ambiente. O defeito apareceu em teste, com uma senha inventada. Com um `%` sem escape nela, o serviço não sobe e escreve a senha inteira no log:

```
CRITICAL - Erro ao conectar ao PostgreSQL: invalid dsn: invalid percent-encoded token: "inventada%zz"
```

**Hoje não acontece.** O Terraform gera a senha só com letras e números (`special = false`, em `infra/secrets.tf`).

## Investigação

O caso surgiu no desenho dos guardrails do `aiops-service`, que lê os logs dos serviços e vai mandá-los à OpenAI. A primeira proposta era tratar a senha na máscara, antes do envio. **Foi o usuário quem apontou que o problema não estava na máscara, e sim na aplicação, que expõe dado sensível no log.** A máscara só protegeria a OpenAI: a senha continuaria no Loki, para quem lesse o log.

- **Só dois serviços recebem a senha do banco:** o `ngo-service` e o `donation-service`. O `donation-service` já está protegido, porque o `pgx` esconde a senha no texto do erro
- **O texto do erro depende do que falhou.** Medido com o `psycopg2` 2.9.13 e senhas inventadas:

| Situação | Erro | A senha aparece? |
|---|---|---|
| `%` sem escape, ou espaço, na senha | `ProgrammingError` | Sim, inteira |
| Banco fora do ar | `OperationalError` | Não |
| Servidor que não existe | `OperationalError` | Não |
| `@` ou `/` na senha | `OperationalError` | Um pedaço |

## Causa

O serviço escrevia no log o texto de qualquer erro de conexão. Quando o endereço está mal escrito, a biblioteca do PostgreSQL cita o trecho que não entendeu, e esse trecho é a senha.

## Solução

No [PR #24](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/24), o `ProgrammingError` é tratado antes dos outros e o texto dele não vai para o log:

```python
except psycopg2.ProgrammingError:
    # O texto deste erro pode trazer a senha.
    log.critical("Erro ao conectar ao PostgreSQL: DATABASE_URL inválida.")
    sys.exit(1)
```

Os outros erros continuam com o texto, porque ele diz por que o banco não respondeu.

**O que ficou de fora:** `@` ou `/` na senha. O endereço é cortado no lugar errado, e um pedaço dela vira nome de servidor ou porta. A AWS [não aceita esses dois caracteres](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateDBInstance.html) na senha principal do RDS, que é a que o serviço usa. Sobra o endereço escrito à mão para outro banco.

## Como verificar

Na pasta `ngo-service`, os dois testes de `tests/test_conexao.py` passam. O primeiro falha se a correção for retirada:

```bash
pytest -v tests/test_conexao.py
```
