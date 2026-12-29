# 0019 — Relatórios dos scanners no S3, importados no DefectDojo por um Job do KEDA

**Status:** superada por [0116](0116-defectdojo-aposentado.md) · **Domínio:** Segurança · CI/CD · IaC · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

> **28/11/2026 — superada em parte pela [0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md).** Caiu: o caminho `<repositório>/<commit>/<ferramenta>.json`, que passa a ter o serviço. Continua valendo: nada exposto, a esteira grava no S3, o KEDA importa, e o bucket e a fila ficam no stage de infra.

> **29/12/2026 — superada em parte pela [0114](0114-defectdojo-pelo-dominio.md).** Caiu: a interface só por `kubectl port-forward`. Continua valendo: a esteira grava no S3, o cluster busca os relatórios, e ninguém de fora chama a API do DefectDojo.

> **29/12/2026 — superada em parte pela [0115](0115-reescanear-o-que-esta-em-producao.md).** Caiu: a esteira como origem dos relatórios. O bucket, a fila e o importador continuam no ar até o reescaneamento ser provado em produção, e depois saem. Continua valendo: ninguém de fora chama a API do DefectDojo.

> **29/12/2026, superada pela [0116](0116-defectdojo-aposentado.md).** O bucket, a fila e o importador saem junto com o DefectDojo. O caminho chegou a funcionar: quatro relatórios do `aiops-service` foram importados em 29/12.

## Contexto

A [0018](0018-defectdojo-no-eks-pelo-argo-cd.md) pôs o DefectDojo no cluster. O projeto não terá domínio, então não haverá HTTPS com certificado. Expor o DefectDojo deixaria o token de API e a lista de vulnerabilidades do sistema trafegando em texto claro.

Os relatórios só existem quando a esteira roda, e os repositórios da organização são públicos.

No ToggleMaster, o ECR ficava no stage de bootstrap ([0013](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0013-ecr-no-bootstrap.md) de lá) por três motivos: publicar imagem sem a infra no ar, preservar as imagens no `destroy` e evitar que o `destroy` falhasse com o repositório cheio.

## Decisão

**Ninguém de fora chama o DefectDojo: o cluster busca os relatórios.**

```
push na main → scanners → aws s3 cp (papel OIDC da esteira, só escrita)
  → bucket: <repositório>/<commit>/<ferramenta>.json
  → notificação do S3 "objeto criado" → fila SQS
  → KEDA cria um Job importador (papel IAM do pod: lê o bucket, consome a fila)
  → DefectDojo, pela rede interna
```

- O envio acontece só no push para a `main` e **não bloqueia** o pipeline
- O bucket e a fila ficam no **stage de infra**. O bucket tem `force_destroy = true`, uma regra de ciclo de vida que apaga os relatórios antigos e as tags obrigatórias
- A interface do DefectDojo é acessada por `kubectl port-forward`

## Alternativas descartadas

**Expor o DefectDojo por HTTP, sem TLS.** O token e a base de vulnerabilidades trafegariam em texto claro.

**Um runner próprio dentro do cluster.** Num repositório público, um PR vindo de fork pode executar código no runner, dentro do cluster. O GitHub recomenda não fazer isso.

**O cluster baixar os artefatos do workflow pela API do GitHub.** Exigiria guardar um token do GitHub no cluster. Os artefatos expiram em 90 dias, e listá-los em vários repositórios dá mais trabalho.

**A esteira criar o Job com `kubectl`.** Daria à esteira uma credencial do cluster e criaria recurso fora do GitOps, contra a proibição de "deploy manual com kubectl" do enunciado.

**Uma Lambda disparada pelo S3.** Precisaria de um caminho de rede até o DefectDojo dentro do cluster.

**Busca periódica, de 15 em 15 minutos.** Os relatórios só aparecem quando a esteira roda, e o importador acordaria à toa várias vezes por dia.

**O bucket no bootstrap, como o ECR do ToggleMaster.** Os motivos de lá não se aplicam. O envio não bloqueia, então a esteira funciona com a infra desligada. Cada execução reenvia o estado atual, então preservar os relatórios agrega pouco. E o `force_destroy` resolve o `destroy` com o bucket cheio.

## Consequências

- Nada fica exposto, e cada lado tem só a permissão de que precisa: a esteira escreve no bucket, e o cluster lê
- Com a infra desligada, o envio falha sem reprovar o pipeline. A execução seguinte reenvia o estado atual
- Os achados aparecem segundos depois da esteira, sem pod parado esperando ([0020](0020-keda-na-plataforma.md))
- O `destroy` da infra apaga os relatórios junto, de propósito
- A fila precisa de uma política que autorize o S3 a publicar nela
- O importador é código novo, a ser proposto antes de ser escrito

## O que esta decisão não resolve

- A linguagem e o código do importador
- Como o importador traduz o caminho do arquivo em produto e tipo de scan no DefectDojo

  > 29/12/2026 — respondidas pela [0113](0113-importador-do-defectdojo-em-shell.md): um script em shell, e o nome do arquivo define o tipo de scan.

- Por quantos dias os relatórios ficam no bucket
- Uma *dead-letter queue* para um relatório que nunca consegue ser importado

## Onde aprofundar

A [0018](0018-defectdojo-no-eks-pelo-argo-cd.md), sobre o papel do DefectDojo na plataforma.
