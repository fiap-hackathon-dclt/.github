# 0009 — Os `assert` dos testes viravam mais de 90% do relatório do Bandit

**Onde:** `reusable-workflows`, `python-ci` · **Data:** 30/11/2026 · **Fase:** 5

## Sintoma

Com os testes unitários escritos, o relatório do Bandit que o `python-ci` envia ao DefectDojo passou a ser quase só alerta de `assert`:

| Serviço | Achados | `B101` nos testes | Achado real no `app.py` |
|---|---|---|---|
| `ngo-service` | 17 | 16 | 1 (`B104`) |
| `volunteer-service` | 19 | 18 | 1 (`B104`) |

No log do CI nada aparecia: o `B101` é de severidade baixa, e o log mostra só média para cima (`-ll`).

## Investigação

A regra `B101` acusa todo `assert`. Em código de produção ela faz sentido: uma checagem de segurança feita com `assert` desaparece quando o Python roda otimizado (`python -O`).

Nos testes, `assert` é o jeito normal de o pytest conferir um resultado, e os testes não vão para a imagem: o Dockerfile copia só o `app.py`. O alerta não tinha fundamento ali.

O relatório que vai ao DefectDojo leva todas as severidades ([ADR 0022](../decisoes/0022-relatorios-antes-dos-gates-e-produto-por-servico.md)). Cada teste novo traria novos falsos positivos para alguém marcar à mão, e o achado real, o `B104`, ficaria escondido no meio deles.

No Go o problema não aparece: o Gosec ignora os arquivos `_test.go` por padrão.

## Causa

O Bandit varria a pasta inteira do serviço, testes incluídos, com a mesma régua do código de produção.

## Solução

No `python-ci` da `v1.1.0` do `reusable-workflows`, o Bandit ignora `tests/` e `conftest.py` (`-x ./tests,./conftest.py`) ([ADR 0023](../decisoes/0023-testes-fora-do-bandit.md)).

## Como verificar

```bash
cd volunteer-service
bandit -r . -f json | python -c "import json,sys; print(len(json.load(sys.stdin)['results']))"                          # 19
bandit -r . -x ./tests,./conftest.py -f json | python -c "import json,sys; print(len(json.load(sys.stdin)['results']))" # 1
```
