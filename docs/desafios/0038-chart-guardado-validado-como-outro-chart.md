# 0038 — O CI validou o chart guardado do Thanos como outro chart, e a varredura leu os valores padrão

**Onde:** `solidarytech-gitops` (`.github/workflows/validate.yml`) · **Data:** 17/12/2026 · **Fase:** 5

## Sintoma

No PR #16, que guarda o chart `stevehipwell/thanos` descompactado em `platform/observability/thanos/charts/thanos/` ([ADR 0056](../decisoes/0056-thanos-sem-disco-antes-do-slo.md)), o check "Validate manifests" passou. Mas o relatório do Trivy do `thanos` trazia `thanos-query` e `thanos-store-gateway`, que o embrulho desliga, e nada do Receive, que é o que ele liga.

## Investigação

- O laço do `validate.yml` lista os charts com `find platform -name Chart.yaml`. Com o chart guardado, ele passou a achar dois: o embrulho e `platform/observability/thanos/charts/thanos`.
- A renderização e o relatório são nomeados pelo nome da pasta, e as duas se chamam `thanos`. O chart guardado veio depois na ordem, foi renderizado com os valores padrão e sobrescreveu a renderização do embrulho.
- O kubeconform passou nos dois, então nada reprovou. O erro só apareceu ao conferir quais recursos o relatório citava.

## Causa

O laço supunha que todo `Chart.yaml` em `platform/` é um embrulho. Guardar um chart dentro de `charts/` quebrou essa suposição.

## Solução

O `find` passou a excluir `*/charts/*`. A renderização real do embrulho tem 9 recursos, e o Trivy local deu nela 0 HIGH e 0 CRITICAL, 2 MEDIUM (KSV-0125, o `quay.io` fora de uma lista de registries confiáveis) e 4 LOW.

**Lição:** um relatório verde não diz o que foi analisado. Vale conferir os recursos que o relatório cita.

## Como verificar

No artefato `trivy-config` de um PR, o relatório do `thanos` cita `thanos-receive-ingestor` e `thanos-receive-router`, e o log não tem o grupo `platform/observability/thanos/charts/thanos`.

> **17/12/2026:** pela [ADR 0058](../decisoes/0058-chart-do-thanos-baixado-como-os-outros.md), o chart do Thanos deixou de ficar guardado no Git. A correção do `find` ficou, como proteção contra o mesmo erro.
