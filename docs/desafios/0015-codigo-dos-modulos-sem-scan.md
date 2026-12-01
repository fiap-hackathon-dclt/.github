# 0015 — O código dos módulos não é escaneado em lugar nenhum

**Onde:** `terraform-aws-modules` e a esteira de IaC do `solidarytech-iac` · **Data:** 01/12/2026 · **Fase:** 5

## Sintoma

Ao planejar o bucket de relatórios da stage `infra`, a pergunta foi por que um bucket escrito na stage seria avaliado pelo Checkov, e um RDS vindo do módulo `rds` não.

## Investigação

- **No `solidarytech-iac`,** o `trivy.yaml` usa `exclude-downloaded-modules: true`, e o Checkov roda sem baixar módulos externos. Os dois só avaliam o que está escrito no repositório, nunca o que há dentro dos módulos chamados.
- **O `terraform-aws-modules` não tem `.github/workflows`.** Nenhum scanner roda sobre o código dos módulos.
- **A justificativa no `trivy.yaml`** ("achado em módulo baixado se corrige no `terraform-aws-modules`") pressupõe uma esteira de scan na biblioteca. Ela veio do ToggleMaster e não existe aqui.

Hoje passam sem avaliação de segurança: o ECR, o EKS, o RDS, a VPC e tudo o mais que vem por módulo.

## Causa

A exclusão dos módulos baixados foi copiada com a premissa de que a biblioteca se escaneia sozinha. A biblioteca foi copiada sem esteira.

## Solução

**Decidido em 01/12/2026:** escanear os módulos onde eles são usados, e não na biblioteca. Entra no PR da stage `infra`, com duas mudanças no `solidarytech-iac`:
- o `trivy.yaml` deixa de ter `exclude-downloaded-modules`;
- o `.checkov.yaml` passa a ter `download-external-modules`.

Medido antes de decidir:

| Escaneando... | Achados HIGH ou CRITICAL |
|---|---|
| A biblioteca direto, com os valores padrão dos módulos | 32. Quase todos são escolhas de desenho: subnet pública com IP público para o NAT, endpoint público do EKS, saída liberada nos security groups |
| A `foundation`, com os nossos valores (só o módulo `ecr`) | 0 |

Uma esteira de scan na própria biblioteca foi descartada: ela avaliaria os módulos com os valores padrão, e não com o que de fato sobe para a AWS.

## Como verificar

No job `Security` de um PR do `solidarytech-iac`, o Trivy lista os arquivos dos módulos baixados entre os alvos escaneados.
