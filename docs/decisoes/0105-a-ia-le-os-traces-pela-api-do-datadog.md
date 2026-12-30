# 0105 — A IA lê os traces pela API do Datadog, com uma chave que só lê

**Status:** aceita, exceto em como a chave chega ao serviço, superada pela [0106](0106-datadog-ao-lado-da-addons.md) · **Domínio:** AIOps · Observabilidade · Segurança · IaC · **Data:** 28/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. Em 28/12, às 11h39, num alerta de teste, a IA leu os traces quatro vezes de dentro do cluster, e os números que citou batem com os do Datadog. Em 30/12, na falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)), os traces serviram para descartar o banco e a fila: 0 falhas em 104 amostras de cada

> Responde como ler o Datadog, em aberto desde a [0099](0099-perguntas-fixas-e-depois-a-ia-livre.md).

> **28/12/2026, superada em parte pela [0106](0106-datadog-ao-lado-da-addons.md).** Caiu: a chave opcional, num segredo separado. Ela entra na lista que o serviço já tem, e a stage `datadog` passa a rodar antes de o cluster pedir por ela. Continua valendo: ler pela API, os dois passos e a chave que só lê.

## Contexto

As métricas dizem à IA que um serviço está lento ou com erro. O trace diz em qual etapa. Esta é uma doação real de 28/12, às 8h26:

| Serviço | Etapa | Tempo |
|---|---|---|
| `donation-service` | Atende o pedido e grava no PostgreSQL | 1,6 ms |
| `donation-service` | Manda para a fila | 5,3 ms |
| `analytics-service` | Processa a mensagem, com as três etapas abaixo | 37,4 ms |
| | Pergunta a causa ao `ngo-service` | 6,1 ms |
| | Grava o total no DynamoDB | 26,6 ms |
| | Apaga a mensagem da fila | 4,5 ms |

A fila e o DynamoDB não estão nas métricas que a IA usa. Na falha do `volunteer-service` em 24/12 ([desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md)), o trace mostra a etapa que quebrou, a consulta ao DynamoDB, e o motivo, acesso negado.

Os traces só existem no Datadog.

## Decisão

- **O serviço lê os traces pela API do Datadog.** Como nas outras fontes, a IA pede e o nosso código consulta ([0103](0103-os-guardrails-da-ia-ficam-no-codigo.md))
- **São dois passos, como na 0099.** Uma pergunta fixa: quanto cada etapa demorou e quantas falharam, agora e 1 h antes do alerta. E uma consulta livre: os traces mais lentos ou com erro de um serviço, até 3, já resumidos
- **O Terraform cria uma chave que só lê traces,** na stage `datadog`, e a guarda no Secrets Manager. Ela nasce e morre com o ambiente
- **A chave é opcional para o serviço, e fica num segredo separado.** Sem ela, a análise sai sem os traces e avisa

> 28/12/2026 — acrescentado ao montar ([PR #26](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/26)): a mensagem do Slack também mostra as etapas com falha, mais lentas ou que sumiram. Vem da pergunta fixa, e por isso sai mesmo com a IA fora.

## Por que assim

- **O nosso código escolhe os campos.** O trace bruto traz o IP e a localização de quem chamou, e isso não pode chegar à OpenAI
- **A permissão é uma só,** a `apm_read`. Se a chave vazar, dá para ler traces até o destroy da noite, e nada mais
- **Nenhum passo manual a mais** a cada conta nova do Datadog

## Alternativas descartadas

**O MCP Server do Datadog,** a preferência da [0032](0032-copiloto-de-troubleshooting-com-ia.md). Traz muitas ferramentas prontas, mas aqui bastam duas consultas. Pediria [mais uma permissão](https://docs.datadoghq.com/bits_ai/mcp_server/setup/) e mais um protocolo para manter, e quem escolheria os campos seria o Datadog.

**Usar a Application key que já existe.** Ela pode tudo: quem a tivesse apagaria os monitores.

**Uma chave só de leitura criada à mão.** Teria a mesma permissão, com mais um passo manual a cada conta nova. É a reserva, se a conta de teste não deixar o Terraform criar a chave.

## Consequências

- **O valor da chave entra no state do Terraform,** como o endereço do Slack ([0093](0093-datadog-chega-ao-slack-por-webhook.md)) e a chave do PagerDuty ([0095](0095-datadog-abre-e-fecha-incidente-por-webhook.md)), e pelo mesmo motivo: ela pode pouco. A Application key que pode tudo continua fora ([0069](0069-terraform-do-datadog-le-as-keys-da-aws.md))
- **O trace serve para explicar, e não para contar.** Em 1 h, o Datadog guardou 2.418 de 5.022 pedidos ao `donation-service`, com [preferência para os lentos e os com erro](https://docs.datadoghq.com/tracing/trace_pipeline/trace_retention/). A taxa de erro continua vindo das métricas
- **De manhã, há um intervalo sem traces.** A stage `datadog` é a última: em 28/12, terminou 43 s depois da `addons`

## O que esta decisão não resolve

- **Se a conta de teste aceita que o Terraform crie a chave.** Só o apply confirma

  > 28/12/2026 — aceita ([PR #47](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/47)).

- **Se a análise melhora de verdade.** Só uma falha real mostra ([0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md))

  > 28/12/2026 — um primeiro sinal, no alerta de teste com a API saudável. A IA achou a etapa mais lenta, a consulta ao PostgreSQL no `ngo-service`, com 75,5 ms de um processamento de 118,6 ms. Viu que uma hora antes já era assim, e respondeu com confiança baixa. A análise levou 23 s e custou US$ 0,003.

## Onde aprofundar

- [*API and Application Keys*](https://docs.datadoghq.com/account_management/api-app-keys/), no Datadog: a diferença entre as duas chaves e o que são os *scopes*.
- [*Trace Retention*](https://docs.datadoghq.com/tracing/trace_pipeline/trace_retention/), no Datadog: quais traces ficam guardados, e por quê.
- [*Spans*](https://docs.datadoghq.com/api/latest/spans/), no Datadog: a API de busca e de agregação que o serviço usa.
