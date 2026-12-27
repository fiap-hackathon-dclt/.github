# 0049 — O gráfico do alerta chegou ao Slack como link, e não como imagem

**Onde:** stage `datadog`, no webhook do Slack ([ADR 0093](../decisoes/0093-datadog-chega-ao-slack-por-webhook.md)) · **Data:** 26/12/2026 · **Fase:** 5

## Sintoma

Na primeira mensagem de teste do Datadog, às 18h28, o texto do alerta chegou certo ao canal `#alertas`. O fim da mensagem, não:

- o gráfico veio como o endereço de uma imagem, e não como a imagem;
- antes dele vinham a consulta do monitor e cinco endereços longos: dois do monitor, um para editá-lo, um dos logs e um do evento.

A mensagem do Grafana, mandada em seguida, chegou como esperado.

## Investigação

- **A imagem existe.** O endereço abre sem login e devolve um PNG de 9 KB. O problema não está no Datadog.
- **O webhook não precisa de configuração para isso.** O Slack [mostra a imagem de um link](https://docs.slack.dev/messaging/unfurling-links-in-messages/) também nas mensagens de webhook. Foi o que a ADR 0093 levou em conta.
- **A mensagem tem links demais.** A ajuda do Slack diz que, com [mais de cinco links](https://slack.com/help/articles/204399343-Share-links-and-set-preview-preferences), nenhum abre. A nossa tinha sete: o do título, o do gráfico e os cinco do meio.

## Causa

> 27/12/2026 — **não confirmada.** Com menos links, o gráfico continuou como link. O que está abaixo era a suspeita.

O Datadog acrescenta a consulta e cinco links ao texto de todo monitor. Somados ao título e ao gráfico, eles passam do limite do Slack, que então não abre nenhum.

A página do Slack fala de mensagens em geral, e não de webhook. A prova é a mensagem seguinte, com menos links.

## Solução

No [PR #39](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/39):

- **`notification_preset_name = "show_only_snapshot"`** nos 15 monitores que mandam mensagem. O Datadog deixa de acrescentar a consulta e os cinco links, e mantém o gráfico. Sobram dois links.
- **`include_tags = false`** nos 8 monitores por serviço. O título perde o `on {service:donation-service}`, que repetia o nome do serviço, e passa a começar igual ao do Grafana.

**O preço:** a mensagem perde o atalho para os logs. O título continua levando ao monitor.

**Não bastou.** No teste de 27/12, às 8h39, a mensagem chegou com cinco links, dentro do limite, e o gráfico continuou como link. O excesso de links não era a causa, ou não era a única. O endereço está bom: abre sem login e devolve um PNG de 9 KB.

**Fica para o refinamento,** por escolha do usuário em 27/12: o link basta por enquanto. Para retomar, o próximo teste é mandar o gráfico num campo de imagem da mensagem, em vez de esperar que o Slack abra o link.

## Como verificar

No Datadog, abra um monitor que não seja de latência, clique em *Test Notifications* e mande um *Alert*. No canal, a mensagem traz só o título, o texto e a imagem.

Os monitores de latência p95 nunca trazem gráfico: o Datadog [não gera imagem de percentil](https://docs.datadoghq.com/monitors/notify/#toggle-additional-content).
