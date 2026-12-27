# 0050 — O plan não sabia se criava a policy da fila, porque ela citava um tópico que ainda não existia

**Onde:** `solidarytech-iac`, em `infra/aiops.tf` ([ADR 0100](../decisoes/0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md)) · **Data:** 27/12/2026 · **Fase:** 5

## Sintoma

No [PR #44](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/44), o plan do `infra` falhou. Os outros dez checks passaram, incluindo o `Validate (infra)`:

```
Error: Invalid count argument

  on .terraform/modules/sqs_aiops/sqs/main.tf line 55, in resource "aws_sqs_queue_policy" "main":
  55:   count = var.policy != null ? 1 : 0

The "count" value depends on resource attributes that cannot be determined
until apply, so Terraform cannot predict how many instances will be created.
```

## Investigação

- **O módulo da fila só cria a policy se receber uma.** Essa conta é o `count`, e o Terraform precisa do resultado já no plan
- **A nossa policy citava o ARN do tópico SNS,** na condição que só deixa aquele tópico escrever na fila. Num tópico que ainda não existe, o ARN só aparece depois do apply
- **Um pedaço desconhecido deixa o texto inteiro desconhecido.** O Terraform não sabia nem se a policy era nula
- **A fila de relatórios usa o mesmo módulo e nunca falhou.** Em `infra/reports.tf`, o ARN do bucket é escrito pelo nome, e não lido do recurso

## Causa

O `count` do módulo dependia de um valor que só existe depois do apply. O `terraform validate` não acusa, porque confere o código sem calcular os valores.

## Solução

Escrever o ARN do tópico pelo nome, que já se conhece no plan:

```hcl
values = ["arn:aws:sns:${var.region}:${local.account_id}:${local.aiops_alerts}"]
```

O nome do tópico e o ARN saem da mesma variável local, e um não muda sem o outro.

**O que não foi feito:** mudar o módulo para receber um `create_policy = true` separado. Resolveria para todos, mas pede uma versão nova da biblioteca, e o ARN pelo nome já é o padrão do `reports.tf`.

## Como verificar

No PR, o check `iac / Plan (infra)` passa, e a `aws_sqs_queue_policy.main[0]` aparece entre os 14 recursos a criar.
