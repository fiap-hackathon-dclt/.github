# 0026 — Provider AWS 6, Terraform 1.17 e a biblioteca de módulos na v1.0.0

**Status:** aceita · **Domínio:** IaC · **Validação:** parcial · **Data:** 30/11/2026 · **Fase:** 5

## Contexto

Os módulos copiados do ToggleMaster declaram `aws >= 5.40`, sem teto. No ToggleMaster, as stages fixavam `~> 5.40`. Hoje as versões mais recentes são o Terraform 1.17.2, de 11/11/2026, e o provider AWS 6.74.0, de 23/11/2026.

A biblioteca não tinha nenhuma tag, e a [0002](0002-base-do-togglemaster-copiada-para-a-org.md) deixou a numeração em aberto. As stages consomem os módulos por tag.

Os exemplos dos módulos apontavam para a biblioteca do ToggleMaster, pela `main`, e por isso não validavam o código daqui ([desafio 0010](../desafios/0010-exemplos-validavam-o-togglemaster.md)).

## Decisão

- **Stages:** `required_version = "~> 1.17"` e `aws ~> 6.0`, com a versão exata fixada pelo `.terraform.lock.hcl`. A esteira roda o Terraform 1.17.2
- **Módulos:** todos validados com o provider 6. Dois usavam `data.aws_region.current.name`, obsoleto no 6, e passaram para `.region`, que só existe a partir dele. Por isso `eks-aws-lb-controller` e `eks-karpenter` exigem `aws >= 6.0`; os demais continuam em `>= 5.40`
- **Exemplos** por caminho relativo, para o `validate` testar o código local
- **Tag:** `v1.0.0`, uma por repositório, em versionamento semântico. É o mesmo esquema do `reusable-workflows` ([0021](0021-workflows-reutilizaveis-v1.md))

## Alternativas descartadas

**Ficar no provider 5, como o ToggleMaster.** É a versão já validada na linhagem, mas é a série anterior, e os doze módulos passam no 6 com duas trocas de atributo.

**Continuar a numeração do ToggleMaster (`v0.1.0`).** As adaptações começam aqui. É a mesma escolha feita para o `reusable-workflows`.

**Uma tag por módulo** (`ecr/v1.0.0`). Seria mais granular, mas exige uma tag a cada módulo alterado, para uma biblioteca que muda pouco e é consumida por um repositório só.

## Consequências

- O Terraform local da máquina de administração é o 1.14.4, que não atende `~> 1.17`. Para rodar uma stage localmente, é preciso atualizar (`choco upgrade terraform`) ou usar o container `hashicorp/terraform:1.17.2`
- `eks-aws-lb-controller` e `eks-karpenter` deixam de funcionar com o provider 5
- Os exemplos passam a validar o código de cada PR da biblioteca, não o de outro repositório

## O que esta decisão não resolve

- Uma esteira no `terraform-aws-modules` que rode o `validate` dos exemplos a cada PR. Hoje a validação é manual
- A validação completa, que só o `plan` e o `apply` das stages vão dar. Por isso a validação é parcial

## Onde aprofundar

O README do [`terraform-aws-modules`](https://github.com/fiap-hackathon-dclt/terraform-aws-modules), seção "Versionamento".
