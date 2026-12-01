# 0014 — O `pip install` das imagens Python roda em todo build, apesar do cache

**Onde:** `ngo-service`, `volunteer-service` e o cache de build do `python-ci` · **Data:** 01/12/2026 · **Fase:** 5

## Sintoma

Ao validar o estágio final sem cache ([ADR 0028](../decisoes/0028-alpine-atualizado-a-cada-build.md)), o log do `Build image` mostrou o `pip install` do estágio `build` executando, e não `CACHED`:

```
#8 [build 2/4] WORKDIR /build          → CACHED
#9 [build 3/4] COPY requirements.txt . → CACHED
#10 [build 4/4] RUN --mount=type=cache,target=/root/.cache/pip pip install ...
#10 DONE 1.2s
```

## Investigação

O mesmo acontece nos três builds do `ngo-service` comparados, dois deles anteriores à mudança do `no-cache-filters`:

| Build | `pip install` |
|---|---|
| PR #11 (`apk upgrade`) | executou |
| `main`, depois do merge do PR #11 | executou, em 1,4 s |
| PR #12 (`no-cache-filters: runtime`) | executou, em 1,2 s |

As duas instruções anteriores vêm do cache. A exportação do cache termina sem erro (`sending cache export ... done`).

## Causa

Não identificada. O impacto medido é de 1,2 a 1,4 s por build.

## Solução

**Aceito sem correção, em 01/12/2026.** Com impacto de 1,2 a 1,4 s por build, a investigação não vale o esforço para o projeto.

Fica registrado o caminho, caso o assunto volte:
1. dois builds seguidos na mesma branch, para separar a troca de cache entre branches de um problema na própria camada;
2. um build sem o `--mount=type=cache` do pip, a suspeita principal. Na esteira, a montagem não ajuda, porque o runner começa vazio.

## Como verificar

No log do `Build image`, a linha `[build 4/4] RUN ... pip install` seguida de `CACHED` num build sem mudança no `requirements.txt`.
