# 0027 — A esteira de IaC sem resumo por IA, e a stage `foundation` que nunca é destruída

**Status:** aceita · **Domínio:** IaC · CI/CD · Segurança · **Data:** 01/12/2026 · **Fase:** 5 · **Validação:** validada em 01/12: plan e apply verdes, com 11 recursos criados, e as 4 imagens publicadas no ECR pela role de CI

> **29/12/2026.** Com o fim do DefectDojo ([0116](0116-defectdojo-aposentado.md)), a role de CI perde a permissão de gravar no bucket de relatórios. O resto da decisão não muda.

## Contexto

O bootstrap ([0024](0024-bootstrap-em-bash.md)) deixou o backend, as duas roles de IaC e o token do GitHub prontos. Os workflows de Terraform do `reusable-workflows` ainda eram os do ToggleMaster:
- resumiam o plano com a API da OpenAI, num composite action;
- usavam Terraform 1.15.8 por padrão;
- não passavam a chave KMS ao backend.

As esteiras dos microsserviços rodam com `publish: false`, porque ainda não existem nem ECR nem role. No ToggleMaster, os dois ficavam no stage de vida longa, fora do `destroy`, pelos três motivos da [ADR 0013 de lá](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0013-ecr-no-bootstrap.md):
- a CI publica sem subir o ambiente;
- as imagens sobrevivem ao `destroy`;
- o `destroy` não para em `RepositoryNotEmptyException`.

## Decisão

**`reusable-workflows` v2.0.0.**
- O resumo por IA sai: o passo, as entradas `summary-stage`, `openai-model` e `openai-api-key`, e o action `terraform-plan-summary`.
- O plano deixa de ser gravado com `-out`, que só existia para o resumo.
- O Terraform padrão é o 1.17.2.
- Entra a entrada opcional `state-kms-key-arn`, que passa `encrypt=true` e `kms_key_id` ao backend.
- É versão principal porque remove entradas. O `go-ci` e o `python-ci` não mudam, e os serviços seguem na `v1.1.0`.

**Stage `foundation` no `solidarytech-iac`, com state `solidarytech/foundation.tfstate` e nunca destruída.**

| Recurso | Configuração |
|---|---|
| ECR `solidarytech/{ngo,donation,volunteer,analytics}-service` | Módulo `ecr` v1.0.0, `IMMUTABLE`, scan no push, 7 dias sem tag, 30 com tag. Sem parâmetros SSM |
| Role `solidarytech-ci-microservices` | `sub` exata da `main` do `solidarytech-microservices`, com os IDs da org e do repositório ([desafio 0012](../desafios/0012-sub-do-oidc-com-ids.md)). Push nos 4 repositórios e `s3:PutObject` em `solidarytech-scan-reports-<conta>/solidarytech-microservices/*` |
| Variable `AWS_ROLE_ARN` | No `solidarytech-microservices`, pelo provider `github`, com o token lido do SSM ([0025](0025-variables-pelo-terraform-segredos-na-aws.md)) |

**Esteira.**
- O `iac-plan.yml` roda em todo PR para a `main`, com a role de leitura.
- O `iac-apply.yml` roda no push para a `main` que toque `foundation/**`, com a role de admin e `cancel-in-progress: false`.
- O `trivy.yaml` ignora os módulos baixados. O `.checkov.yaml` nasce sem exceções e ganha uma só no primeiro run: a `CKV_TF_1`, que pede módulo por hash de commit. Em troca, o ruleset `tags-imutaveis` do `terraform-aws-modules` bloqueia mover e apagar tags `v*`.
- Um ruleset na `main` exige PR e os checks do plan, criado pelo `gh api` porque o token do Terraform não tem *Administration*.

## Alternativas descartadas

**Manter o resumo por IA.** Exigiria uma chave paga da OpenAI no GitHub e um action para manter, e o plano completo já está no comentário do PR. É a decisão de não fazer.

**Desligar o resumo por padrão, mantendo o código.** Deixaria código morto e um arquivo de plano em disco só para ele.

**ECR na stage `infra`.** Recusada pelos três motivos da 0013 do ToggleMaster, que continuam valendo.

**Parâmetros SSM com as URLs do ECR, como no ToggleMaster.** Ninguém os lê: a esteira recebe a role pela variable, e o registry sai do `amazon-ecr-login`.

**Módulo por hash de commit, para passar na `CKV_TF_1` sem exceção.** O diff deixaria de mostrar a versão, e cada atualização exigiria procurar o hash. O risco que a regra cobre, uma tag movida para outro código, passa a ser bloqueado pelo ruleset.

**`sub` da role de CI com curinga, ou aceitando `pull_request`.** No PR, a imagem é construída mas não publicada, então a role não é assumida.

## Consequências

- A permissão no bucket de relatórios existe antes do bucket, que nasce na `infra` ([0019](0019-relatorios-no-s3-importados-pelo-keda.md)). Até lá, os callers dos serviços não passam `reports-bucket`, e nada é enviado
- O token do GitHub fica no state da `foundation`, que é criptografado com a chave própria
- O plan não tem `workflow_dispatch`: a role de leitura só confia em `pull_request`
- Com o ruleset, nada mais entra na `main` do `solidarytech-iac` sem PR, documentação inclusive
- Custo: o ECR cobra por GB armazenado, e o lifecycle limita a 30 imagens por serviço

## O que esta decisão não resolve

- A ordem e o desenho das próximas stages (`infra`, `addons`, operação), e o destroy delas
- O que acontece quando o token do GitHub expira: o plan e o apply da `foundation` falham na leitura da variable

## Onde aprofundar

O [README do `solidarytech-iac`](https://github.com/fiap-hackathon-dclt/solidarytech-iac) e a [documentação do `terraform-plan`](https://github.com/fiap-hackathon-dclt/reusable-workflows/tree/main/docs/terraform-plan).
