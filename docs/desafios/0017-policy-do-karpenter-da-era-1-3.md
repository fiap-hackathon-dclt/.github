# 0017 — A policy do Karpenter no módulo é da época da versão 1.3

**Onde:** `terraform-aws-modules`, módulo `eks-karpenter` · **Data:** 02/12/2026 · **Fase:** 5

## Sintoma

Ao planejar a stage `addons` com o Karpenter 1.15.3, exigido pelo EKS 1.37, a policy do controller no módulo foi comparada com a oficial da versão. Faltavam permissões.

## Investigação

A policy oficial está no `cloudformation.yaml` do guia de instalação, na tag `v1.15.3` do `aws/karpenter-provider-aws`. A do módulo está em `policies/karpenter_controller_iam_policy.json.tftpl`. As duas foram comparadas extraindo as ações, sem as chaves de condição:

| | Ações |
|---|---|
| Oficial 1.15.3 | 33 |
| Módulo `v1.1.0` | 28 |

Faltam no módulo:
- `ec2:DescribeCapacityReservations`
- `ec2:DescribeInstanceStatus`
- `ec2:DescribePlacementGroups`
- `ec2:RebootInstances`
- `iam:ListInstanceProfiles`

O `sqs:SendMessage` da oficial está na policy da fila de interrupção, que o módulo já tem em `interruption.tf`. O módulo tem a mais o `ec2:DescribeAvailabilityZones`.

## Causa

O módulo veio do ToggleMaster, que usava o Karpenter 1.3.3. As permissões que faltam são de recursos que entraram depois: reservas de capacidade, reparo de nós, *placement groups* e limpeza de *instance profiles*.

## Solução

A policy do módulo passou a ser igual à oficial da 1.15.3, na tag `v1.2.0` da biblioteca ([terraform-aws-modules#3](https://github.com/fiap-hackathon-dclt/terraform-aws-modules/pull/3)), como registrado na [0031](../decisoes/0031-stage-addons.md):
- entraram as 5 ações que faltavam; o `iam:ListInstanceProfiles` fica num statement próprio, com `Resource: "*"`, como na oficial;
- saiu o `ec2:DescribeAvailabilityZones`, que a oficial não tem.

> **03/12/2026, conferido depois do apply** ([PR #6](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/6)): nenhum `AccessDenied` nos logs do Karpenter; `EC2NodeClass` e `NodePool` `Ready`.

## Como verificar

Com o Karpenter instalado, os logs do controller não trazem `AccessDenied`:

```bash
kubectl logs -n kube-system deploy/karpenter | grep -i accessdenied
```
