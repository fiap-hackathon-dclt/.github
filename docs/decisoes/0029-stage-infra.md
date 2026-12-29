# 0029 — A stage `infra`: um ambiente que sobe e desce, com cada serviço só com o que usa

**Status:** aceita, exceto na organização dos workflows de apply e destroy, superada pela [0030](0030-esteira-de-iac-por-ciclo-de-vida.md) · **Domínio:** IaC · Segurança · FinOps · **Data:** 01/12/2026 · **Fase:** 5 · **Validação:** validada em 02/12: apply com 125 recursos; cluster acessível pelo `kubectl` dos admins; o plan seguinte saiu sem mudanças, com a role de plan relendo os segredos

> **02/12/2026, superada em parte pela [0030](0030-esteira-de-iac-por-ciclo-de-vida.md).**
> - **O que caiu:** "um apply por stage" e o destroy só por botão. Os workflows passam a ser um por ciclo de vida, no desenho do ToggleMaster (`iac-apply.yml`, `iac-destroy.yml` e `iac-foundation.yml`), e o destroy também roda todo dia à 01:00, sem aprovação.
> - **O que continua valendo:** o resto da stage; a separação entre a `foundation` e a cadeia que sobe e desce; o grupo de concorrência comum entre apply e destroy; a leitura dos segredos pela role de plan.

> **29/12/2026.** Com o fim do DefectDojo ([0116](0116-defectdojo-aposentado.md)), saem da stage o bucket e a fila de relatórios. O resto da decisão não muda.

## Contexto

Com a `foundation` aplicada, faltava onde os serviços rodarem:
- **PostgreSQL** para o `ngo-service` e o `donation-service`;
- **DynamoDB** para o `volunteer-service` e o `analytics-service`;
- **a fila de doações**;
- **o bucket e a fila de relatórios** da [0019](0019-relatorios-no-s3-importados-pelo-keda.md).

Algumas restrições vieram de antes:
- a região é parâmetro desde o primeiro módulo ([0003](0003-dr-em-warm-standby-em-outra-regiao.md));
- os segredos ficam na AWS ([0025](0025-variables-pelo-terraform-segredos-na-aws.md));
- o projeto não tem domínio, então nada é exposto;
- o crédito é limitado, e o ambiente é destruído quando não está em uso.

A versão 1.34, que o ToggleMaster usava, sai do suporte padrão do EKS nesta data. A partir daí o suporte estendido custa US$ 0,50/h a mais.

## Decisão

| Bloco | O que fica |
|---|---|
| **Stage** | Uma `infra`, com state próprio e destruída quando o ambiente para; a `addons` vem depois |
| **Rede** | VPC `10.10.0.0/16`, deixando a `10.20` para a região de DR. 2 AZs, subnets públicas /24 só para o NAT, sem IP público automático, e privadas /20. **Um NAT só** |
| **Cluster** | EKS **1.37** (a padrão, com suporte até 11/2027), endpoint público e privado, KMS. Node group fixo de 2× t3.large on-demand, até 3, com 5 tipos equivalentes. A parte AWS do Karpenter. **Sem AWS Load Balancer Controller e sem EBS CSI.** Admins: `vitor.aws`, `quebradas` e a role da esteira |
| **Dados** | PostgreSQL 18 em uma `db.t4g.micro` por serviço: single-AZ, backup de 7 dias, sem proteção contra exclusão nem snapshot final. Duas tabelas DynamoDB sob demanda, sem PITR. Fila `solidarytech-donations` com DLQ após 5 tentativas |
| **Relatórios** | Bucket pelo módulo **`s3`**, novo na biblioteca `v1.1.0`: expira em 30 dias e avisa a fila `solidarytech-scan-reports` |
| **IAM** | IRSA, **uma role por serviço** só com as chamadas que o código faz. O `ngo-service` fica sem role. Roles do KEDA e do External Secrets. O importador do DefectDojo fica para a frente dele |
| **Segredos** | Senhas geradas pelo Terraform, no Secrets Manager com a `DATABASE_URL` pronta e chave KMS própria. **Sem rotação** e sem janela de recuperação |
| **Saídas** | 14 identificadores em `/solidarytech/iac/`, no SSM, como `String` |
| **Esteira** | Um apply por stage. O da `infra` também tem botão manual. O destroy da `infra` exige digitar `DESTROY` e a aprovação do environment `production`. A role de plan ganha, a partir da própria `infra`, a leitura dos segredos que esta stage cria |
| **Scan** | Trivy e Checkov passam a avaliar o código dos módulos ([desafio 0015](../desafios/0015-codigo-dos-modulos-sem-scan.md)). Os defeitos reais foram corrigidos na biblioteca (saída do security group do RDS, security group padrão da VPC). O resto virou exceção com o motivo ao lado, em `.checkov.yaml` e `.trivyignore`: decisões tomadas, falsos positivos e recursos com custo |

## Alternativas descartadas

**Stages separadas para rede, cluster e dados.** Mais states e mais dependências, para um ambiente que sobe e desce inteiro.

**Um NAT por AZ.** Dobra o custo para proteger da queda de uma AZ, num ambiente de laboratório.

**EKS 1.34.** Entraria no suporte estendido no dia seguinte.

**Uma instância PostgreSQL com os dois bancos.** O segundo banco precisaria de um Job dentro da VPC, porque a esteira não alcança a rede privada. A segunda instância custa US$ 0,016/h.

**Senha gerenciada pelo RDS, com rotação.** A `DATABASE_URL` que o pod já leu ficaria velha a cada troca, até ele reiniciar.

**Uma role para todos os serviços**, como no ToggleMaster. Um serviço comprometido alcançaria a fila e a tabela dos outros.

**EKS Pod Identity.** Não há módulo na biblioteca, e cada componente pede configuração própria.

**Um workflow de apply para as duas stages.** Um merge só na `foundation` recriaria a `infra` derrubada.

**O bucket como recursos diretos na stage.** Fura a regra de que os módulos decidem o "como".

**Trocar o ECR para KMS.** Recriaria os repositórios e apagaria as imagens, que contêm código já público.

## Consequências

- **Custo ligado:** cerca de US$ 0,35/h, medido na API de preços (EKS US$ 0,10, NAT US$ 0,045, nós US$ 0,166, bancos US$ 0,032). São US$ 8,40 por dia ligado direto, mais cerca de US$ 4 por mês em chaves KMS e segredos
- **O destroy apaga os dados dos bancos.** O ambiente volta zerado
- **Com a `infra` derrubada, um merge que toque `infra/**` sobe o ambiente de novo**
- **As senhas ficam no state**, protegido pela chave KMS do state, como o token do GitHub na `foundation`
- **A lista de exceções do Checkov cresceu de 1 para 21.** Cada uma tem o motivo ao lado, e os grupos são revistos nas frentes de DR, FinOps e observabilidade

## O que esta decisão não resolve

- **O DR:** réplica ou snapshot entre regiões dos bancos, e PITR do DynamoDB
- **A stage `addons`:** o Karpenter precisa da linha 1.15.x, e a policy do módulo `eks-karpenter`, que veio da era 1.3, precisa ser conferida contra ela
- **As tabelas dos bancos:** um Job no GitOps, porque hoje quem as cria são os scripts do `docker-compose`
- **Volume persistente para o DefectDojo,** se ele precisar: liga o EBS CSI
- **Restringir o endpoint do EKS** a IPs conhecidos

## Onde aprofundar

O [README do `solidarytech-iac`](https://github.com/fiap-hackathon-dclt/solidarytech-iac), os comentários do `.checkov.yaml` e do `.trivyignore`, e o [desafio 0015](../desafios/0015-codigo-dos-modulos-sem-scan.md).
