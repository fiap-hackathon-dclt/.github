# 0039 — O environment `production` sem aprovação: a trava é a branch e o `DESTROY` digitado

**Status:** aceita · **Domínio:** CI/CD · Segurança · **Data:** 04/12/2026 · **Fase:** 5

## Contexto

O environment `production` do `solidarytech-iac` tinha duas regras: só a `main` pode usá-lo, e um revisor obrigatório, `vitorfprado`, com `prevent_self_review: false`. Quem dispara a esteira é o mesmo login que aprova.

Ele é usado no destroy manual, que pela [0030](0030-esteira-de-iac-por-ciclo-de-vida.md) exige digitar `DESTROY` e a aprovação. A trust da role de apply aceita a `sub` desse environment ([0024](0024-bootstrap-em-bash.md)).

No ToggleMaster, a aprovação foi retirada, e o environment ficou só com a regra de branch. O usuário não precisa da aprovação.

## Decisão

- **Sem revisor obrigatório.** O `production` fica só com a regra de branch, a `main`, igual ao ToggleMaster
- **O destroy manual continua exigindo digitar `DESTROY`**

## Alternativas descartadas

**Manter a aprovação.** Com o mesmo login disparando e aprovando, ela não traz uma segunda pessoa à decisão: é um clique a mais na mesma tela.

## Consequências

- O destroy manual roda depois de digitar `DESTROY`, sem esperar aprovação
- Um job da `main` que declare o environment assume a role de apply sem esperar ninguém. A trava que continua valendo é a regra de branch: outra branch não consegue declarar o environment
- Um job de esteira que use o `production` deixa de pedir aprovação a cada execução

## O que esta decisão não resolve

- Por que o destroy agendado nunca disparou ([desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md)). O agendado não usa o environment, então a aprovação não era a causa

## Onde aprofundar

A [0030](0030-esteira-de-iac-por-ciclo-de-vida.md), sobre o destroy manual e o agendado.
