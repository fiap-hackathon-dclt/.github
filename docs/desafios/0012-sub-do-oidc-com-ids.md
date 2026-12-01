# 0012 — A role de plan não é assumida: a `sub` do token OIDC traz os IDs do repositório

**Onde:** `solidarytech-iac`, bootstrap e `foundation` · **Data:** 01/12/2026 · **Fase:** 5

## Sintoma

O primeiro plan do [PR #2](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/2) passou no Validate e no Security e parou na autenticação, depois de 12 tentativas:

```
Retry AssumeRole: attempt 12 of 12 failed: Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity.
##[error]Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity
```

## Investigação

O ARN da variable `AWS_IAC_PLAN_ROLE_ARN` estava certo. A organização não tem template customizado de `sub`:

```
gh api orgs/fiap-hackathon-dclt/actions/oidc/customization/sub
→ 404 No Actions OIDC custom sub claim template found
```

Foi essa consulta que sustentou, na [ADR 0024](../decisoes/0024-bootstrap-em-bash.md), a `sub` só com nomes. A configuração do repositório mostra outra coisa:

```
gh api repos/fiap-hackathon-dclt/solidarytech-iac/actions/oidc/customization/sub
→ {"use_default":true,"use_immutable_subject":true,
   "sub_claim_prefix":"repo:fiap-hackathon-dclt@360785148/solidarytech-iac@1470589511"}
```

Os quatro repositórios da org estão com `use_immutable_subject: true`. A trust das roles na AWS espera `repo:fiap-hackathon-dclt/solidarytech-iac:pull_request`, e o token chega com `repo:fiap-hackathon-dclt@360785148/solidarytech-iac@1470589511:pull_request`.

## Causa

Duas configurações diferentes mudam a `sub`, e só uma foi conferida:
- **o template customizado**, que escolhe quais claims entram;
- **o *subject* imutável**, que acrescenta o ID numérico da org e do repositório aos nomes.

O ID não muda se o repositório for renomeado, e um repositório recriado com o mesmo nome ganha ID novo. Uma trust só com nomes, portanto, nunca casa com esses tokens.

É provavelmente o motivo dos curingas da role de CI do ToggleMaster (`repo:${org}*/${serviço}*`), que a ADR 0024 atribuiu a um template customizado.

A mesma falha atingiria a `iac-apply` e a role de CI dos microsserviços escrita no PR #2.

## Solução

A `sub` continua exata, agora com os IDs. Os dois lados tiram o prefixo da mesma fonte, a API do GitHub:

```bash
gh api repos/<org>/<repo>/actions/oidc/customization/sub --jq .sub_claim_prefix
```

- **`bootstrap.sh`:** lê o prefixo do `solidarytech-iac` na hora e monta a trust das duas roles com ele. Se não conseguir ler, para com erro, em vez de gravar uma trust que não casa.
- **`foundation/ci-role.tf`:** o prefixo do `solidarytech-microservices` fica numa variável com default. Ter o número no código não é problema, porque ele não muda para aquele repositório. Uma validação recusa o formato só com nomes e o prefixo de outro repositório.

Foram descartados:
- **curinga no lugar do ID** (`@*`): aceitaria um repositório recriado com o mesmo nome, que é o que o ID existe para barrar;
- **desligar o formato com IDs**: abriria mão da proteção, e a documentação o trata como adesão para repositórios antigos.

Fonte: [Immutable subject claims for GitHub Actions OIDC tokens](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/).

## Como verificar

O job `iac / Plan (foundation)` passa da etapa `Autenticar na AWS (OIDC)`, e a trust de cada role mostra a `sub` com `@<id>`:

```bash
aws iam get-role --role-name solidarytech-iac-plan \
  --query 'Role.AssumeRolePolicyDocument.Statement[0].Condition'
```
