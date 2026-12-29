# 0042 — O environment `production` é "o que muda produção"

**Status:** aceita · **Domínio:** CI/CD · Segurança · **Data:** 04/12/2026 · **Fase:** 5 · **Validação:** validada em 07/12. Em 04/12, a aba *Deployments* do `solidarytech-iac` registrou 10 execuções no `production`, todas da `main`. Entre elas estão os applies da `foundation`, da `infra` e da `addons` depois do merge do PR #12 (`3fbeae8`), e os jobs `secrets` dos dois workflows. O environment tem só a regra de branch `main`, e os 5 secrets digitados estão nele, nenhum no repositório. O destroy manual de 04/12 às 17:02 em Brasília registrou os dois jobs, `addons` e `infra`, cada um com o link da execução

> **29/12/2026:** o destroy agendado saiu pela [0110](0110-destroy-so-pelo-botao.md). O destroy manual continua declarando o `production`, e o resto desta ADR não muda.

## Contexto

O environment `production` nasceu para a aprovação do destroy manual ([0030](0030-esteira-de-iac-por-ciclo-de-vida.md)). Por isso, o destroy agendado não o declarava: de madrugada não haveria quem aprovasse. A aprovação saiu na [0039](0039-environment-production-sem-aprovacao.md), e a [0040](0040-segredo-digitado-entra-pelo-github.md) pôs nele os segredos que uma pessoa digita.

Em 04/12, o environment estava sendo usado pela metade:
- o destroy manual o declarava, mas só para registrar a execução;
- os jobs `secrets` o declaravam, mas os secrets tinham sido cadastrados no repositório;
- o apply da `infra`, da `addons` e da `foundation` não o declarava, embora os workflows reutilizáveis aceitem o input.

O usuário avaliou abrir mão dele ou usá-lo de verdade, e escolheu usar.

## Decisão

- **Todo job que muda produção declara o `production`:** o apply da `infra`, da `addons` e da `foundation`, o destroy (manual e agendado, sem a expressão que o tirava do agendado) e os jobs `secrets` da `foundation` e da `observability`
- **Os segredos digitados ficam como secrets do environment**, e não do repositório, como a 0040 já previa
- **Continua sem aprovação** ([0039](0039-environment-production-sem-aprovacao.md)), com a regra de branch da `main`

## Alternativas descartadas

**Abrir mão do environment.** Os secrets ficariam no repositório, legíveis por qualquer branch, e não haveria histórico de mudanças em produção. Menos peças, mas sem nenhum ganho além disso.

**Deixar como estava.** Meio usado, com um papel que ninguém conseguiria explicar.

## Consequências

- **A aba *Deployments* do repositório vira o histórico das mudanças em produção:** quem disparou, quando, o commit e o link de cada apply e destroy. É evidência para o vídeo e para o relatório
- Os secrets digitados só são lidos por jobs da `main`
- Uma trava futura, como um tempo de espera ou um aprovador, entra no environment, sem mexer nos workflows
- Com o environment declarado, a `sub` do token OIDC desses jobs passa a `environment:production`, que a trust da role de apply já aceita
- O plan dos PRs não o declara, porque só lê

## O que esta decisão não resolve

- O CD dos microsserviços fica fora: a trust da role de CI aceita só a `main` sem environment, então os deploys pelo Argo CD não aparecem na aba *Deployments*

## Onde aprofundar

A [documentação de environments do GitHub](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment).
