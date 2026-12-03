# 0019 — A role de plan não consegue o token do ECR público, mesmo com a permissão

**Onde:** `solidarytech-iac`, stage `infra` (`infra/iam.tf`) · **Data:** 03/12/2026 · **Fase:** 5

## Sintoma

Com o ambiente de pé, o plan da `addons` no [PR #7](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/7) falhou no login do provider `helm` no ECR público:

```
Error: getting ECR Public authorization token: ... AccessDeniedException:
User: arn:aws:sts::...:assumed-role/solidarytech-iac-plan/GitHubActions is not authorized to perform:
sts:GetServiceBearerToken on resource: * because no identity-based policy allows the sts:GetServiceBearerToken action
```

O PR #6 tinha dado essa permissão à role de plan, e o apply dele já tinha rodado. No mesmo minuto, o apply, com a outra role, passou.

## Investigação

- A permissão está na role, na policy `le-segredos-da-infra`:

  ```json
  { "Sid": "TokenDoEcrPublico", "Action": "sts:GetServiceBearerToken", "Resource": "*",
    "Condition": { "StringEquals": { "sts:AWSServiceName": "ecr-public.amazonaws.com" } } }
  ```

- **No simulador do IAM**, a chamada é permitida quando o contexto traz `sts:AWSServiceName = ecr-public.amazonaws.com`, e negada sem ele.
- **As policies gerenciadas da AWS** para o ECR público (`AmazonElasticContainerRegistryPublicReadOnly` e `...PowerUser`) dão o `sts:GetServiceBearerToken` **sem condição**.
- **Teste isolado** com uma role temporária, apagada depois. A role foi assumida, e o token foi pedido com `aws ecr-public get-authorization-token`:

  | Policy | Resultado |
  |---|---|
  | Com a condição | `AccessDeniedException`, igual à esteira (três tentativas, já com a policy propagada) |
  | Sem a condição | token emitido |

- **No ToggleMaster, o problema não existia.** O pull autenticado veio do [desafio 04 de lá](https://github.com/fiap-tech-challenge-devops/togglemaster-iac/blob/main/docs/desafios/04-ecr-publico-anonimo.md): o pull anônimo levava `429 toomanyrequests: Data limit exceeded` nos runners. Mas lá uma role só, com `AdministratorAccess`, rodava o plan, o apply e o destroy. Aqui, a role de plan é só leitura ([0024](../decisoes/0024-bootstrap-em-bash.md)), e a permissão precisa ser dada à parte.

## Causa

O ECR público não chama o `GetServiceBearerToken` com `sts:AWSServiceName = ecr-public.amazonaws.com` no contexto, e a condição nunca é satisfeita. A condição foi escrita sem teste contra a chamada real.

Ninguém percebeu no PR #6 porque o plan da `addons` dele rodou antes de a role ganhar a permissão, e falhou pelo motivo esperado.

## Solução

A condição sai, e o statement `TokenDoEcrPublico` fica igual ao das policies gerenciadas da AWS: `sts:GetServiceBearerToken` em `*`, sem condição.

- **O que isso libera a mais:** o token de serviço sozinho não dá acesso a nada; cada serviço que o aceita cobra a própria permissão. Além do ECR público, a documentação do IAM cita o CodeArtifact, que a `ReadOnlyAccess` já deixa ler, e a conta não tem nenhum domínio do CodeArtifact (conferido em 03/12).
- **Descartadas:**
  - **anexar a `AmazonElasticContainerRegistryPublicReadOnly`:** o mesmo efeito, com um recurso a mais;
  - **voltar ao pull anônimo:** foi o que quebrou o ToggleMaster.

> **03/12/2026, conferido depois do apply** ([PR #8](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/8), `0 added, 1 changed, 0 destroyed`): com o plan do PR rodado de novo, a `addons` saiu com `No changes` pela role de plan.

## Como verificar

Com o ambiente de pé, o plan da `addons` num PR sai com o resultado do Terraform, e não com o erro do token.
