# 0116 — O DefectDojo sai da plataforma

**Status:** aceita · **Domínio:** Segurança · CI/CD · IaC · GitOps · **Data:** 29/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 29/12, às 19h55, depois do [gitops#48](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/48) e do [iac#57](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/57), nada do DefectDojo rodava no cluster, e o apply tinha destruído 18 recursos na `infra` e 6 na `foundation`. As 15 aplicações do Argo CD estavam saudáveis, e a API, o Grafana e o Argo CD respondiam. Falta a parte das esteiras: a tag nova do `reusable-workflows` e a troca nos cinco serviços

> Supera por inteiro a [0018](0018-defectdojo-no-eks-pelo-argo-cd.md), a [0019](0019-relatorios-no-s3-importados-pelo-keda.md), a [0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md) e as [0111](0111-disco-e-senhas-do-defectdojo-fora-do-destroy.md) a [0115](0115-reescanear-o-que-esta-em-producao.md). Muda um ponto da [0020](0020-keda-na-plataforma.md), da [0027](0027-esteira-de-iac-e-stage-foundation.md) e da [0029](0029-stage-infra.md).

## Contexto

O DefectDojo entrou no ar em 29/12, às 14h37. No mesmo dia, importou os relatórios da esteira do `aiops-service` e ganhou um CronJob para escanear de novo as imagens em produção.

O que ele ocupa, medido em 29/12:

| Onde | O quê |
|---|---|
| Cluster | 5 pods, com cerca de 1 GB de memória em uso |
| Stage `infra` | Um bucket, uma fila com DLQ e duas roles |
| Stage `foundation` | Um disco de 10 GB, um segredo, um certificado e uma permissão na role de CI |
| Esteiras | Um segundo relatório de cada scanner, só para o envio |

O enunciado pede os scans na esteira, com SAST e SCA. Não pede um painel de triagem.

## Decisão

**O DefectDojo sai, com tudo o que só existe por causa dele.** O motivo, de quem mantém o projeto: não gostou da ferramenta, e ela não faz sentido na stack.

- **A esteira continua igual no que protege:** reprova em segredo vazado e em falha crítica. O Gosec e o Bandit rodam e escrevem no log, sem reprovar
- **O reescaneamento das imagens em produção sai junto.** Se ele volta com outro destino, fica para outra decisão
- **A ordem é do cluster para a AWS:** primeiro a aplicação no `solidarytech-gitops`, depois o `solidarytech-microservices` e o `solidarytech-iac`, e por fim o `reusable-workflows`. O disco e o certificado estão em uso enquanto o DefectDojo está no cluster, e a AWS não os apaga assim

## Alternativas descartadas

**Manter o DefectDojo com o reescaneamento da 0115.** É a ferramenta que se decidiu não ter.

**Tirar só do cluster e guardar o resto,** para poder voltar. O disco, os segredos, o bucket e a fila ficariam sem uso. O código continua no histórico do Git.

## Consequências

- **O disco é apagado com os achados e o histórico.** A perda foi aceita
- Cada scanner passa a rodar uma vez só, e o job de segurança da esteira deixa de assumir a role da AWS. Isso só vale com uma tag nova do `reusable-workflows` e a troca dela nos cinco serviços
- **O KEDA fica,** para o `aiops-service`
- Os achados de configuração do GitOps continuam como estavam: na tabela do resumo da esteira e no artefato, sem triagem

## O que esta decisão não resolve

- **Uma falha publicada depois do merge volta a passar despercebida.** Em 29/12, o `donation-service` e o `analytics-service` estavam em produção com 6 falhas conhecidas (5 altas e 1 média), e as esteiras verdes
- As falhas altas e médias das bibliotecas não aparecem no log da esteira, que só mostra as críticas
- O segredo com a senha do `admin` foi criado pela esteira, fora do Terraform: sai por comando, fora do apply

## Onde aprofundar

O que foi construído e aprendido está nas ADRs superadas, e o código, no histórico dos PRs [solidarytech-gitops#44](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/44), [#46](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/46) e [#47](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/47).
