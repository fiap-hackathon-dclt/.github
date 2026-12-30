# 0082 — A falha provocada fica para depois do ciclo de ITSM

**Status:** aceita · **Domínio:** SRE · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. A falha foi provocada com o ciclo de ITSM no ar, e uma só provou o alerta, o chamado e a recuperação. O resultado está na [0108](0108-falha-escondida-numa-funcionalidade-com-flag.md#o-resultado-em-30122026)

## Contexto

Os 12 monitores do Datadog estão no ar desde 25/12, e nenhum disparou ainda. O passo seguinte seria quebrar algo de propósito, para ver os alertas funcionando. A dúvida era se isso precisa ser agora.

Dois fatos pesam:

- **Nenhum alerta chama alguém ainda.** O destino fica para a frente de ITSM ([0060](0060-o-alerta-nasce-onde-o-dado-mora.md)). Hoje, a falha só mudaria a cor das telas
- **Derrubar o `donation-service` gasta o budget do mês inteiro.** A conta, medida em 25/12 às 15h18 (Brasília):

| Medida | Valor |
|---|---|
| Requisições em `/donations`, em 30 dias | 19.880, sem nenhum erro |
| Erros que a meta de 99,9% permite | 19 |
| Ritmo | 12,3 requisições por minuto |
| Tempo fora do ar que acaba com o budget | 1 min 37 s |
| 8 minutos fora do ar | ~99 erros, quase 5 vezes o budget |

## Decisão

**Adiar a falha provocada até o ciclo de ITSM estar configurado.** Foi escolha do usuário, que viu pouco impacto em esperar.

## O que já está levantado

Três falhas testam os alertas **sem gastar budget**. Cada uma é uma linha no `solidarytech-gitops`, desfeita com um revert. Elas saíram da leitura do código e das regras, e os tempos são estimativas.

| Falha | O que muda | Dispara ([0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md)) | Em |
|---|---|---|---|
| `analytics-service` parado | `replicaCount: 0` | T1, doações publicadas e não processadas | 3 a 4 min |
| `volunteer-service` com a tabela errada | `AWS_DYNAMODB_TABLE` | E1, taxa de erro do serviço | 2 a 3 min |
| `donation-service` com a fila errada | `AWS_SQS_URL` | E2, doação que não chegou à fila | ~2 min |

> 26/12/2026 — com o limite novo da [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md), o T1 leva ~5 min, e não de 3 a 4.

> 26/12/2026 — para a IA do Datadog, a [0089](0089-ia-do-datadog-vigia-deploys-e-logs.md) pede uma falha do `volunteer-service` no código, e não na tabela. O E1 dispara do mesmo jeito, e o Watchdog tem uma versão nova para apontar. Ela precisa sair antes de o trial vencer.

A primeira não perde nada, porque a fila guarda as doações. A terceira tem um custo: a doação fica salva, e quem doa recebe 201, mas ela nunca entra nos totais, porque o envio não é refeito.

Os alertas de burn rate ([0062](0062-sete-alertas-do-slo-no-grafana.md)) só disparam com erro ou lentidão no próprio `donation-service`. Essa é a falha que gasta o budget.

## Alternativas descartadas

**Provocar agora as três que não gastam budget.** Levaria cerca de 30 min, com 4 merges. Como o chamado ainda não existe, a mesma falha teria de ser repetida depois.

**Provocar agora um erro no `donation-service`.** Estouraria o budget sem mostrar nenhum chamado.

## Consequências

- **Uma falha só vai provar mais coisas:** o alerta, o chamado, a comunicação e o tempo de recuperação
- **O budget fica mais folgado com o tempo.** Depois de ~106 h de ambiente ligado (~11 dias de 10 h), os mesmos ~99 erros gastariam o budget uma vez, e não quase 5
- **Sete ADRs seguem com a validação parcial:** 0062, 0073, 0074 e de 0078 a 0081
- **Um monitor com defeito só aparece depois.** O maior risco é o E1. O nome da métrica de erro só foi provado no Collector local, e um nome errado o deixaria verde para sempre ([0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md)). Dá para conferir sem falha nenhuma: os 39 erros 5xx do `volunteer-service` em 24/12, por volta das 19h30 (Brasília), precisam aparecer na `trace.http.server.request.errors`

## O que esta decisão não resolve

- **Se a falha vem antes ou depois do microsserviço de AIOps** ([0032](0032-copiloto-de-troubleshooting-com-ia.md)). Repetir a mesma falha sem ele e com ele mediria quanto ele reduz o tempo de recuperação

  > 27/12/2026 — vem depois. O usuário pôs o serviço de AIOps na frente, e é nas falhas provocadas que a IA será avaliada ([0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md)). Só SEV1 e SEV2 a acordam. Das três falhas da tabela, só a do `donation-service` com a fila errada chega a SEV2. As outras duas são SEV3 e testam só o alerta.

- **Como provocar o erro no `donation-service`:** pelo Git ou pelo AWS FIS, que cobra US$ 0,10 por minuto de ação. Uma configuração de banco errada não serve. Pela leitura do código, o pod novo não sobe, e os antigos seguem atendendo

  > 28/12/2026 — pelo Git, com um defeito de propósito numa funcionalidade nova, que se liga e desliga por PR ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)). O AWS FIS ficou de fora.

## Onde aprofundar

- [*The Global Chubby Planned Outage*](https://sre.google/sre-book/service-level-objectives/), no livro de SRE do Google: por que eles derrubam um serviço de propósito quando sobra budget.
- As [ações](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html) e os [preços](https://aws.amazon.com/fis/pricing/) do AWS Fault Injection Service.
