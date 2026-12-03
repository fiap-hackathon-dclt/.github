# 0036 — Dois rulesets na `main` do GitOps: a deploy key pula o PR, mas não reescreve o histórico

**Status:** aceita · **Domínio:** GitOps · Segurança · CI/CD · **Data:** 03/12/2026 · **Fase:** 5 · **Validação:** validada em 03/12. `GET /rules/branches/main` mostrou as quatro regras ativas, com `strict=false`, e um push direto de pessoa foi recusado com `GH013` pelo PR obrigatório e pelo check. Os 4 pushes do CD foram avaliados como `bypass` no `main-por-pr`, cujas duas regras falharam, e passaram no `historico-protegido` (*rule suites* do GitHub). O GitHub atribui os pushes da deploy key a quem a registrou

## Contexto

A C5 da [0035](0035-cd-automatico-com-deploy-key-no-ssm.md) previa, na `main` do `solidarytech-gitops`, um ruleset igual ao do `solidarytech-iac`: PR obrigatório, sem force push nem exclusão, checks obrigatórios e a branch atualizada. A deploy key do CD seria a única exceção, com `bypass_mode: always`.

Ao detalhar o ruleset, apareceram dois problemas:

- **A exceção de um ruleset vale para todas as regras dele.** A deploy key pularia o PR, mas também poderia dar force push ou apagar a `main`. A documentação do GitHub avisa que uma deploy key com escrita faz, pelo `git`, o mesmo que um admin do repositório.
- **Com a branch obrigatoriamente atualizada (`strict: true`, como no iac),** cada deploy desatualizaria todos os PRs abertos no gitops. Um merge nos microsserviços gera até 4 commits do CD na `main`.

## Decisão

| # | Decisão |
|---|---|
| **R1** | Ruleset `main-por-pr`: PR obrigatório, com 0 aprovações como no iac, e o check `Validate manifests` verde. A deploy key é exceção (`bypass_mode: always`) |
| **R2** | Ruleset `historico-protegido`: sem exclusão e sem force push na `main`, sem exceção para ninguém, nem a deploy key nem admins |
| **R3** | `strict_required_status_checks_policy: false`: o PR não precisa estar atualizado com a `main` para o merge |
| **R4** | Os dois criados por `gh api` com o login de um admin, como no iac ([0025](0025-variables-pelo-terraform-segredos-na-aws.md)) |

## Alternativas descartadas

**Um ruleset só, com a deploy key como exceção, como previa a 0035.** A chave do CD poderia reescrever ou apagar a `main`, e com ela o registro de tudo o que foi promovido.

**`strict: true`, como no iac.** Todo PR aberto no gitops precisaria de *update* a cada deploy.

## Consequências

- Ninguém consegue force push nem apagar a `main`. Desfazer um commit do CD é um revert, por PR
- Um PR pode entrar validado contra uma `main` de alguns commits atrás. O risco é baixo: o CD só troca a linha `tag:` de cada values
- Os commits do CD entram sem passar pela validação. Ela roda depois, no push, como sinal
- O check precisa continuar se chamando `Validate manifests`. Renomear o job trava o merge dos PRs

## O que esta decisão não resolve

- A aprovação por outra pessoa: 0 aprovações, como no iac
- O versionamento dos rulesets: a referência é o README do gitops e o `gh api`

## Onde aprofundar

A [API de rulesets do GitHub](https://docs.github.com/en/rest/repos/rules), sobre os tipos de exceção, e o [guia de deploy keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys), sobre o que uma chave com escrita pode fazer.
