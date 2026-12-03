# 0035 — CD automático: a esteira grava a tag no GitOps com uma deploy key guardada no SSM

**Status:** aceita, exceto no ruleset da `main` do gitops, superada pela [0036](0036-dois-rulesets-na-main-do-gitops.md) · **Domínio:** CI/CD · GitOps · Segurança · **Data:** 03/12/2026 · **Fase:** 5 · **Validação:** validada em 03/12. Depois do apply da `foundation`, o simulador do IAM deu à role de CI `kms:Decrypt` *allowed* no contexto da deploy key e *implicitDeny* nos contextos do token do Terraform e da senha do Argo CD. No merge do PR #14 dos microsserviços (`dd819a1`), os 4 jobs `cd` gravaram a tag no gitops, entre 17:59:39 e 18:00:31 UTC, todos na primeira tentativa: os pushes não colidiram, e as tentativas seguem testadas só localmente. Do commit no gitops ao sync, de 2 a 5 minutos, pelo intervalo de consulta do Argo CD. Os 4 serviços convergiram às 18:05:23 com a imagem nova, e uma doação de ponta a ponta levou o total da ONG 1 de 50 para 75

> **03/12/2026 — superada em parte pela [0036](0036-dois-rulesets-na-main-do-gitops.md).** Caiu: a C5 como um ruleset só, igual ao do iac, com a deploy key como única exceção a todas as regras e a branch obrigatoriamente atualizada. Continua valendo: a deploy key no SSM, a leitura dela pela role de CI, o job `cd` no workflow do CI, as tentativas de push, a validação no PR, a `ECR_REGISTRY`, e a deploy key como exceção ao PR obrigatório.

## Contexto

A [0034](0034-gitops-servicos-no-cluster.md) pôs os quatro serviços no cluster, com a primeira tag gravada à mão. O `cd.yml` do `reusable-workflows`, copiado do ToggleMaster, grava a tag no values do serviço e faz o push. Ele recebe um `GITOPS_TOKEN` como secret do GitHub, o que contraria a [0025](0025-variables-pelo-terraform-segredos-na-aws.md), e não tenta de novo se o push for recusado. Nenhum CI o chama ainda.

A `main` do `solidarytech-gitops` não tem proteção: qualquer push vai direto para o cluster.

## Decisão

| # | Decisão |
|---|---|
| **C1** | A credencial do CD é uma **deploy key SSH** do `solidarytech-gitops`, com escrita só nesse repositório. O bootstrap ([0024](0024-bootstrap-em-bash.md)) gera o par, guarda a chave privada no SSM (`SecureString`, com a chave KMS do state) e registra a pública com o login de quem administra a org |
| **C2** | A role de CI ganha `ssm:GetParameter` só nesse parâmetro, e `kms:Decrypt` com a condição `kms:EncryptionContext:PARAMETER_ARN`: por essa role, a chave do state decifra só esse parâmetro. O `cd.yml` recebe o ARN da role e o nome do parâmetro, sem secret. O contrato muda, então ele vira a v3.0.0 |
| **C3** | O CD é um job `cd` no mesmo workflow do CI, com `needs: ci`, só no push na `main` |
| **C4** | O push do `cd.yml` faz até 3 tentativas, com `git pull --rebase` entre elas. Cada serviço mexe só no próprio values, então o rebase não conflita |
| **C5** | A `main` do `solidarytech-gitops` ganha um ruleset como o do `solidarytech-iac`: PR obrigatório, sem force push nem exclusão, checks obrigatórios. A deploy key é a única exceção (`bypass_mode: always`) |
| **C6** | Um workflow de validação no PR do gitops: `helm lint`, `helm template` de cada serviço e validação de schema, com os CRDs do `ExternalSecret` e da `Application` |
| **C7** | A `foundation` grava a variable `ECR_REGISTRY` no `solidarytech-microservices`, como já faz com a `AWS_ROLE_ARN` |

## Alternativas descartadas

**Token pessoal com *Contents: write*.** Expira e fica preso à conta de uma pessoa.

**GitHub App.** Não expira e não depende de uma pessoa, mas a configuração não cabe no prazo, como na 0025.

**Ampliar o token do Terraform.** Uma credencial com duas funções: o vazamento de uma expõe a outra.

**Manter o `GITOPS_TOKEN` como secret do GitHub, como no ToggleMaster.** Contraria a 0025.

**Um workflow de CD por serviço, disparado por `workflow_run`, como no ToggleMaster.** Duas execuções para acompanhar por serviço, e o vínculo com a imagem testada fica implícito.

**Só um grupo de concorrência, sem as tentativas.** Serializa os CDs entre si, mas não protege de um merge no gitops no meio do caminho.

**Registrar a deploy key pela interface web.** A chave não seria apagada junto com a autorização do `gh`, mas vira passo manual fora do script.

**Dry-run contra o cluster na validação do PR.** Exigiria o ambiente de pé e uma credencial do cluster no PR.

## Consequências

- O GitHub continua sem segredo nenhum: a chave privada existe no SSM e, durante o job, no runner
- **A deploy key fica atrelada à autorização do GitHub CLI de quem rodou o bootstrap.** Uma chave criada com token OAuth é apagada pelo GitHub quando esse token é revogado. O bootstrap, rodado de novo, detecta a falta e gera outra. O `gh auth logout` só apaga o login local e não revoga
- **A organização precisa permitir deploy keys**, o que o GitHub desliga por padrão em organizações novas ([desafio 0020](../desafios/0020-deploy-keys-desligadas-na-org.md)). A configuração vale para a org inteira, e desligá-la depois desativa a chave do CD
- Pessoas só mudam o cluster por PR no gitops; o CD grava direto
- A chave KMS do state passa a ter um segundo uso, limitado a um parâmetro pela condição

## O que esta decisão não resolve

- A rotação periódica da deploy key: o bootstrap troca a chave quando pedido, mas nada lembra de pedir
- O rollback: voltar uma versão é um PR no gitops com a tag anterior, sem automação
- A promoção entre ambientes: só existe `prod`
- A assinatura dos commits do CD

## Onde aprofundar

A [API de deploy keys do GitHub](https://docs.github.com/en/rest/deploy-keys/deploy-keys), sobre a chave apagada junto com o token OAuth; [o Parameter Store e o KMS](https://docs.aws.amazon.com/kms/latest/developerguide/services-parameter-store.html), sobre o contexto `PARAMETER_ARN`; o `.github/workflows/cd.yml` do `flag-service` no ToggleMaster.
