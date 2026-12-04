# 0023 — Com o `Chart.lock` versionado, o `helm dependency build` exige o repositório cadastrado

**Onde:** `solidarytech-gitops`, `.github/workflows/validate.yml` · **Data:** 04/12/2026 · **Fase:** 5

## Sintoma

O passo novo da validação, que renderiza os charts embrulho de `platform/` ([0038](../decisoes/0038-observabilidade-collector-no-meio-pilha-no-gitops.md)), falhou no teste local, antes do PR:

```
::group::platform/observability/kube-prometheus-stack
Error: no repository definition for https://prometheus-community.github.io/helm-charts.
Please add the missing repos via 'helm repo add'
```

## Investigação

- No primeiro teste, com o Helm v4.3.2 sem nenhum repositório cadastrado, o `helm dependency build` funcionou nos quatro charts. Ele baixou as dependências direto pelas URLs do `Chart.yaml` e **gerou** o `Chart.lock` de cada um.
- No segundo teste, os `Chart.lock` já existiam, como vão existir no repositório. Aí o mesmo comando passou a exigir o repositório cadastrado.
- O runner do GitHub começa sem nenhum repositório cadastrado, então o passo falharia no primeiro PR, e só no runner.

## Causa

Sem `Chart.lock`, o `dependency build` resolve as dependências pela URL e cria o arquivo. Com o `Chart.lock`, ele baixa exatamente o que está travado e procura cada URL entre os repositórios cadastrados.

## Solução

O passo cadastra antes os repositórios que aparecem nos `Chart.yaml` de `platform/`, com nomes gerados (`dep1`, `dep2`…). Assim, um chart novo com um repositório novo entra sem mexer no workflow.

Testado de novo com o Helm sem nenhum repositório cadastrado: os quatro charts renderizados, e o Collector também com o Datadog ligado, com 123 objetos válidos.

## Como verificar

O check `Validate manifests` de um PR que mexe em `platform/` passa no runner.
