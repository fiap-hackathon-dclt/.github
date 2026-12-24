# 0051 — Exposição: `solidarytech.vitaolabs.com.br`, um ALB compartilhado e acesso só por IP liberado

**Status:** aceita, exceto em E1, superado pela 0052, em E5 e E8, superados pela 0053, e no `volunteer` da E6, superado pela 0076 · **Domínio:** Segurança · GitOps · IaC · **Data:** 14/12/2026 · **Fase:** 5 · **Validação:** validada em 16/12. A E7 foi validada às 14:12 UTC. O Grafana e o Argo CD entraram no mesmo ALB, que agora tem cinco Ingress, e o external-dns gravou `grafana.` e `argocd.`. O listener 443 serve os três certificados por SNI. O Grafana redireciona para o login na URL pública, graças ao `root_url`, e o Argo CD responde na versão v3.6.4 em modo `insecure`. A porta 80 redireciona nos dois. O security group segue só com a prefix list, e o check-host deu timeout de seis servidores em cada host. Em 16/12, depois do destroy e do apply, o ALB nasceu com outro endereço, e os registros acompanharam, como a E4 previa. Em 15/12, a zona respondia pela delegação da Cloudflare e os 3 certificados estão `ISSUED` ([0052](0052-dns-do-dominio-na-cloudflare.md)). A E3, a E4 e a E6 foram validadas em 15/12, às 18:53 UTC. Os três Ingress, de `donation`, `ngo` e `analytics`, compartilham um ALB só, e o external-dns gravou `api.solidarytech.vitaolabs.com.br`. O HTTPS usa o certificado do ACM, e a porta 80 redireciona. As três rotas respondem 200, e os alvos estão `healthy` direto nos pods. O `/volunteers` dá 404. A E5 e a E8 foram superadas pela [0053](0053-allowlist-em-prefix-list-liberada-por-script.md)

> **24/12/2026 — superada em parte pela [0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md).** Caiu: na E6, o `volunteer` todo interno. O cadastro, `POST /volunteers`, passa a ser publicado. Continua valendo: a lista, que mostra nome e e-mail, só por dentro do cluster.

> **15/12/2026 — superada em parte pela [0053](0053-allowlist-em-prefix-list-liberada-por-script.md).** Caiu: a E5, com a lista de IPs no gitops, e a E8, com o workflow que gravaria a lista no gitops. O gitops e os logs do Actions são públicos, e os IPs da equipe ficariam expostos. A lista vai para uma prefix list da AWS, liberada por script e esvaziada a cada destroy. Continua valendo: o acesso só por IP liberado, aplicado no security group do ALB. Deixa de estar em aberto "Expirar IPs antigos da lista".

> **15/12/2026 — superada em parte pela [0052](0052-dns-do-dominio-na-cloudflare.md).** Caiu: na E1, a delegação por registros NS na Hostinger, que não aceita NS em subdomínio ([desafio 0034](../desafios/0034-hostinger-nao-delega-subdominio.md)), e a frase "o resto do domínio não é tocado": o DNS do domínio inteiro vai para a Cloudflare, que guarda os 4 NS. Continua valendo: a zona no Route 53, no `foundation`, e a E2 a E8.

## Contexto

A [0034](0034-gitops-servicos-no-cluster.md) deixou os serviços só como `ClusterIP`, e a [0031](0031-stage-addons.md), o Argo CD acessível só por túnel: sem domínio e sem autenticação nas APIs, nada era exposto. A exposição ficou adiada para uma etapa própria.

Três motivos a trazem agora. O DR ([0003](0003-dr-em-warm-standby-em-outra-regiao.md)) precisa de um ponto de entrada para trocar o tráfego de região por DNS. O tráfego sintético da frente de SRE deveria passar pelo mesmo caminho de um usuário. E o port-forward é o atrito diário de quem usa o Grafana e o Argo CD.

O usuário tem o domínio `vitaolabs.com.br`, registrado e com o DNS na Hostinger. A conta da AWS não tem zona no Route 53. O ToggleMaster expôs os serviços por um ALB compartilhado, com o AWS Load Balancer Controller, mas lá havia autenticação por API key. Aqui não há.

## Decisão

| # | Decisão |
|---|---|
| **E1** | **Uma zona no Route 53 só para `solidarytech.vitaolabs.com.br`, no stage `foundation`**, delegada por 4 registros NS criados à mão, uma vez, no DNS da Hostinger. O resto do domínio não é tocado |
| **E2** | **Certificado ACM curinga `*.solidarytech.vitaolabs.com.br`, validado por DNS, no `foundation`** |
| **E3** | **AWS Load Balancer Controller e um ALB compartilhado** (IngressGroup). O Ingress volta ao chart base |
| **E4** | **external-dns** cria os registros a partir dos Ingress, porque o endereço do ALB muda a cada apply |
| **E5** | **Acesso só por IP liberado**, no security group do ALB (`inbound-cidrs`), com a lista versionada no gitops |
| **E6** | **Expostos:** `donation` (`/donations`), `ngo` (`/ngos`) e `analytics` (`/totais`) em `api.solidarytech.vitaolabs.com.br`. O `volunteer` fica interno, por guardar nome e e-mail |
| **E7** | **O Grafana e o Argo CD também expostos, num segundo passo**, em `grafana.` e `argocd.solidarytech.vitaolabs.com.br`, no mesmo ALB e com a mesma lista. O Argo CD passa a rodar em modo `insecure` atrás do ALB, que termina o TLS |
| **E8** | **Liberar um IP é um workflow do GitHub**, disparado por um script local que descobre o IP público de quem o roda. O workflow valida o IP e grava a lista no gitops com a deploy key do CD ([0035](0035-cd-automatico-com-deploy-key-no-ssm.md)); o Argo CD aplica |

> 14/12/2026 — a E2 mudou antes de ser aplicada: em vez do curinga, **um certificado por host** (`api.`, `grafana.` e `argocd.`). O Checkov (CKV2_AWS_71) apontou que a chave de um curinga vale para todos os subdomínios, e um certificado por host deixa acrescentar um host sem recriar os que o ALB usa ([desafio 0033](../desafios/0033-checkov-reprova-zona-e-certificado.md)).

A ordem: a zona e o certificado; o controller, o external-dns e a API; a allowlist e o workflow; o Grafana e o Argo CD por último.

## Alternativas descartadas

**Não expor.** O failover de região do DR não teria tráfego para trocar, e o tráfego sintético não passaria pelo caminho de um usuário.

**CloudFront com ALB interno, sem domínio.** Dá HTTPS em `*.cloudfront.net`, mas o failover entre regiões ficaria sem a troca por DNS.

**Registrar um domínio novo.** O `vitaolabs.com.br` já existe; o subdomínio dá ao endereço o nome do projeto.

**Registro do ALB por Terraform.** O ALB nasce do controller a cada apply, fora do state; o registro ficaria desatualizado a cada ciclo.

**WAF para a allowlist.** Cobra por mês e por regra. Fica como extra, pelo limite de taxa e pelos logs.

**Liberar IP por script que muda uma *prefix list* da AWS.** O efeito é imediato, mas cada pessoa precisaria de credencial da AWS, e a lista ficaria fora do Git.

**Liberar IP por PR manual.** Versionado, mas exige um merge a cada troca de IP residencial.

## Consequências

- A API, o Grafana e o Argo CD ganham HTTPS com certificado próprio e endereços fixos
- Quem não está na lista não alcança nada; ninguém da equipe precisa de credencial da AWS para se liberar
- O destroy precisa remover os Ingress antes, ou o ALB, criado fora do Terraform, fica órfão e impede a VPC de ser destruída
- A zona custa US$ 0,50/mês, e o ALB entra no custo por hora do ambiente ligado (frente de FinOps)
- O `volunteer-service` continua acessível só por port-forward

## O que esta decisão não resolve

- Os health checks do Route 53 para o failover do DR vêm de faixas de IP da AWS, que terão de entrar na lista
- O IP de saída do NAT, para um gerador de carga no cluster, muda a cada apply do `infra`
- Expirar IPs antigos da lista
- Autenticação nas APIs e SSO no Grafana e no Argo CD
- Uma rede móvel com IP compartilhado (CGNAT) libera também outros clientes da operadora

## Onde aprofundar

A documentação do [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/) e do [external-dns na AWS](https://github.com/kubernetes-sigs/external-dns/blob/master/docs/tutorials/aws.md).
