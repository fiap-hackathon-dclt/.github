# 0020 — KEDA na plataforma, começando pelo importador do DefectDojo

**Status:** aceita · **Domínio:** IaC · FinOps · **Validação:** parcial. Em 27/12, o KEDA leu uma fila com o papel dele e criou um Job para o `aiops-service` ([0100](0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md)). O importador do DefectDojo também rodou, em 29/12, antes de ser aposentado ([0116](0116-defectdojo-aposentado.md)) · **Data:** 28/11/2026 · **Fase:** 5

> **27/12/2026.** Dois pontos mudaram no primeiro uso real ([PR #39](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/39)):
>
> - **O primeiro a usar foi o `aiops-service`,** e não o importador do DefectDojo, que continua previsto
> - **O `identityOwner: operator` não foi usado.** Ele [está em fim de vida](https://keda.sh/docs/2.21/scalers/aws-sqs/) e sai na versão 3 do KEDA. No lugar, um `TriggerAuthentication` com o provedor `aws`. O efeito é o mesmo: quem lê a fila é o operador, com o papel dele

> **29/12/2026.** O importador do DefectDojo rodou neste dia e é aposentado pela [0116](0116-defectdojo-aposentado.md). O KEDA continua, para o `aiops-service`.

## Contexto

A [0009](0009-consumidor-da-fila-de-doacoes.md) deixou o KEDA como decisão própria. A [0019](0019-relatorios-no-s3-importados-pelo-keda.md) precisa de um importador que rode só quando chegam relatórios na fila.

No ToggleMaster, o KEDA era instalado no stage de `addons`. O `keda-operator` tinha um papel IAM próprio, só com `sqs:GetQueueAttributes`, e o `TriggerAuthentication` usava `identityOwner: operator`: quem consulta a fila é o operador, e a aplicação nunca precisa de credencial para ser escalada. O `analytics-service` de lá escalava até zero.

Lá também houve uma armadilha: um HPA e um ScaledObject apontando para o mesmo Deployment. O KEDA cria o próprio HPA, e os dois controladores disputam o número de réplicas, um desfazendo o outro.

## Decisão

O **KEDA** entra como componente da plataforma.

- O operador consulta as filas com um papel IAM próprio, só com `sqs:GetQueueAttributes`, no modelo do ToggleMaster
- **O primeiro uso é o importador do DefectDojo, como ScaledJob.** Sem relatório na fila, não há pod. Cada lote de relatórios gera um Job, que termina ao acabar
- Ele fica disponível para o `analytics-service` escalar pela fila de doações. Se e como usar isso, com mínimo e máximo de réplicas, é decidido no rightsizing
- Um mesmo workload nunca tem HPA e ScaledObject ao mesmo tempo

## Alternativas descartadas

**O importador como Deployment sempre ligado, sem KEDA.** Funciona, mas é um pod pago parado na maior parte do tempo.

**Um CronJob periódico.** Os relatórios só existem quando a esteira roda, e o Job subiria à toa.

## Consequências

- O importador custa zero enquanto ninguém roda a esteira
- O KEDA consulta o tamanho da fila periodicamente, a cada 30 s por padrão. É uma chamada barata e não sobe pod
- O primeiro relatório depois de um período parado espera o Job subir, alguns segundos a mais. Para relatório de segurança, isso não importa
- É um componente a mais para instalar e operar, e o operador ganha um papel IAM

## O que esta decisão não resolve

- Como o KEDA é instalado: num stage de `addons` do Terraform, como no ToggleMaster, ou pelo Argo CD
- A versão do KEDA
- O escalonamento do `analytics-service`, que fica para o rightsizing
- Os intervalos de consulta e de espera de cada gatilho

## Onde aprofundar

O desafio [`05-irsa-migrations-e-keda.md`](https://github.com/fiap-tech-challenge-devops/togglemaster-gitops/blob/main/docs/desafios/05-irsa-migrations-e-keda.md) do `togglemaster-gitops`, sobre o KEDA no ToggleMaster.
