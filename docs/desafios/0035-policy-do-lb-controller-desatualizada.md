# 0035 — A policy do LB Controller herdada do ToggleMaster está desatualizada

**Onde:** `terraform-aws-modules` (`eks-aws-lb-controller`) · **Data:** 15/12/2026 · **Fase:** 5

## Sintoma

Na preparação do AWS Load Balancer Controller ([ADR 0051](../decisoes/0051-exposicao-com-dominio-e-allowlist.md), E3), a policy IAM do módulo `eks-aws-lb-controller`, copiado do ToggleMaster ([ADR 0002](../decisoes/0002-base-do-togglemaster-copiada-para-a-org.md)), foi comparada com a oficial da versão atual do controller, a v3.8.0, publicada em 14/12/2026:

```
ações no módulo: 71  |  na v3.8.0: 82
só na v3.8.0 (faltam no módulo):
  ec2:DescribeIpamPools                         elasticloadbalancing:DescribeListenerAttributes
  ec2:DescribeRouteTables                       elasticloadbalancing:ModifyCapacityReservation
  ec2:GetSecurityGroupsForVpc                   elasticloadbalancing:ModifyIpPools
  ec2:ValidateSecurityGroupQuotasForInterface   elasticloadbalancing:ModifyListenerAttributes
  elasticloadbalancing:DescribeCapacityReservation
  elasticloadbalancing:SetRulePriorities
  secretsmanager:CreateSecret  (só em segredos elasticloadbalancing-nlb*)
só no módulo: nenhuma
```

## Investigação

- A policy entrou no módulo em 24/11 (commit `5ad18fc`) e está nas tags v1.0.0 a v1.2.0. O README do módulo usa o chart 1.8.1 como exemplo: a policy é da versão que o ToggleMaster usava.
- O controller atual usa essas ações. Sem elas, as chamadas correspondentes voltariam `AccessDenied`, e o erro só apareceria no log do controller, nunca no plan.
- Nada foi implantado com a policy antiga: o controller ainda não existe no projeto.
- É o mesmo padrão do [desafio 0017](0017-policy-do-karpenter-da-era-1-3.md), com a policy do Karpenter.

## Causa

O módulo foi copiado com a policy da versão do ToggleMaster, e a policy do controller cresce a cada versão.

## Solução

A policy do módulo passou a ser igual à oficial da v3.8.0, na tag `v1.3.0` da biblioteca ([terraform-aws-modules#4](https://github.com/fiap-hackathon-dclt/terraform-aws-modules/pull/4)). O `infra` a consome desde o [solidarytech-iac#16](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/16). O arquivo voltou a ser cópia literal do oficial, inclusive na indentação, que tinha sido alterada.

> **15/12/2026, conferido depois do apply do `addons`** ([solidarytech-iac#17](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/17)): o controller ficou com 2/2 réplicas prontas e nenhum `AccessDenied` nos logs.

**Lição:** a policy de um controller é presa à versão dele. Atualizar o chart sem atualizar a policy quebra sem aviso no plan.

## Como verificar

As ações do arquivo `policies/aws_lbc_iam_policy.json` do módulo, comparadas com o `docs/install/iam_policy.json` da tag do controller em uso: nenhuma faltando.
