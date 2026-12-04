# 0025 — Variables do GitHub pelo Terraform, segredos na AWS

**Status:** aceita, exceto nos segredos que uma pessoa digita, superada pela [0040](0040-segredo-digitado-entra-pelo-github.md) · **Domínio:** CI/CD · Segurança · **Validação:** não validada · **Data:** 30/11/2026 · **Fase:** 5

> **04/12/2026, superada em parte pela [0040](0040-segredo-digitado-entra-pelo-github.md).**
> - **O que caiu:** "o GitHub guarda zero segredos" e o token do provider gravado pelo bootstrap. Os segredos que uma pessoa digita (o token do Terraform, a senha do Argo CD, as keys do Datadog) entram como secrets do environment `production`, e a esteira os grava na AWS.
> - **O que continua valendo:** os identificadores como variables gravadas pelo Terraform; os segredos gerados na AWS ficam só na AWS; o token com só *Variables: Read and write*; quem consome lê da AWS, depois do OIDC.

## Contexto

No ToggleMaster, os valores que as esteiras usavam, como ARNs de roles e tokens, eram cadastrados à mão como secrets no GitHub.

Esses valores são de dois tipos:
- **Identificadores**, como ARN de role, nome de bucket, região e URL do ECR. Não são segredo: um ARN sozinho não dá acesso a nada, a trust policy é quem protege
- **Segredos**, como o token que o CD usa para escrever no repositório GitOps

O provider `github` do Terraform gerencia variables (`github_actions_variable`) e secrets (`github_actions_secret`). O valor de um secret, porém, fica em texto claro no state do Terraform.

## Decisão

- **Identificadores:** são gravados como *variables* do GitHub pelo provider `github`, na stage Terraform que cria o recurso. A role de CI nasce, e o ARN dela chega sozinho ao repositório dos serviços
- **Segredos:** não são copiados para o GitHub. Ficam no **SSM Parameter Store** (`SecureString`, nível padrão), e a esteira os busca na hora, depois de assumir a role por OIDC. O Secrets Manager fica para os segredos da aplicação que pedem rotação, como as senhas de banco
- **Credencial do provider:** um *fine-grained personal access token* com **só** a permissão *Variables: Read and write*, guardado no SSM pelo script de bootstrap ([0024](0024-bootstrap-em-bash.md)) e lido pelo Terraform
- **Environments do GitHub:** criados com o login de quem administra os repositórios, e não pelo token. Criar um environment exige a permissão *Administration*

## Alternativas descartadas

**Cadastrar à mão, como no ToggleMaster.** É configuração fora do código, que se perde e diverge.

**Gravar os segredos como secrets do GitHub pelo Terraform.** O valor ficaria em texto claro no state, e cada segredo existiria em dois lugares, com troca em dois lugares.

**Secrets Manager para os segredos da esteira.** Custa US$ 0,40 por segredo por mês, para segredos que não precisam de rotação automática.

**GitHub App como credencial do provider.** Não expira e é mais seguro, mas a configuração não cabe no prazo do hackathon.

**Token com *Administration* para o Terraform gerenciar os environments.** É a permissão mais poderosa do repositório, dada a uma credencial guardada fora do GitHub.

## Consequências

- O GitHub guarda zero segredos: só variables
- A expiração do token vira item de operação. Quando ele vence, o `plan` das stages com o provider `github` quebra
- Essas stages passam a depender da API do GitHub para rodar
- Os workflows reutilizáveis recebem o ARN da role como *secret input*. Os callers podem passar uma variable nele; trocar para *input* é uma mudança à parte

## O que esta decisão não resolve

- Os nomes e a hierarquia dos parâmetros no SSM
- O passo dos workflows reutilizáveis que busca um segredo no SSM

  > **03/12/2026:** decidido na [0035](0035-cd-automatico-com-deploy-key-no-ssm.md): o `cd.yml` v3.0.0 assume a role de CI e lê a deploy key do gitops no SSM.
- O monitoramento da data de expiração do token

## Onde aprofundar

A [0024](0024-bootstrap-em-bash.md), sobre o bootstrap que guarda o token.
