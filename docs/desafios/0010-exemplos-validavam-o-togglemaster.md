# 0010 — Os exemplos dos módulos validavam o código do ToggleMaster, não o nosso

**Onde:** `terraform-aws-modules` · **Data:** 30/11/2026 · **Fase:** 5

## Sintoma

Para decidir a versão do provider AWS, os doze exemplos dos módulos foram validados com o Terraform 1.17.2 e o provider 6.74.0. Todos deram `Success!`, com um aviso de valor obsoleto em dois módulos.

Depois de corrigir os dois módulos na cópia local, o aviso continuou idêntico, apontando para a linha antiga:

```
Warning: Deprecated value used
  on .terraform/modules/karpenter/eks-karpenter/main.tf line 13, in locals:
  13:   region = coalesce(var.region, data.aws_region.current.name)
```

## Investigação

O caminho `.terraform/modules/karpenter/...` mostra que o módulo foi **baixado**, não lido da pasta ao lado. Os exemplos referenciavam a biblioteca da organização do ToggleMaster, pela `main`:

```hcl
source = "github.com/fiap-tech-challenge-devops/terraform-aws-modules//eks-karpenter?ref=main"
```

Os doze exemplos faziam o mesmo. A primeira validação, portanto, testou o código da `main` do ToggleMaster, e uma correção feita aqui nunca apareceria no `validate`. Os READMEs dos módulos também mostravam o uso pela org antiga, quase sempre com `?ref=main`, contra a regra da própria biblioteca: "sempre por tag, nunca por `main`".

## Causa

A biblioteca foi copiada do ToggleMaster sem ajustar as referências internas. Lá, apontar para a própria `main` fazia algum sentido, porque o código era o mesmo repositório. Aqui, apontava para outro repositório.

## Solução

- **Exemplos:** caminho relativo, `../` para o próprio módulo e `../../<módulo>` para as dependências. O `validate` passa a testar o código local, inclusive o de um PR
- **READMEs:** o uso mostrado passa a ser `github.com/fiap-hackathon-dclt/terraform-aws-modules//<módulo>?ref=v1.0.0`

Com os exemplos lendo o código local, a validação foi refeita, e os dois avisos sumiram depois da troca de `.name` por `.region` ([ADR 0026](../decisoes/0026-provider-aws-6-e-modulos-v1.md)).

## Como verificar

```bash
cd eks-karpenter/example
terraform init -backend=false && terraform validate
cat .terraform/modules/modules.json   # "Source": "../", nada baixado do GitHub
```
