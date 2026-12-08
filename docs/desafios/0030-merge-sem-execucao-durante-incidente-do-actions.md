# 0030 — Merge sem execução da esteira durante um incidente do GitHub Actions

**Onde:** `solidarytech-microservices` (`analytics-service.yml`) · **Data:** 07/12/2026 · **Fase:** 5

## Sintoma

O merge do PR #18 (`dd187f9`, 19:40:57 UTC) mudou `analytics-service/**`, o caminho que dispara o workflow no push para a `main`. Cinco minutos depois, nada tinha rodado:

```
execuções para o merge: 0
check-runs no merge: 0
```

O gitops continuava com a tag antiga do `analytics-service` (`dd819a1`), e o pod era o mesmo das 18:57 UTC.

## Investigação

- A página de status do GitHub marcava o Actions como `major_outage`. O incidente "Disruption with GitHub Actions" foi aberto às 19:29:21 UTC; às 19:42 o GitHub relatou mitigação, recuperação e atraso enquanto processava a fila acumulada.
- O workflow dispara só por `pull_request` e `push`, sem `workflow_dispatch`. Se o evento de push se perder, não há como rodar a esteira para esse commit sem um commit novo no caminho do serviço.

## Causa

Indisponibilidade do GitHub Actions, externa ao projeto. A esteira inteira, CI e CD ([ADR 0037](../decisoes/0037-ci-e-cd-no-mesmo-workflow-por-servico.md)), depende dele.

## Solução

Nenhuma ação foi preciso: o GitHub processou a fila acumulada e criou a execução às 19:49:51 UTC, 9 minutos depois do merge. Ela terminou com sucesso, e o CD gravou a tag `dd187f9` no gitops (`a5ed724`).

O risco continua: se um evento de push se perder de vez, o workflow não tem `workflow_dispatch` para rodar de novo, e a saída é um commit novo no caminho do serviço.

**Lição:** antes de concluir que a esteira quebrou, conferir a página de status do GitHub. Um merge feito durante um incidente pode não gerar execução nenhuma, e o cluster continua na versão anterior sem nenhum erro visível.

## Como verificar

Uma execução do `analytics-service` aparece para o commit `dd187f9`, o CD grava a tag nova no gitops, e o pod passa a usar a imagem `dd187f9`. Conferido em 08/12, no cluster recriado.
