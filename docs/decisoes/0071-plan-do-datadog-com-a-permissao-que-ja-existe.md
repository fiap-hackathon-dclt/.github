# 0071 — O plan do `datadog` nos PRs usa a permissão que já existe

**Status:** aceita · **Domínio:** CI/CD · Segurança · **Data:** 24/12/2026 · **Fase:** 5 · **Validação:** parcial em 24/12. No [PR #29](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/29), a role de plan leu o segredo sem permissão nova, e o Datadog aceitou a consulta durante o plan. Falta: o aviso ⚠️ num PR aberto com o ambiente desligado

## Contexto

A [0065](0065-stage-datadog-e-monitor-de-queda-total.md) põe o stage `datadog` na matriz do `iac-plan.yml`. O plan mostra no PR o monitor que vai nascer ou mudar, e o provider do Datadog ainda valida a consulta na API durante o plan. Uma consulta errada aparece antes do merge.

Para isso, a role de plan precisa ler as keys no Secrets Manager ([0069](0069-terraform-do-datadog-le-as-keys-da-aws.md)). Ela já consegue: a policy `le-segredos-da-infra`, criada pelo stage `infra` ([0029](0029-stage-infra.md)), dá leitura em `solidarytech/*`. Conferido em 24/12, pela simulação do IAM, com o ambiente ligado.

Essa policy cai junto com a `infra` no destroy. Com o ambiente desligado, a role não lê o segredo.

## Decisão

O `datadog` entra na matriz com **`required: false`**, como o `addons`, e **nenhuma permissão nova é criada**.

## Alternativas descartadas

**Permissão permanente, só para esse segredo, no stage `foundation`.** O plan funcionaria a qualquer hora. Em troca, quem abre PR alcançaria as keys também com o ambiente desligado. No ToggleMaster, as 9 mudanças só de Datadog foram feitas com o ambiente ligado, então o ganho seria raro.

**Deixar o `datadog` fora do plan.** Nada a configurar, mas um erro na consulta só apareceria no apply, depois do merge.

## Consequências

- **Um PR que mexe em monitor é aberto com o ambiente ligado.** Com ele desligado, o plan do `datadog` falha e vira um aviso ⚠️ no comentário do PR, sem travar o merge
- **Um PR aberto neste repositório alcança a Application key,** como já alcançava os outros segredos do projeto. Hoje são 4 pessoas, todas admins. Um PR vindo de fork não assume a role: o GitHub não dá a ele o `id-token: write` que o OIDC exige
- **Se a falha à noite incomodar,** a permissão permanente é um PR pequeno na `foundation`

## O que esta decisão não resolve

- Os checks do `datadog` no ruleset da `main`. O README do `solidarytech-iac` pede que uma stage nova entre na lista, e isso só pode ser feito depois do merge: antes dele, os outros PRs esperariam por checks que ninguém reporta

  > **24/12/2026, resolvido:** os dois entraram no ruleset `protection-main` logo depois do merge do [PR #29](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/29). A `main` passou de sete para nove checks exigidos.

## Onde aprofundar

- O argumento `validate` do [`datadog_monitor`](https://registry.terraform.io/providers/DataDog/datadog/latest/docs/resources/monitor).
- As [permissões do `GITHUB_TOKEN` em forks](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions), na documentação do GitHub.
