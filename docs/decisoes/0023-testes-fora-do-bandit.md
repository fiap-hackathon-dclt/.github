# 0023 — Os testes ficam fora do Bandit

**Status:** aceita · **Domínio:** Segurança · CI/CD · **Data:** 30/11/2026 · **Fase:** 5

## Contexto

Os serviços Python ganharam testes unitários com `pytest`. Neles, `assert` é o jeito normal de conferir um resultado.

O Bandit acusa todo `assert` com a regra `B101`, porque em código de produção uma checagem feita com `assert` desaparece quando o Python roda otimizado (`python -O`). Nos testes, que não vão para a imagem, o alerta não tem fundamento.

O `python-ci` envia ao DefectDojo o relatório do Bandit com todas as severidades ([0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md)). Medido com os testes já escritos:

| Serviço | Achados no relatório | `B101` nos testes | Achado real no `app.py` |
|---|---|---|---|
| `ngo-service` | 17 | 16 | 1 (`B104`) |
| `volunteer-service` | 19 | 18 | 1 (`B104`) |

No Go o problema não existe: o Gosec ignora os arquivos `_test.go` por padrão.

## Decisão

No `python-ci`, o Bandit ignora a pasta `tests/` e o `conftest.py` (`-x ./tests,./conftest.py`), tanto no relatório quanto no log. A mudança sai na `v1.1.0` do `reusable-workflows`.

## Alternativas descartadas

**Ignorar só o `B101` nos testes, com um arquivo de configuração do Bandit em cada serviço.** É mais preciso, porque as outras regras continuariam olhando os testes. Mas é um arquivo a mais por serviço, e os testes ainda gerariam outro ruído típico, como senha falsa fixa (`B105`).

**Marcar cada `B101` como falso positivo no DefectDojo.** Seria trabalho manual a cada teste novo, e o achado real continuaria escondido entre os falsos até a triagem.

**Não fazer nada.** Mais de 90% do relatório seria ruído. É o mesmo raciocínio da [0018 do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0018-gate-em-critical.md): "um gate que a pessoa aprende a contornar é pior que nenhum".

## Consequências

- O relatório de cada serviço Python cai de 17 e 19 achados para 1, e o que sobra é o achado real
- Um padrão inseguro escrito dentro de um teste deixa de ser visto. Ele não chega à produção, e segredos em teste continuam cobertos pelo Gitleaks
- Os callers dos serviços Python passam para a `v1.1.0`

## O que esta decisão não resolve

- O `B104` que sobra (o servidor de desenvolvimento escutando em `0.0.0.0`), que vai para a triagem no DefectDojo
- Testes que fiquem fora de `tests/` ou do `conftest.py`, que voltariam a ser analisados

## Onde aprofundar

A seção "Bandit" da documentação do [`python-ci`](https://github.com/fiap-hackathon-dclt/reusable-workflows/tree/main/docs/python-ci).
