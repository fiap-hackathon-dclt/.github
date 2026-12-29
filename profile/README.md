<div align="center">

# SolidaryTech

**A plataforma que conecta ONGs, doadores e voluntários, e a engenharia de confiabilidade, custo e continuidade que a mantém de pé quando o país inteiro resolve doar ao mesmo tempo.**

![AWS](https://img.shields.io/badge/AWS-EKS·RDS·DynamoDB·SQS-FF9900?logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-modular-7B42BC?logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-DevSecOps-2088FF?logo=githubactions&logoColor=white)
![Go](https://img.shields.io/badge/Go-donation--service-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-traces·métricas·logs-425CC7?logo=opentelemetry&logoColor=white)
![Observabilidade](https://img.shields.io/badge/Observabilidade-Prometheus·Thanos·Grafana-E6522C?logo=prometheus&logoColor=white)
![SRE](https://img.shields.io/badge/SRE-SLI·SLO·SLA-2E7D32)
![FinOps](https://img.shields.io/badge/FinOps-tags·forecast·rightsizing-00897B)

</div>

---

## Quem somos

| Participante | LinkedIn |
|---|---|
| **Vitor Fontes do Prado** | [in/vitor-prado-889046172](https://www.linkedin.com/in/vitor-prado-889046172) |
| **Clayton Lima** | [in/clayton-lima-b1a8b7178](https://www.linkedin.com/in/clayton-lima-b1a8b7178/) |
| **Felipe Lima da Silva** | [in/felipelima285](https://www.linkedin.com/in/felipelima285/) |
| **Lucas Rodrigues** | [in/lucas-rodrigues-6278a855](https://www.linkedin.com/in/lucas-rodrigues-6278a855/) |
| **Thiago Saraiva** | [in/saraivathiago](https://www.linkedin.com/in/saraivathiago/) |

---

## Sobre o projeto

A SolidaryTech é o **Hackathon da Fase 5 da pós-graduação em DevOps/SRE (POSTECH FIAP)**: o projeto final, que integra tudo o que foi construído nas quatro fases anteriores.

O cenário é uma iniciativa sem fins lucrativos que conecta ONGs, doadores e voluntários em todo o Brasil. Depois de aparecer em rede nacional, a plataforma passou a receber picos imprevisíveis de acesso, e a diretoria pediu quatro coisas:

| Necessidade | O que significa na prática |
|---|---|
| **Continuidade operacional** | Se a nuvem cair, o processamento de doações não pode parar: Disaster Recovery, com RTO e RPO definidos para os dados das doações |
| **Controle financeiro** | Todo recurso identificado por tag, custo projetado e workloads dimensionados pelo consumo medido, não por palpite |
| **Gestão preditiva de incidentes** | Detectar anomalia antes que o usuário perceba, com AIOps, e um ciclo de incidente que vai do alerta ao post-mortem |
| **Acordos de serviço** | SLI, SLO e SLA claros com as ONGs parceiras, medidos de verdade e com error budget calculado |

A regra que organiza tudo continua a mesma do primeiro dia do grupo: **se não está no código, não existe.** Nada é criado no console da nuvem nem aplicado com `kubectl` na mão.

---

## Linhagem

Este projeto não começa do zero. As Fases 1 a 4 foram entregues no **[ToggleMaster](https://github.com/fiap-tech-challenge-devops)**, e de lá vêm a biblioteca de módulos Terraform, os workflows de CI/CD, o modelo de GitOps, a stack de observabilidade e 39 registros de decisão sobre o que funcionou, o que foi descartado e o que a execução desmentiu.

Quando a SolidaryTech resolve algo de forma diferente do ToggleMaster, o registro de decisões diz o que mudou e por quê.

---

## A aplicação

| Serviço | Stack | Estado | Responsabilidade |
|---|---|---|---|
| `ngo-service` | Python · Flask | PostgreSQL | Cadastro e gestão das ONGs parceiras |
| `donation-service` | Go | PostgreSQL · SQS | Processamento das doações e publicação de eventos. **É o caminho crítico** |
| `volunteer-service` | Python · Flask | DynamoDB | Cadastro de voluntários por ONG |
| `analytics-service` | Go | SQS · DynamoDB | Consome a fila de doações e soma a arrecadação por causa e por ONG |

O `donation-service` é o componente que recebe prioridade em toda decisão de arquitetura: é onde estão os SLOs, o error budget e o RPO do plano de continuidade.

A API sai em `https://api.solidarytech.vitaolabs.com.br`, num ALB compartilhado com o Grafana e o Argo CD, e só responde a IPs liberados.

O código de partida é o fornecido pelo curso em [`dougls/hackathon-DCLT`](https://github.com/dougls/hackathon-DCLT).

---

## Os repositórios

**Plataforma**

| Repositório | Papel |
|---|---|
| [`terraform-aws-modules`](https://github.com/fiap-hackathon-dclt/terraform-aws-modules) | Biblioteca de módulos Terraform reutilizáveis, consumidos por tag |
| [`solidarytech-iac`](https://github.com/fiap-hackathon-dclt/solidarytech-iac) | A infraestrutura AWS em três stages: `foundation` (vida longa: ECR, DNS, allowlist e o bucket do histórico de métricas), `infra` (sobe e desce: VPC, EKS, bancos, fila e roles IRSA) e `addons` (Argo CD, Karpenter, LB Controller, external-dns e os demais controllers) |
| [`solidarytech-gitops`](https://github.com/fiap-hackathon-dclt/solidarytech-gitops) | O estado desejado do cluster: os serviços, a observabilidade e o tráfego sintético, que o Argo CD sincroniza |
| [`reusable-workflows`](https://github.com/fiap-hackathon-dclt/reusable-workflows) | Workflows de CI/CD compartilhados pelos serviços e pela IaC |

**Aplicação**

| Repositório | Papel |
|---|---|
| [`solidarytech-microservices`](https://github.com/fiap-hackathon-dclt/solidarytech-microservices) | Os quatro microsserviços, cada um no seu diretório e com esteira própria |

**Documentação**

| Repositório | Papel |
|---|---|
| [`.github`](https://github.com/fiap-hackathon-dclt/.github) | Este perfil, o registro de decisões e os desafios enfrentados |

---

## Como a plataforma funciona hoje

```
código ─ PR ─▶ esteira (testes, Gitleaks, Gosec/Bandit, Trivy) ─▶ imagem no ECR
                  └─ o CD grava a tag no solidarytech-gitops ─▶ Argo CD ─▶ EKS 1.37 (Karpenter)
Terraform ─ plan no PR, apply no merge ─▶ AWS; o ambiente sobe e cai pelo botão, no começo e no fim do dia
usuário (IP liberado) ─▶ api.solidarytech.vitaolabs.com.br ─▶ ALB ─▶ serviços
serviços ─ OpenTelemetry ─▶ Collector ─┬─▶ Prometheus ×2 ─ remote_write ─▶ Thanos ─▶ S3 (sobrevive ao destroy)
                                       ├─▶ Loki (logs)                       └─▶ Grafana
                                       └─▶ Datadog (APM e tracing distribuído)
k6 no cluster ─ 1 req/s pela URL pública ─▶ tráfego contínuo para o SLO ter o que medir
```

---

## O desafio, frente a frente

O enunciado organiza a avaliação em cinco frentes. A tabela é atualizada conforme cada uma ganha evidência real, não quando é planejada. Estado em 18/12/2026.

| Frente | Escopo | Estado |
|---|---|---|
| **Fundação DevOps** | Docker, Kubernetes, Terraform, CI/CD com DevSecOps, GitOps, observabilidade e APM com distributed tracing | **Em grande parte no ar.** Terraform em três stages, com plan no PR, apply no merge e destroy diário. EKS com Karpenter. Esteiras com Gitleaks, Gosec/Bandit e Trivy nos serviços, Checkov e Trivy na IaC, e Trivy nos manifestos do GitOps. Deploy só pelo Argo CD. Observabilidade com OpenTelemetry, Prometheus, Thanos, Loki, Grafana e APM no Datadog |
| **SRE** | SLIs e SLOs do `donation-service`, SLA, dashboard SRE, error budget e redução de MTTR | **Em andamento.** Os SLIs de disponibilidade e latência já são medidos, com tráfego sintético contínuo. Em 17/12: 100% de disponibilidade, e o p95 do `GET /donations` dobrou em 5 h (de 22 para 48 ms), a degradação esperada de uma lista sem paginação. As metas (99,9% de disponibilidade e 99% das requisições em até 100 ms) e o desenho de regras, alertas, health check e dashboard estão decididos; a implementação vem a seguir |
| **FinOps** | Tags obrigatórias, rightsizing por métrica medida, forecast mensal e recomendação nativa do provedor | **Em andamento.** As tags obrigatórias estão em todo recurso, inclusive nos criados fora do Terraform (nós do Karpenter e discos do driver EBS). O ambiente é destruído toda noite, com custo medido. Os requests e limits vivem no GitOps. Faltam o forecast mensal e a recomendação nativa |
| **ITSM e AIOps** | Detecção de anomalia por IA do APM e ciclo de vida do incidente até o post-mortem | **Em andamento.** O APM no Datadog recebe os traces pelo Collector. A detecção por IA e o ciclo do incidente ainda não começaram |
| **Multicloud, Segurança e DR** | Plano de Continuidade de Negócios, RTO e RPO das doações, backup e recuperação demonstráveis | **Em andamento.** Segurança: DevSecOps nas esteiras, roles IRSA com privilégio mínimo, segredos no Secrets Manager e acesso só por IP liberado. DR: decidido como warm standby em outra região, ainda não implementado |

---

## Documentação

São 76 decisões e 44 desafios registrados até 24/12/2026.

O [registro de decisões](https://github.com/fiap-hackathon-dclt/.github/tree/main/docs/decisoes) guarda, desde a primeira linha de código, o que foi escolhido, o que foi descartado e por quê, incluindo as decisões de **não** fazer e as previsões que a execução desmentiu.

Os [desafios](https://github.com/fiap-hackathon-dclt/.github/tree/main/docs/desafios) guardam o outro lado: os problemas reais que apareceram no caminho, com a evidência, a causa e como foram resolvidos.
