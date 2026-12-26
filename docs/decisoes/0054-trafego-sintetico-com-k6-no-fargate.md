# 0054 — Tráfego sintético contínuo: k6 no Fargate, pela URL pública

**Status:** aceita, exceto em T1, em T6 e no script da T5, superados pela 0055, e na taxa e na proporção da T4, superadas pela 0076 e pela 0088 · **Domínio:** Observabilidade · IaC · Segurança · **Data:** 16/12/2026 · **Fase:** 5 · **Validação:** validada em 16/12, no que não foi superado. A T3 foi validada no destroy manual das 21:16 UTC. O `infra` removeu a entrada do NAT, e a limpeza removeu a única entrada restante sem imprimir nenhum IP. Antes, o apply das 18:47 UTC tinha gravado a entrada `infra: NAT do trafego sintetico`, igual ao IP do único NAT. Com ela presente, o plan do `foundation` seguiu `No changes`. O ID da entrada leva o IP do NAT ao log público, uma exceção aceita ([desafio 0037](../desafios/0037-id-da-entrada-vaza-o-ip-do-nat.md)). A T2, a T4 e a imagem por digest da T5 foram validadas em 16/12, com o gerador da [0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md). Pela URL pública, as doações do k6 subiram 11 em 60 s, para cerca de 9 esperadas com 15% de 1 req/s, e o pod roda a imagem pelo digest

> **26/12/2026 — superada em parte pela [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md).** Caiu: a taxa da T4, que passa de 1 para 5 requisições por segundo, e a divisão entre as rotas. Continua valendo: a taxa fixa, que faz uma lentidão aparecer no SLI.

> **24/12/2026 — superada em parte pela [0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md).** Caiu: a proporção das chamadas na T4. O `GET /ngos` passa de 50% para 40%, e os 10% viram `POST /volunteers`. Continua valendo: a taxa fixa de 1 req/s e a parte das outras rotas, inclusive os 20% do `donation-service`.

> **16/12/2026 — superada em parte pela [0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md).** Caiu a T1, com o k6 numa task do ECS Fargate no `infra`. Na T5, caiu o script no `solidarytech-iac`, entregue por variável de ambiente. Na T6, caiu o número de tasks como liga e desliga. O k6 passa a ser um pod no cluster, entregue pelo Argo CD. A alternativa do k6 no cluster foi descartada aqui por uma premissa errada: chamando a URL pública, o pod também sai pelo NAT e volta pelo DNS, pelo TLS e pelo ALB. Continuam valendo a T2, a T3, a T4 e, na T5, a imagem oficial fixada por digest, sem imagem própria. O custo do Fargate, nas Consequências, deixa de existir.

## Contexto

A frente de SRE mede dois SLIs do `donation-service`: disponibilidade e latência. As metas do SLO ficaram para depois de medir com carga. O ambiente não tem usuários, então sem tráfego não há o que medir.

O usuário pediu requisições constantes e lentas, simulando uso real. Pediu também que o gerador ficasse fora do cluster, passando pelo domínio e pelo ALB como um usuário, rodando assim que a infra sobe, e com IP fixo ou liberado de forma automática. A API só aceita IPs da allowlist ([0053](0053-allowlist-em-prefix-list-liberada-por-script.md)).

## Decisão

| # | Decisão |
|---|---|
| **T1** | **k6 contínuo numa task do ECS Fargate**, em ARM64 (Graviton), com 0,25 vCPU e 0,5 GB, no stage `infra`. Nasce no apply e morre no destroy |
| **T2** | **O tráfego entra pela URL pública.** A task fica em subnet privada, sai pelo NAT e passa pelo DNS, pelo TLS e pelo ALB, como o de um usuário |
| **T3** | **O `infra` grava o IP do NAT na allowlist**, numa entrada própria, no apply, e o destroy a remove. Durante o dia o IP do NAT não muda |
| **T4** | **Taxa fixa de 1 req/s** (`constant-arrival-rate`): 50% `GET /ngos`, 20% `GET /ngos/{id}`, 15% `POST /donations`, 10% `GET /totais/causas` e 5% `GET /donations`. Com a taxa fixa, uma lentidão do serviço aparece no SLI, em vez de reduzir o ritmo do gerador |
| **T5** | **A imagem é a oficial, `grafana/k6` 2.4.0, fixada por digest.** O script fica versionado no `solidarytech-iac` e chega à task por variável de ambiente. Não há imagem própria nem esteira de build |
| **T6** | **Uma variável liga e desliga o tráfego**, pelo número de tasks (0 ou 1). Vem ligada por padrão |

## Alternativas descartadas

**k6 dentro do cluster, pelo gitops.** É o mais simples e dispensa a allowlist, mas não passa pelo domínio nem pelo ALB.

**Lambda com EventBridge Scheduler.** Sairia de graça, dentro da cota grátis, mas roda em ciclos de no máximo um minuto entre disparos, e o k6 numa Lambda fica forçado. O usuário preferiu o k6 contínuo do Fargate e considerou o custo baixo.

**CloudWatch Synthetics.** Faz sondas de monitoramento, não carga, e sairia por cerca de US$ 21/mês (US$ 0,0012 por execução, a cada minuto).

**App Runner, EventBridge com API Destinations e Step Functions.** O App Runner só roda serviço web. As API Destinations fazem no máximo uma chamada por minuto por agendamento e saem por IPs que não dá para liberar. O Step Functions em loop daria, mas com complexidade grande para algo simples.

**GitHub Actions agendado.** O agendado do GitHub é instável ([desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md)), o IP do runner muda e o log é público.

**Fargate Spot.** Economizaria cerca de US$ 2/mês, mas o preço varia, e a falta de capacidade deixaria o tráfego parado por um tempo, abrindo buracos no SLI.

**IP fixo para sempre**, com um Elastic IP no `foundation` usado pelo NAT. Custaria cerca de US$ 0,005/h parado à noite, exigiria alterar o módulo da VPC, e a limpeza da allowlist teria de poupá-lo. A gravação automática do IP do dia resolve sem nada disso.

**O script num bucket, ou uma imagem própria.** São mais peças, e a imagem própria ainda exigiria uma esteira de build.

## Consequências

- O custo fica em cerca de US$ 0,0099/h (ARM, 0,25 vCPU + 0,5 GB, pela API de preços da AWS), uns US$ 3/mês com o ambiente ligado ~10 h por dia. O NAT (US$ 0,045 por GB) e o ALB somam centavos por dia, numa estimativa ainda a medir
- São cerca de 13 mil doações a cada 24 h de ambiente ligado, ou uns 5.400 num dia de ~10 h. Como o `GET /donations` não tem paginação, ele fica mais lento ao longo do dia, e essa é a degradação que o SLI de latência deve mostrar ([desafio 0032](../desafios/0032-get-donations-sem-paginacao.md)). O RDS recomeça vazio a cada apply
- O SLO passa a medir esse uso simulado, que é o único tráfego do ambiente
- Resolve a ressalva da [0051](0051-exposicao-com-dominio-e-allowlist.md) sobre o IP do NAT mudar a cada apply
- A allowlist passa a ter uma entrada gravada pelo Terraform do `infra`, além das do script. A documentação do provider proíbe misturar uma prefix list com entradas declaradas nela mesma e recursos de entrada separados, porque um sobrescreve o outro. A lista do `foundation` não declara entradas e ignora as mudanças, e o plan do `foundation` já deu `No changes` com uma entrada do script presente. A condição fica conferida no plan do PR
- O Checkov deve apontar itens do ECS e do log, a tratar no PR com correção ou exceção justificada

## O que esta decisão não resolve

- Os testes de carga e de estresse, que continuam com o k6 pontual, na máquina de quem testa
- As metas do SLO, definidas depois de algumas horas de medição
- Uma forma de provocar falhas para queimar error budget numa demonstração

## Onde aprofundar

O executor [constant-arrival-rate](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/) do k6, os [preços do Fargate](https://aws.amazon.com/fargate/pricing/) e a nota do recurso [`aws_ec2_managed_prefix_list_entry`](https://github.com/hashicorp/terraform-provider-aws/blob/main/website/docs/r/ec2_managed_prefix_list_entry.html.markdown) sobre misturar entradas.
