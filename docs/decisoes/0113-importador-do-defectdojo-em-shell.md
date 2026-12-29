# 0113 — O importador do DefectDojo é um script em shell

**Status:** superada por [0116](0116-defectdojo-aposentado.md) · **Domínio:** Segurança · GitOps · **Data:** 29/12/2026 · **Fase:** 5 · **Validação:** não validada

> **29/12/2026 — superada em parte pela [0115](0115-reescanear-o-que-esta-em-producao.md).** O importador fica no ar até o reescaneamento ser provado em produção, e depois sai. Continuam valendo, no script novo: o shell num ConfigMap, a entrada com o `admin` e um envio por vez.

> **29/12/2026, superada pela [0116](0116-defectdojo-aposentado.md).** O importador sai junto com o DefectDojo. Ele foi provado em 29/12, com quatro relatórios importados em cerca de 8 segundos cada.

## Contexto

A [0019](0019-relatorios-no-s3-importados-pelo-keda.md) decidiu que um Job do KEDA leva os relatórios do S3 ao DefectDojo, e deixou em aberto a linguagem e a tradução do arquivo em tipo de scan. O trabalho é uma sequência sem regra de negócio: ler o aviso na fila, baixar o relatório, traduzir o nome, enviar e apagar o aviso.

A parte difícil é do próprio DefectDojo. Conferido no código da versão 3.6.300, a chamada `reimport-scan` cria o produto no primeiro envio (`auto_create_context`) e fecha o achado que sumiu do relatório novo (`close_old_findings`, ligado por padrão).

## Decisão

- **Um script em shell, num ConfigMap do gitops,** na imagem oficial da AWS CLI, que já traz `aws`, `curl` e `jq`
- **O nome do arquivo define o tipo de scan:**

  | Arquivo | Tipo no DefectDojo |
  |---|---|
  | `gitleaks.json` | Gitleaks Scan |
  | `gosec.json` | Gosec Scanner |
  | `bandit.json` | Bandit Scan |
  | `trivy-fs.json`, `trivy-image.json` | Trivy Scan |

- **O aviso só sai da fila depois de o DefectDojo aceitar o relatório.** Se falhar, a fila entrega de novo; na quinta falha, ele vai para a DLQ, que já existe
- **O importador entra com o usuário `admin`** do DefectDojo, com a senha guardada na AWS ([0111](0111-disco-e-senhas-do-defectdojo-fora-do-destroy.md))
- **Um Job por vez,** para dois envios simultâneos não criarem o mesmo produto duas vezes

## Alternativas descartadas

**Um programa em Python, como o `aiops-service`.** Teria testes automáticos a cada PR, mas traria imagem, workflow, repositório no ECR e dependências para manter, por cinco passos em sequência.

**Um usuário só para importar.** Os papéis por usuário, como o *API Importer*, saíram da versão gratuita. O usuário comum não cria produto. O de equipe (*staff*) cria, mas também apaga, então o ganho é parcial, por um Job a mais na subida. Fica para o refinamento.

## Consequências

- Nenhuma imagem nova para construir e corrigir
- Quem opera a plataforma lê o importador inteiro sem conhecer a linguagem dos serviços
- Um importador quebrado não para nada: os relatórios esperam na fila ou na DLQ
- No histórico do DefectDojo, a importação e a triagem aparecem com o mesmo nome, `admin`
- **A senha do `admin` precisa ser informada na instalação.** Sem ela, o DefectDojo gera uma e a escreve no log, que vai para o Loki e o Datadog
  > 29/12/2026: medido na instalação, o log do DefectDojo não vai para o Loki nem para o Datadog. Só os quatro serviços mandam logs para lá. A senha continua obrigatória, porque o log ainda pode ser lido no cluster.

## O que esta decisão não resolve

- **Não há teste automático do script,** só a verificação de erros de shell na esteira e a prova no cluster

## Onde aprofundar

A [documentação da API do DefectDojo](https://docs.defectdojo.com/automation/api/api-v2-docs/).
