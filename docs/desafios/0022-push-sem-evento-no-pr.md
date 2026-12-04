# 0022 — O GitHub gravou o push, mas o PR não andou e a esteira não rodou

**Onde:** `solidarytech-iac`, PR #10 · **Data:** 04/12/2026 · **Fase:** 5

## Sintoma

O commit `40bd426` foi enviado para a branch do PR #10. Cinco minutos depois:

```
branch no GitHub (git/refs):   40bd426
head do PR (pulls/10):         ec76e39   mergeable_state: unknown
commits do PR:                 ec76e39
esteira do PR:                 só a execução do ec76e39
```

O PR continuava mostrando os checks verdes do commit anterior, que ainda tinha o job do Datadog no `IaC — Foundation`. Um merge nesse estado levaria código que nenhuma esteira validou.

## Investigação

- O `git push` respondeu `Everything up-to-date` ao ser repetido, e a API de refs confirmou a branch no `40bd426`. O push chegou.
- O GitHub não processou o evento do push: o PR não atualizou a ponta, e o `pull_request` (`synchronize`) não disparou o `iac-plan.yml`, que não tem filtro de caminho.
- O [status do GitHub](https://www.githubstatus.com/) mostrava todos os componentes operacionais, sem incidente aberto.
- **Já tinha acontecido em 02/12**, durante o incidente "Webhooks and Actions": o evento do commit `21dc453` se perdeu, e a saída foi um commit novo, o `bc741cb` ("dispara o plan de novo"). Daquela vez não virou desafio.

## Causa

Um evento de push perdido no GitHub, fora do nosso controle. Desta vez, sem incidente declarado.

## Solução

Pendente da escolha entre gerar um evento novo com um commit vazio na branch, como em 02/12, ou fechar e reabrir o PR.

**Para não repetir o erro de leitura:** depois de um push num PR, conferir que a ponta do PR (`gh api repos/<org>/<repo>/pulls/<n> --jq .head.sha`) é o commit enviado, antes de confiar nos checks.

## Como verificar

A ponta do PR é o último commit da branch, e há uma execução da esteira para ele.
