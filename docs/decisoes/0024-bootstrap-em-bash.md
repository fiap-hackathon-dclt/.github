# 0024 — O bootstrap é um script bash local, só com o que vem antes do Terraform

**Status:** aceita, exceto no token do GitHub, superada pela [0040](0040-segredo-digitado-entra-pelo-github.md) · **Domínio:** IaC · Segurança · **Data:** 30/11/2026 · **Fase:** 5

> **04/12/2026, superada em parte pela [0040](0040-segredo-digitado-entra-pelo-github.md).**
> - **O que caiu:** o bootstrap gravar o token do GitHub no SSM (`GITHUB_TERRAFORM_TOKEN=... ./bootstrap.sh`). O token é cadastrado no environment `production`, e o `IaC — Foundation` o grava no mesmo parâmetro.
> - **O que continua valendo:** o script bash local e idempotente com o backend, a chave KMS, o OIDC e as duas roles; a leitura do token pela role de plan.

## Contexto

O Terraform não consegue criar o bucket que guarda o próprio state, nem a role que a esteira assume para rodá-lo.

No ToggleMaster, o `bootstrap` era uma stage Terraform aplicada uma vez. O README de lá dizia que o state dela migrava para o bucket, mas a stage não tem bloco de backend, então o state ficava local. O provedor OIDC do GitHub e a role da esteira de IaC foram criados à mão. Uma esteira que rodaria uma única vez também foi tentada.

O enunciado desta fase proíbe recurso criado no console. Na conta, o provedor OIDC já existe e é compartilhado com outros projetos. A organização nova do GitHub não usa template customizado de `sub`. Os repositórios dela, criados depois de 15/07/2026, recebem a `sub` com os IDs da org e do repositório ([desafio 0012](../desafios/0012-sub-do-oidc-com-ids.md)).

## Decisão

Um script bash, `solidarytech-iac/bootstrap/bootstrap.sh`, rodado localmente por quem administra a conta. Ele usa AWS CLI e `gh`, é idempotente e cria **só o essencial** para o Terraform rodar pelo GitHub Actions:

| Recurso | Configuração |
|---|---|
| Chave KMS do state | Alias fixo, rotação ligada |
| Bucket do state | Versionado, KMS com bucket key, acesso público bloqueado, **só TLS**, versões antigas expiram em 90 dias, lock nativo do Terraform |
| Provedor OIDC | Conferido; criado só se a conta não tiver |
| `solidarytech-iac-plan` | `ReadOnlyAccess`, mais leitura do state, gravação só do `.tflock` e leitura do token. Assumível apenas em `pull_request` |
| `solidarytech-iac-apply` | `AdministratorAccess`. Assumível apenas em push na `main` e no environment `production` |
| Token do GitHub no SSM | Só quando informado, criptografado com a chave do state |
| Variables no `solidarytech-iac` | Região, bucket, chave e os ARNs das duas roles |

A condição `sub` das roles é exata (`repo:fiap-hackathon-dclt@<id>/solidarytech-iac@<id>:pull_request`), sem curinga. O script lê o prefixo com os IDs pela API do GitHub. Todos os recursos levam as tags obrigatórias. No fim, o script imprime o que existe e os próximos passos, com os valores preenchidos.

ECR, role de CI dos microsserviços e bucket de relatórios ficam no Terraform.

## Alternativas descartadas

**Stage Terraform aplicada localmente.** Converge e passa pelo Checkov, mas exige rodar com state local e migrar depois, o passo que o ToggleMaster acabou não fazendo, para algo que roda uma vez.

**Uma esteira para o bootstrap.** Roda uma única vez, e não consegue criar a role que ela mesma assume.

**Bash para tudo, inclusive ECR e role de CI.** Deixaria fora do Terraform recursos que ele consegue criar, contra o "tudo em Terraform" do enunciado.

**Uma role de IaC só, com admin, como no ToggleMaster.** Daria poder de admin a qualquer pull request.

**Criptografia SSE-S3.** É gratuita, mas sem uma chave própria, qualquer leitura no bucket bastaria para ler o state, que vai guardar senhas.

**`sub` com curingas, como no ToggleMaster.** Lá eles provavelmente cobriam os IDs que o GitHub acrescenta à `sub`. Aqui o script lê os IDs exatos, e o curinga seria só uma abertura desnecessária.

## Consequências

- O Checkov não analisa o bucket nem as roles, que não estão no Terraform. Por isso a política que exige TLS foi escrita explicitamente
- Rodar de novo corrige drift: só a criação é condicional, e as configurações são reaplicadas
- A trust da `iac-apply` já aceita o environment `production`. Um job com `environment:` muda a `sub` do token, e sem isso o `destroy` com aprovação não assumiria a role
- Custo de cerca de US$ 1 por mês, da chave KMS
- Não há script de remoção. Os comandos estão no README do bootstrap
- No Git Bash, o script exporta `MSYS_NO_PATHCONV=1`. Sem isso, o nome do parâmetro SSM chegava ao `aws.exe` como `C:/Program Files/Git/...`

## O que esta decisão não resolve

- A região do DR. Rodar o script com outra `AWS_REGION` criaria um bucket e uma chave naquela região, mas **reescreveria a política inline da `iac-plan` apontando para o bucket novo**, porque IAM é global. Antes de um segundo bootstrap, a política precisa passar a cobrir os dois buckets
- A rotação do token do GitHub e o aviso da expiração
- A criação do environment `production`, que fica para a adaptação da esteira

## Onde aprofundar

O [README do bootstrap](https://github.com/fiap-hackathon-dclt/solidarytech-iac/tree/main/bootstrap) e a [0025](0025-variables-pelo-terraform-segredos-na-aws.md), sobre as variables e os segredos.
