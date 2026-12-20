# 0039 — O CI do gitops aprova uma regra com PromQL quebrado

**Onde:** `solidarytech-gitops` (`.github/workflows/validate.yml`) · **Data:** 20/12/2026 · **Fase:** 5

## Sintoma

Ao preparar as regras de gravação do SLO ([ADR 0061](../decisoes/0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md)), troquei `rate` por `rat` de propósito, para ver se a validação pegava. O kubeconform, com os mesmos schemas do CI, aprovou:

```
Summary: 1 resource found in 1 file - Valid: 1, Invalid: 0, Errors: 0, Skipped: 0
```

## Investigação

O `promtool` 3.16.0, a ferramenta oficial do Prometheus, reprovou o mesmo arquivo:

```
group "slo-donation-service", rule 1, "donation:requisicoes:taxa_5m":
could not parse expression: 1:5: parse error: unknown function with name "rat"
```

## Causa

Para o schema do CRD, o campo `expr` é só um texto. O kubeconform confere a forma do objeto, e não o PromQL dentro dele. Uma regra quebrada passaria pelo PR, e o dashboard e os alertas ficariam sem dado.

## Solução

**Em aberto.** A proposta é um passo no `validate.yml` com o `promtool`, na versão do Prometheus em uso: `check rules`, para a sintaxe, e `test rules`, para conferir as contas com dados simulados. Até lá, as regras do primeiro PR foram conferidas com o `promtool` na máquina local.

## Como verificar

Um PR com `rat(` no lugar de `rate(` numa `PrometheusRule` tem de reprovar no check `Validate manifests`.
