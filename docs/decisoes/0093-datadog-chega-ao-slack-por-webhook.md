# 0093 — O Datadog chega ao Slack por webhook, e não pela integração nativa

**Status:** aceita · **Domínio:** ITSM · Observabilidade · Segurança · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** em parte, em 26/12: as mensagens de teste do Datadog e do Grafana chegaram ao canal. Falta ver o gráfico como imagem ([desafio 0049](../desafios/0049-grafico-do-alerta-chega-como-link.md))

> Responde como o Datadog chega ao Slack, em aberto desde a [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md).

## Contexto

O Slack recebe todos os alertas (0083). No ToggleMaster, o Datadog chegava nele pela [integração nativa](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0028-slack-para-chatops.md), escolhida pelo gráfico dentro da mensagem. Ela dependeu do admin do workspace para funcionar.

Aqui a conta do Datadog é um trial, trocado a cada 14 dias ([0044](0044-conta-do-datadog-trocavel.md)). A integração nativa pede que alguém clique em [*Allow*](https://docs.datadoghq.com/integrations/slack/) a cada conta nova, talvez com o admin junto, e a 0044 não deixa nada à mão no Datadog.

## Decisão

| # | Decisão |
|---|---|
| **S1** | **O Datadog manda as mensagens por webhook,** para um *incoming webhook* de um app nosso no Slack |
| **S2** | **O lado do Datadog fica todo no Terraform,** na stage `datadog`. Numa conta nova, nada é refeito no Slack |
| **S3** | **O Grafana usa o mesmo endereço.** Ele já tem o Slack como [destino](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/configure-slack/), por webhook |

## Por que assim

- **O clique acontece uma vez só,** quando o app é criado no Slack. A troca de conta do Datadog não passa mais por lá
- **O gráfico não decide mais.** O webhook do Datadog tem a variável [`$SNAPSHOT`](https://docs.datadoghq.com/integrations/webhooks/), com o endereço da imagem, e o Slack [mostra a imagem de um link](https://docs.slack.dev/messaging/unfurling-links-in-messages/) sem configuração, desde que a mensagem tenha [até cinco links](https://slack.com/help/articles/204399343-Share-links-and-set-preview-preferences). O endereço da imagem abre sem login

## Alternativas descartadas

**A integração nativa, como no ToggleMaster.** A mensagem vem pronta, com gráfico e botões. Mas pede o *Allow* a cada conta nova: até a entrega, devem ser umas duas trocas.

## Consequências

- **O texto da mensagem é nosso.** Datadog e Grafana podem seguir o mesmo molde
- **A mensagem não tem botões.** Quem assume o incidente faz isso no PagerDuty
- **O endereço do webhook é um segredo:** quem o tem publica no canal. Ele segue a [0040](0040-segredo-digitado-entra-pelo-github.md), do environment `production` para a AWS, e quem usa lê de lá

  > 26/12/2026 — **o endereço entra no state do Terraform,** ao contrário das keys do Datadog ([0069](0069-terraform-do-datadog-le-as-keys-da-aws.md)). No provider 4.35.0, o recurso do webhook não tem um campo que fique fora do state. O que limita o risco, aceito pelo usuário: o state é cifrado, num bucket fechado; quem tem o endereço só consegue publicar no canal; e trocá-lo é apagar o webhook no Slack e criar outro.

- **Cada webhook publica num canal só,** [escolhido na instalação do app](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/)
- **Nem todo alerta do Datadog traz gráfico.** Nos cinco de latência p95 ele nunca vem, porque o Datadog [não gera imagem de percentil](https://docs.datadoghq.com/monitors/notify/#toggle-additional-content). Nesses, a mensagem leva só o link do monitor
- **15 dos 17 monitores mandam mensagem.** Os dois do alerta composto ([0085](0085-um-incidente-por-falha.md)) ficam de fora: a falha que ele acusa já chega pelo monitor de falhas no processamento

## O que esta decisão não resolve

- **Se dá para instalar um app no workspace.** Pode depender do admin, e só o usuário consegue ver

  > 26/12/2026 — deu: o app está instalado, e o endereço, no environment `production`.

- **Quantos canais.** Cada um pede o seu webhook

  > 26/12/2026 — **um só, por enquanto,** como no ToggleMaster. Escolha do usuário: primeiro tudo funcionando, depois os refinamentos. A outra opção eram dois: um com o que vai para o PagerDuty, outro com o que só informa. Com o banco do `donation-service` fora, chegam 4 alertas e só um pede ação, e os dois canais os separariam. O dia a dia não pede isso: desde 24/12, o Datadog só gerou 2 mensagens. Mudar depois custa mais um webhook e um ajuste no código.

- **O texto da mensagem.** Fica para quando o código for escrito

  > 26/12/2026 — **o mesmo começo nos dois:** `[Triggered]` ou `[Recovered]` e o nome do alerta. Embaixo vem o texto que já existe em cada um: no Datadog, o que aconteceu e por onde começar; no Grafana, o resumo. No Datadog, o título leva ao monitor, e o gráfico vem no fim.

## Onde aprofundar

- [*Webhooks*](https://docs.datadoghq.com/integrations/webhooks/), no Datadog: as variáveis que podem ir na mensagem e como esconder uma delas.
- [*Sending messages using incoming webhooks*](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/), no Slack: como criar o app e o que esse tipo de webhook não faz.
