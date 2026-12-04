# 0022 — O push foi para um PR que já tinha sido mergeado

**Onde:** `solidarytech-iac`, PR #10 · **Data:** 04/12/2026 · **Fase:** 5

> **Corrigido em 04/12/2026.** A primeira versão deste desafio atribuiu o problema a um evento de push perdido pelo GitHub. Não houve evento perdido: o PR já estava fechado.

## Sintoma

O commit `40bd426`, que separava a conta do Datadog num workflow próprio ([0041](../decisoes/0041-workflow-proprio-para-a-observabilidade.md)), foi enviado para a branch do PR #10. Cinco minutos depois:

```
branch no GitHub (git/refs):   40bd426
ponta do PR (pulls/10):        ec76e39   mergeable_state: unknown
esteira do PR:                 só a execução do ec76e39
```

A leitura foi a errada: "o GitHub perdeu o evento do push". Um commit vazio (`66d30c3`) foi enviado para gerar um evento novo, e a ponta continuou no `ec76e39`.

## Investigação

A linha do tempo do PR mostrou o que aconteceu:

| Hora (UTC) | Evento |
|---|---|
| 13:07 | A esteira do PR #10 passou no `ec76e39` |
| 13:09:11 | **O PR #10 foi mergeado no `ec76e39`** (merge `415de49`) |
| depois | A separação foi feita e enviada para a branch, já fora de qualquer PR aberto |

Um PR fechado não recebe commits novos, então a ponta dele fica parada no commit do merge. As verificações olharam a ponta do PR e a branch, mas não o estado do PR (`state: closed`, `merged: true`).

## Causa

Erro de processo: o push foi feito sem conferir se o PR ainda estava aberto, e o PR parado foi lido como falha do GitHub.

Consequência na `main`: entrou a regra dos segredos com o job do Datadog ainda no `IaC — Foundation` ([0040](../decisoes/0040-segredo-digitado-entra-pelo-github.md)). Ela funciona, mas não segue a 0041.

## Solução

A separação foi copiada (`cherry-pick`) para uma branch nova a partir da `main` e entrou no [PR #11](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/11), sem o commit vazio. A branch `feat/segredos-pelo-github` ficou com os dois commits que nunca entraram.

**Antes de mexer num PR, conferir se ele ainda está aberto:**

```bash
gh api repos/<org>/<repo>/pulls/<n> --jq '"\(.state) merged=\(.merged) ponta=\(.head.sha[0:7])"'
```

E, depois de um push, que a ponta do PR é o commit enviado, antes de confiar nos checks.

## Como verificar

O PR #11 está aberto, com a ponta no commit da separação e uma execução da esteira para ele.
