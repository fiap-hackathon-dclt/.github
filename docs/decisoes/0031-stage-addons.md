# 0031 — A stage `addons`: a base da plataforma por Terraform, o resto pelo Argo CD

**Status:** aceita, exceto em quem grava a senha do Argo CD, superada pela [0040](0040-segredo-digitado-entra-pelo-github.md), e no acesso só por túnel, superado pela [0051](0051-exposicao-com-dominio-e-allowlist.md) · **Domínio:** IaC · GitOps · Segurança · FinOps · **Data:** 02/12/2026 · **Fase:** 5 · **Validação:** validada em 03/12: apply com 9 recursos; `ClusterSecretStore` válido; Karpenter sem `AccessDenied`; um pod de teste fez o Karpenter subir uma `t3a.micro` spot em 45 s, com as 3 tags, e a consolidação removeu o nó 130 s depois de o pod ser apagado; a *root application* com o erro esperado, sem `applications/`; o apply seguinte e o plan pela role de plan sem mudanças, com o hash da senha estável (este, depois do [desafio 0019](../desafios/0019-condicao-do-token-do-ecr-publico.md)); login no Argo CD com a senha fixa, pelo `kubectl port-forward`

> **14/12/2026, superada em parte pela [0051](0051-exposicao-com-dominio-e-allowlist.md).** Caiu: o acesso ao Argo CD só por `kubectl port-forward`; ele passa a ter endereço próprio, atrás do ALB, com acesso só por IP liberado. Continua valendo: a senha fixa do `admin` no SSM e o resto da stage.

> **04/12/2026, superada em parte pela [0040](0040-segredo-digitado-entra-pelo-github.md).**
> - **O que caiu:** a senha do Argo CD gravada pelo bootstrap, e o descarte do "secret do GitHub". A senha é cadastrada no environment `production`, e o `IaC — Foundation` a grava no mesmo parâmetro do SSM.
> - **O que continua valendo:** a senha fixa no SSM, lida pela `addons`; o hash bcrypt guardado num `terraform_data`; o acesso só por túnel; todo o resto desta ADR.

## Contexto

Com a `infra` aplicada, o cluster existia sem nada dentro além dos add-ons do EKS. Os serviços precisam de alguns componentes no cluster:
- o **Argo CD**, para o deploy pelo GitOps ([0001](0001-servicos-juntos-plataforma-separada.md));
- o **External Secrets**, para as senhas no Secrets Manager;
- o **KEDA**, para o importador do DefectDojo ([0020](0020-keda-na-plataforma.md));
- o **Karpenter**, para escalar além do node group fixo.

O ToggleMaster instalava essa base por Terraform, com versões de agosto. Medido em 02/12, as versões atuais estavam várias majors à frente: o Argo CD de 7.7 para 10.20, o External Secrets de 0.10 para 2.15 e o Karpenter de 1.3 para 1.15. O EKS 1.37 exige o Karpenter 1.15.

Três achados no levantamento mudaram o desenho:
- **A policy do controller do Karpenter** no módulo era da 1.3, com 5 permissões a menos ([desafio 0017](../desafios/0017-policy-do-karpenter-da-era-1-3.md)).
- **O `EC2NodeClass` do ToggleMaster** procurava o security group pela tag `karpenter.sh/discovery`, que o EKS não põe no security group do cluster.
- **O `ClusterSecretStore`** estava na API `v1beta1`, que o External Secrets 2.x só serve com uma opção insegura ligada.

## Decisão

| Bloco | O que fica |
|---|---|
| **Como instalar** | Terraform (`helm_release`) para a base, que precisa dos ARNs e nomes que a `infra` exporta no SSM e tem de existir antes de o Argo CD sincronizar. O resto entra pelo Argo CD |
| **Componentes** | Argo CD com a *root application* (app of apps) em `applications/` do `solidarytech-gitops`; metrics-server; External Secrets com `ClusterSecretStore` na API `v1`; KEDA; Karpenter com `NodePool` e `EC2NodeClass` |
| **Versões** | As estáveis mais novas: Argo CD 10.20.4, argocd-apps 2.0.10, External Secrets 2.15.0, KEDA 2.21.1, metrics-server 3.14.0, Karpenter 1.15.3 |
| **Argo CD** | Acesso só por `kubectl port-forward`. **Senha fixa** do `admin` no SSM (`/solidarytech/argocd/admin-password`, `SecureString` com a chave do state), fora de qualquer stage destruída. O hash bcrypt fica guardado num `terraform_data`, para não mudar a cada plan |
| **Karpenter** | Controller no node group fixo. `NodePool` **só spot**, famílias t/m/c, até **16 vCPU** somados, com consolidação. `EC2NodeClass` achando o security group por `aws:eks:cluster-name`, com as 3 tags obrigatórias nos nós |
| **Biblioteca** | A policy do `eks-karpenter` igual à oficial da 1.15.3 (`v1.2.0`) |
| **Esteira** | A `addons` no `iac-apply.yml` com `needs: infra`, e no `iac-destroy.yml` antes da `infra`, levando o `eks-cleanup`, depois de um job que confere se o cluster existe. No plan, `required: false` |
| **Role de plan** | Uma *access entry* com a `AmazonEKSAdminViewPolicy` (leitura, com Secrets, onde o Helm guarda o estado dos releases) e o `sts:GetServiceBearerToken` para o ECR público |

## Alternativas descartadas

**Tudo pelo Argo CD, inclusive a base.** O Argo CD não instala a si mesmo, e os componentes da base precisam de valores da `infra` antes de existir qualquer GitOps.

**AWS Load Balancer Controller, cert-manager e a stack do Prometheus.** Nada é exposto e não há domínio ([0029](0029-stage-infra.md), R6). A observabilidade é frente própria.

**Senha gerada pelo chart**, no `argocd-initial-admin-secret`. Mudaria a cada subida do ambiente, que é recriado todo dia.

**A senha no Secrets Manager.** Quem lê é o Terraform, e não um pod, e ela não gira. Pela [0025](0025-variables-pelo-terraform-segredos-na-aws.md), vai para o SSM, sem custo.

**A senha como hash no código, ou num secret do GitHub** (como no ToggleMaster). O repositório é público, e a 0025 põe os segredos na AWS.

**Spot e on-demand no Karpenter.** A base on-demand já é o node group fixo; o Karpenter só cobre o pico.

**Teto de 32 vCPU**, como no ToggleMaster. 16 bastam para o laboratório, e o teto é o limite de custo.

## Consequências

- **Custo próprio zero** enquanto tudo couber no node group fixo. Os nós spot do Karpenter têm teto de 16 vCPU, no máximo cerca de US$ 0,67/h on-demand pelo preço da t3.large; em spot, menos
- **Sem capacidade spot**, os pods extras ficam pendentes. A plataforma continua no node group fixo
- **A *root application* aponta para uma pasta que ainda não existe** no `solidarytech-gitops`. Ela fica com erro até a frente de GitOps criar `applications/`
- **O plan da `addons` só funciona com o ambiente de pé.** Nos PRs com o ambiente derrubado, ele marca ⚠️ e não bloqueia
- **A role de plan lê os Secrets do cluster**, como já lia os segredos no state

## O que esta decisão não resolve

- **A observabilidade** (Datadog e APM) e o **DefectDojo**, que entram pelo Argo CD
- **O Job que cria as tabelas** dos bancos
- **As `ExternalSecret` de cada serviço**, que ficam no GitOps
- **Fixar a AMI dos nós do Karpenter.** O `al2023@latest` troca de AMI sozinho, por *drift*

## Onde aprofundar

O [README do `solidarytech-iac`](https://github.com/fiap-hackathon-dclt/solidarytech-iac) e o [desafio 0017](../desafios/0017-policy-do-karpenter-da-era-1-3.md).
