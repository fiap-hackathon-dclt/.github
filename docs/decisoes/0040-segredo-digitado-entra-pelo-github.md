# 0040 — Segredo que uma pessoa digita entra pelo GitHub, e a esteira grava na AWS

**Status:** aceita, exceto em qual workflow grava a conta do Datadog, superada pela [0041](0041-workflow-proprio-para-a-observabilidade.md) · **Domínio:** Segurança · CI/CD · IaC · **Data:** 04/12/2026 · **Fase:** 5 · **Validação:** parcial em 04/12. O job `secrets` do `IaC — Foundation` leu os secrets do environment e gravou o token e a senha do Argo CD no SSM (versão 3 dos dois parâmetros); a `foundation` e a `addons` aplicaram em seguida, lendo deles. Com a key do Datadog ainda não cadastrada, o job avisou "sem key no GitHub, mantido como está" e terminou verde. Cadastrada, a key foi validada no site e gravada junto com ele. O repositório não tem nenhum secret: estão todos no environment. Falta: rodar a seção do bootstrap que garante o environment e entrar no Grafana com a senha gravada pela esteira

> **04/12/2026, superada em parte pela [0041](0041-workflow-proprio-para-a-observabilidade.md).**
> - **O que caiu:** o job `datadog` no `IaC — Foundation`. A conta do Datadog passa a ser gravada pelo job `secrets` do `IaC — Observability`, um workflow próprio para as ferramentas de observabilidade.
> - **O que continua valendo:** a regra pela origem do valor; o environment `production` como lugar único de digitar; o job `secrets` do `IaC — Foundation` com o token e a senha do Argo CD; secret vazio não apaga nada; a validação da key no site.

## Contexto

A [0025](0025-variables-pelo-terraform-segredos-na-aws.md) decidiu que o GitHub não guarda segredo nenhum: os segredos ficam na AWS. Para os que uma pessoa precisa digitar, o caminho virou o bootstrap ([0024](0024-bootstrap-em-bash.md)): `GITHUB_TERRAFORM_TOKEN=... ./bootstrap.sh` e `ARGOCD_ADMIN_PASSWORD=... ./bootstrap.sh` ([0031](0031-stage-addons.md)).

A API key do Datadog trouxe um caso novo. A conta é um trial de 14 dias, e a key troca junto com ela. O primeiro desenho foi mais um script, rodado na máquina de quem administra. O usuário recusou o caminho, porque a cada caso parecido surgiria mais um script.

A pesquisa mostrou que o problema é o clássico "secret zero": a primeira credencial sempre vem de fora. Com o External Secrets, o padrão é semear o valor no cofre fora do Git, por uma pessoa ou por uma esteira.

## Decisão

A regra é pela origem do valor:

| Origem do valor | Regra | Casos |
|---|---|---|
| A máquina gera | O Terraform gera e guarda na AWS. Ninguém digita | Senhas do RDS |
| **Uma pessoa digita**, copiando de outro sistema ou escolhendo | **Secret do environment `production` do `solidarytech-iac` → um job da esteira grava na AWS → quem consome lê da AWS** | Token do Terraform, senha do Argo CD, API key do Datadog; depois, a APP key do Datadog e a senha do Grafana |
| Exige admin do GitHub para registrar | Bootstrap | Deploy key do gitops |

- **Tudo agora:** o token do Terraform e a senha do Argo CD saem do bootstrap, e a API key do Datadog já nasce na regra
- **Secrets de environment, não de repositório:** só o job que declara o `production` os lê, e o environment só aceita a `main` ([0039](0039-environment-production-sem-aprovacao.md))
- **Quem consome não muda:** a `foundation` continua lendo o token no SSM, e a `addons`, a senha do Argo CD. Muda só quem escreve
- **Onde roda:** o `IaC — Foundation` ganha o botão (`workflow_dispatch`) e dois jobs. O `secrets` grava no SSM o token e a senha do Argo CD, antes do Terraform da `foundation`. O `datadog` é independente, para o Datadog fora do ar não travar o apply
- **Secret vazio não apaga nada:** o job avisa e mantém o valor atual
- **A esteira cria os parâmetros e o segredo do Datadog** pela AWS CLI, com as tags obrigatórias, fora do Terraform, como os parâmetros do bootstrap sempre foram
- **A key do Datadog é validada no site antes de ser gravada**, e key e site vão juntos no mesmo segredo, `solidarytech/datadog/account`, com a chave gerenciada da AWS
- **O bootstrap passa a garantir o environment `production`**, com a regra de branch da `main` e sem aprovação

## Alternativas descartadas

**Um script local por segredo.** Mantinha a 0025 intacta, mas espalha ferramentas para lembrar e depende da máquina de quem administra.

**O valor passando pelo Terraform, como no ToggleMaster.** Com um `TF_VAR` vindo de secret do GitHub, a key ficaria no state. Com os campos só de escrita (`secret_string_wo`), o Terraform não percebe a troca sozinho, e o plan dos PRs passaria a precisar do secret.

**Colar o valor no console da AWS.** Sem script, mas é configuração manual fora do código, sem validação.

**SOPS ou Sealed Secrets.** O SOPS exige plugin no Argo CD, e o Sealed Secrets prende a chave ao cluster, que é destruído toda noite.

## Consequências

- O GitHub passa a guardar os segredos que uma pessoa digita. Os gerados na AWS continuam só na AWS
- Um lugar só para digitar: a tela de secrets do environment `production`
- O bootstrap encolhe para o que precisa existir antes do Terraform, mais a deploy key
- O valor existe em dois lugares: no GitHub, que é a origem, e na AWS, que é cópia gravada pela esteira. A troca é feita num lugar só

## O que esta decisão não resolve

- A data de expiração do token do Terraform, que continua sem aviso
- O reinício do Collector quando a conta do Datadog muda, e o Datadog ligado e desligado sem conta: decisões da etapa 1 da observabilidade

## Onde aprofundar

O "secret zero" e o External Secrets com Argo CD: [Codefresh](https://codefresh.io/blog/aws-external-secret-operator-argocd). A [0021 do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0021-api-key-do-datadog-por-tf-vars.md), sobre a key do Datadog por `tf-vars`.
