# 0018 — DefectDojo no EKS, pelo Argo CD, como destino dos achados que não bloqueiam

**Status:** superada por [0116](0116-defectdojo-aposentado.md) · **Domínio:** Segurança · GitOps · **Data:** 28/11/2026 · **Fase:** 5

> **28/11/2026 — superada em parte pela [0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md).** Caiu: cada repositório ser um produto. Continua valendo: o DefectDojo pelo Argo CD, cada ferramenta como um teste, nada bloqueado por ele e o DR fora do escopo.

> **29/12/2026 — superada em parte pela [0111](0111-disco-e-senhas-do-defectdojo-fora-do-destroy.md).** Caiu: perder a triagem com o cluster e contar com o reenvio das esteiras para refazer o estado. Continua valendo: o DefectDojo pelo Argo CD, cada ferramenta como um teste, nada bloqueado por ele e o DR fora do escopo.

> **29/12/2026:** a [0112](0112-servicos-e-gitops-no-defectdojo.md) define a ordem de entrada: os serviços, depois o GitOps. O IaC fica para o refinamento.

> **29/12/2026 — superada em parte pela [0115](0115-reescanear-o-que-esta-em-producao.md).** Caiu: receber os relatórios de todos os scanners e repositórios. Passa a receber só o que um CronJob encontrar nas imagens em produção. Continua valendo: o DefectDojo pelo Argo CD, sem bloquear nada, com o gate na esteira.

> **29/12/2026, superada pela [0116](0116-defectdojo-aposentado.md).** O DefectDojo sai da plataforma. Continua valendo: quem reprova é a esteira.

## Contexto

No ToggleMaster, a esteira bloqueava em CVE CRITICAL, segredo vazado e misconfig de IaC ([0017](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0017-trivy-e-checkov.md) e [0018](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0018-gate-em-critical.md) de lá). O resto, como CVE HIGH e SAST, "fica no log", nas palavras da 0018. A 0017 descartou o `soft_fail` justamente porque viraria "linhas de log que ninguém leria".

O enunciado pede SAST, SCA e scans na esteira, mas não pede um lugar onde os achados sejam consolidados. Isso é recomendação técnica, não exigência.

O DefectDojo, da OWASP, recebe os relatórios dos scanners e oferece deduplicação, triagem, prazo de correção por severidade e histórico. Quando um achado some no scan seguinte, ele o marca como corrigido.

## Decisão

O DefectDojo entra na plataforma pelo **chart Helm oficial, gerido pelo Argo CD** no cluster EKS da SolidaryTech, num namespace próprio.

- Recebe os relatórios de todos os scanners de todos os repositórios. Cada repositório é um produto, e cada ferramenta é um teste
- **Não bloqueia nada.** O gate continua na esteira, e uma falha na entrega dos relatórios não reprova o pipeline. O DefectDojo fica fora do caminho de deploy
- Fica fora do escopo de DR: não é crítico para as doações

## Alternativas descartadas

**EC2 própria, criada pelo Terraform.** Ficaria isolada do cluster e sobreviveria à destruição dele, mas é mais uma máquina paga e com menos GitOps.

**Só local, na máquina de alguém.** O CI não alcançaria a máquina, e não haveria automação.

**DefectDojo Pro.** É pago.

## Consequências

- É um dos componentes mais pesados do cluster. Pelos valores padrão do chart, só os pods da aplicação pedem 640 MiB de memória em requests e chegam a 1,5 GiB nos limits, sem contar o Postgres e o Valkey. Ele entra no rightsizing como qualquer pod
- O ciclo de vida é o do cluster. Se o cluster for destruído, a triagem manual se perde. O estado atual se reconstrói, porque cada pipeline reenvia o resultado
- Os achados que não bloqueiam deixam de morrer no log, e o tempo até a correção vira métrica para o relatório

## O que esta decisão não resolve

- Como a esteira entrega os relatórios ao DefectDojo, já que o projeto não terá domínio com HTTPS

  > 28/11/2026 — respondido pela [0019](0019-relatorios-no-s3-importados-pelo-keda.md): a esteira grava no S3, e um Job do KEDA importa pela rede interna. Nada fica exposto.

- A senha do admin e o token de API, e onde ficam guardados
- A versão do chart
- A preservação do histórico e da triagem quando o cluster for destruído

## Onde aprofundar

Os valores padrão do chart em [`helm/defectdojo/values.yaml`](https://github.com/DefectDojo/django-DefectDojo/blob/master/helm/defectdojo/values.yaml).
