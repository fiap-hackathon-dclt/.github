# 0106 — A stage `datadog` roda ao lado da `addons`

**Status:** aceita · **Domínio:** CI/CD · IaC · AIOps · **Data:** 28/12/2026 · **Fase:** 5 · **Validação:** não validada

> Supera em parte a [0065](0065-stage-datadog-e-monitor-de-queda-total.md), na ordem do apply, e a [0105](0105-a-ia-le-os-traces-pela-api-do-datadog.md), em como a chave chega ao serviço.

## Contexto

O `aiops-service` lê os traces com uma chave que nasce na stage `datadog` (0105). Essa stage era a última a subir, e o cluster pedia a chave antes de ela existir. Foi assim na manhã de 28/12:

| Hora | O que aconteceu |
|---|---|
| 7h06min57s | O Argo CD criou o segredo do `aiops-service` |
| 7h07min14s | Criou o `ScaledJob`, que roda a IA |
| 7h07min33s | A stage `datadog` terminou |

O Argo CD aplica em ordem e para na primeira etapa com defeito. Com a chave na lista de segredos do serviço, essa etapa falharia toda manhã, e o `ScaledJob` não seria criado naquele momento.

## Decisão

```
antes:   infra ─→ addons ─→ datadog
depois:  infra ─┬─→ addons
                └─→ datadog
```

- **A `datadog` espera só a `infra`** e roda junto com a `addons`
- **A chave entra na lista de segredos que o `aiops-service` já tem,** com a do Slack e a da OpenAI
- **O destroy não muda:** a `datadog` continua caindo primeiro

## Por que assim

- **A `datadog` não lê nada da `addons`.** A fila entre as duas existia para uma falha no Datadog não segurar o ambiente (0065). Lado a lado, uma falha nela também não para a `addons`
- **Sobra tempo.** Nas duas últimas subidas completas, a `addons` levou 1 min 50 s e 2 min 13 s, e a `datadog`, 31 s e 35 s
- **É a mudança menor:** uma linha na esteira e três itens numa lista. O chart dos serviços fica como está

## Alternativas descartadas

**Um segredo que pode faltar.** Era o previsto na 0105: a IA funcionaria sem os traces até a chave chegar. Pediria uma opção nova no chart base, usado por todos os serviços, e deixaria o `aiops-service` com defeito no Argo CD por cerca de 1 min toda manhã. Foi a primeira proposta, e o usuário pediu para ver outras.

**O serviço buscar a chave sozinho no Secrets Manager.** Foge do padrão do projeto, em que todo segredo chega pelo External Secrets, e dá ao serviço mais uma permissão na AWS.

**Uma chave que não morre à noite.** É a mais robusta, porque a chave existiria sempre. Mas pede uma stage nova só para ela, e a chave valeria também com o ambiente desligado.

## Consequências

- **Sem a chave, a IA inteira não sobe,** e não só os traces. O Slack e o PagerDuty continuam avisando. E, com o Datadog fora, 6 dos 8 alertas que acordam a IA já não chegariam
- **Os monitores nascem uns 2 min mais cedo,** antes de o cluster mandar dados. Em 25/12, o primeiro dado chegou 3 min 30 s depois do monitor, e nada disparou (0065). O intervalo agora será maior
- **O ambiente fica pronto uns 40 s antes**
- **Se um dia a `datadog` precisar de algo da `addons`,** a fila volta

## O que esta decisão não resolve

- **Se a folga se confirma numa subida completa,** sem alarme falso. A prova é a próxima manhã

## Onde aprofundar

- [*Using jobs in a workflow*](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs), no GitHub: como o `needs` define o que espera e o que roda junto.
- [*Sync Phases and Waves*](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/), no Argo CD: a ordem em que os recursos são aplicados, e por que um defeito para os seguintes.
