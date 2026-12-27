# 0034 — Os serviços no cluster pelo GitOps: um chart base, um values por serviço

**Status:** aceita, exceto no acesso só por `ClusterIP`, superado pela [0051](0051-exposicao-com-dominio-e-allowlist.md) · **Domínio:** GitOps · Serviços · FinOps · Segurança · **Data:** 03/12/2026 · **Fase:** 5 · **Validação:** validada em 03/12: o primeiro sync começou cerca de 1 min depois do merge, com as 5 Applications `Synced` e `Healthy`; `ExternalSecret` `SecretSynced`; migrations `Complete` em 8 e 10 s, antes dos `Deployment`; uma doação de ponta a ponta, do `POST` ao total no DynamoDB, com as 3 roles IRSA em uso

> **14/12/2026, superada em parte pela [0051](0051-exposicao-com-dominio-e-allowlist.md).** Caiu: a G3, só `ClusterIP` com acesso por port-forward; o `donation`, o `ngo` e o `analytics` passam a ser expostos por um ALB, só para IPs liberados, e o Ingress volta ao chart base. Continua valendo: o resto, e o `volunteer` só como `ClusterIP`.

> **27/12/2026, o KEDA entra no chart base ([PR #39](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/39)).** O `aiops-service` ([0100](0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md)) roda como Job, e não como `Deployment`. O chart ganhou dois templates, o `ScaledJob` e a leitura da API do Kubernetes, desligados por padrão, e uma chave no `Deployment` e no `Service`.
>
> **Um chart só para ele foi descartado.** O usuário preferiu mais um template no molde, como já é com as outras peças. O receio era mexer no que está em produção, e a comparação o afastou: os quatro serviços geram os mesmos objetos de antes. Um chart próprio repetiria cerca de 60 linhas.

## Contexto

A stage `addons` ([0031](0031-stage-addons.md)) deixou o Argo CD com a *root application* apontando para `applications/` do `solidarytech-gitops`, pasta que ainda não existia. O CD do `reusable-workflows` (`cd.yml`), copiado do ToggleMaster, grava a tag nova em `apps/<serviço>/values-prod.yaml`, e nenhum CI o chama ainda.

Os quatro serviços já tinham imagem no ECR, e a `infra` já entregava o namespace `solidarytech` (preso à trust das roles IRSA), uma role por serviço, os segredos `solidarytech/rds/{ngo,donation}` com a `DATABASE_URL`, a fila e as tabelas.

Esta é a primeira de quatro etapas da frente de GitOps: serviços no cluster, CD automático, observabilidade e DefectDojo.

## Decisão

| # | Decisão |
|---|---|
| **G1** | Layout do ToggleMaster: `applications/`, `apps/<serviço>/values-prod.yaml` e um `charts/base` compartilhado |
| **G2** | O chart base copiado do ToggleMaster e enxugado. Ficam `Deployment`, `Service`, `ServiceAccount` com IRSA, `ConfigMap`, `ExternalSecret` na API `v1` e o `Job` de migration. Saem o Ingress, o `imagePullSecrets` (as roles dos nós já têm `AmazonEC2ContainerRegistryReadOnly`), o HPA, o KEDA e o OTel, que voltam com as frentes deles |
| **G3** | Só `ClusterIP`; acesso por `kubectl port-forward` |
| **G4** | As tabelas por um `Job` de migration, *hook* de sync do Argo CD, com `postgres:18.7-alpine` fixado por digest ([0007](0007-imagem-base-por-tag-e-digest.md)). O seed do `ngo-service` ganhou `ON CONFLICT (email) DO NOTHING`, porque o `Job` roda a cada sync |
| **G5** | O que não é segredo (URL da fila, tabelas, ARNs das roles) fixo no values: os nomes não mudam entre recriações do ambiente. Só a `DATABASE_URL` vem por `ExternalSecret` |
| **G6** | `donation-service` com 2 réplicas, o caminho crítico; os outros com 1. Requests e limits iniciais conservadores, sem autoscaling |
| **G7** | A primeira tag gravada à mão, com as imagens já publicadas. O CD automático é a etapa seguinte |
| **G8** | Sync automático, com `prune` e `selfHeal` |

Ordem do sync: segredo e configuração (onda 0) → migration (onda 1) → `Deployment` (onda 2).

## Alternativas descartadas

**Um chart por serviço.** Quatro charts quase iguais, e o `cd.yml` teria de mudar.

**Copiar o chart inteiro, com o que não é usado desligado.** Código morto para revisar a cada mudança.

**Expor por load balancer agora.** As APIs não têm autenticação, e o projeto não tem domínio. A exposição fica para uma etapa própria.

**As tabelas criadas pelo código dos serviços.** Muda o código entregue pelo curso.

**Ler a configuração do SSM pelo External Secrets.** Um segundo `ClusterSecretStore` e mais permissão para valores que não mudam.

**Autoscaling desde o início.** Sem métrica medida, os limites seriam chute.

## Consequências

- **O SQL das tabelas fica em dois lugares:** o `db/init.sql` de cada serviço, usado pelo `docker-compose`, e o values do GitOps. Uma mudança de esquema precisa ir aos dois
- **Os requests e limits são ponto de partida**, a ajustar por commit com o consumo medido (FinOps)
- **Até o CD automático, uma versão nova chega ao cluster por PR no `solidarytech-gitops`**

## O que esta decisão não resolve

- **Exposição e domínio.** Reaberto em 03/12 e adiado para uma etapa própria. Ficaram levantados o CloudFront com ALB interno (HTTPS sem domínio), o domínio no Route 53 (registro fora dos créditos) e a API sem autenticação, que lista nome e e-mail de voluntários
- **O CD automático:** o token do GitHub, a proteção da `main` do `solidarytech-gitops` e a validação dos manifestos no PR

  > **03/12/2026:** decidido na [0035](0035-cd-automatico-com-deploy-key-no-ssm.md): uma deploy key guardada no SSM, um ruleset com a deploy key como exceção e um workflow de validação no PR.
- **O `securityContext` dos pods** (`runAsNonRoot`, sem escalada de privilégio). As imagens já rodam sem root ([0005](0005-imagens-minimas-com-cache.md)), mas o pod não exige isso
- **O nome do finalizer das Applications**, que o Kubernetes 1.37 recomenda trocar por um com domínio e barra

## Onde aprofundar

O [README do `solidarytech-gitops`](https://github.com/fiap-hackathon-dclt/solidarytech-gitops) e os desafios 03, 05 e 06 do [`togglemaster-gitops`](https://github.com/fiap-tech-challenge-devops/togglemaster-gitops/tree/main/docs/desafios).
