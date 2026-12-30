# 0104 — O Datadog acorda a IA por um workflow

**Status:** aceita · **Domínio:** AIOps · IaC · Observabilidade · Segurança · **Data:** 28/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. Em 28/12, às 8h22, um alerta de teste do monitor de erro do `donation-service` percorreu o caminho todo, com os seis campos preenchidos, e a análise chegou ao Slack 1 min 44 s depois do disparo. Em 30/12, os três avisos de um alerta real passaram, na falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md))

> Supera em parte a [0100](0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md), em como o Datadog publica no tópico.

## Contexto

Seis dos oito alertas graves nascem no Datadog, fora da nossa AWS. A 0100 já tinha decidido que eles publicariam no mesmo tópico do Grafana, pela integração pronta do Datadog com o SNS. Na hora de montar, apareceram dois problemas nela:

- **O formato da mensagem não está na documentação.** O `aiops-service` espera seis campos certos, como nome, severidade e serviço
- **Ela pede [mais acesso do que precisa](https://docs.datadoghq.com/integrations/amazon-sns/):** listar todos os tópicos e todas as métricas da conta, além de publicar

## Decisão

```
monitor SEV1 ou SEV2 ─→ workflow do Datadog ─→ role na AWS ─→ SNS ─→ fila ─→ KEDA
                        (um passo só)         (só publica)
```

- **Um workflow do Datadog, com um passo, publica no nosso tópico.** Os seis monitores graves o chamam, só quando disparam
- **A mensagem é a mesma do Grafana,** campo por campo

  > 30/12/2026 — o campo `inicio` levava a hora em que o workflow publicava. Agora leva a hora do aviso que chamou a IA ([PR #60](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/60)), provado num alerta de teste. Não é a hora em que o alerta abriu: quatro dos seis monitores têm antes um aviso leve, que não chama a IA e pode durar horas. O limite é um SEV2 que só vire SEV1 depois de mais de 1 h: o "1 hora antes" da análise cai dentro da falha.

- **O Datadog entra na AWS por uma role, sem chave guardada nele.** Ela só publica neste tópico e só usa a chave que o cifra
- **Tudo fica na stage `datadog`** ([0065](0065-stage-datadog-e-monitor-de-queda-total.md)): nasce e morre com os monitores

## Por que assim

- **Nós escrevemos a mensagem.** O serviço não precisa de um segundo leitor, só para o Datadog
- **A permissão é a menor possível.** Testada antes, no simulador da AWS: publicar no nosso tópico passa, e em outro é negado
- **Nenhum endereço aberto na internet,** como a 0100 pedia

## Alternativas descartadas

**A integração pronta com o SNS,** o que a 0100 previa. Além dos dois problemas acima, o Datadog acha o tópico numa busca periódica, sem prazo informado. O nosso tópico é recriado toda manhã.

**Um webhook com o API Gateway na frente.** Usaria o mecanismo que já leva os alertas ao Slack e ao PagerDuty ([0093](0093-datadog-chega-ao-slack-por-webhook.md) e [0095](0095-datadog-abre-e-fecha-incidente-por-webhook.md)). Mas abriria um endereço público, que a 0100 evitou. Ficou como reserva, caso a conta de teste do Datadog não aceitasse workflows. Ela aceitou.

## Consequências

- **Há um passo manual a cada conta nova do Datadog.** Por padrão, uma Application key [não cria workflow nem conexão](https://docs.datadoghq.com/account_management/api-app-keys/): é preciso liberar a chave na tela antes de aplicar. Sem isso, a stage falha, e a maioria dos monitores não nasce. O passo está no [README do IaC](https://github.com/fiap-hackathon-dclt/solidarytech-iac#readme)
- **O Datadog tem uma entrada na nossa AWS.** A conta dele atende todos os clientes, e é um código próprio da nossa conexão, o `external_id`, que impede outro cliente de usar a nossa role
- **O contrato da mensagem vive em três lugares:** no Grafana, no workflow e no serviço. Mudou um campo, mudam os três
- **O validador do Datadog não pega campo sem preencher.** O primeiro teste chegou com os nomes dos campos no lugar dos valores ([desafio 0052](../desafios/0052-workflow-do-datadog-nao-preenche-os-campos.md)). Mudança na mensagem só está provada com um alerta de teste
- **O tempo varia com o KEDA.** Os dois testes levaram 46 s e 1 min 44 s. No segundo, 69 s foram só de espera até o pod começar, e a análise levou 15 s

## O que esta decisão não resolve

- **A queda total do cluster.** O Datadog publica o alerta, mas a IA roda no cluster que caiu. A mensagem espera na fila por até 1 h, e quem avisa é o PagerDuty
- **Se um alerta real passa igual.** O teste usou o botão da tela, num só dos seis monitores

  > 30/12/2026 — passa, no monitor de erro do `donation-service`. O workflow começa cerca de 1 min depois do alerta, e a execução que levou à análise durou 40 s.

## Onde aprofundar

- [*Workflow Automation*](https://docs.datadoghq.com/actions/workflows/), no Datadog: o que é um workflow, o que o dispara e o que cada passo recebe.
- [*Connections*](https://docs.datadoghq.com/actions/connections/), no Datadog: como um workflow entra em outro sistema sem guardar a chave no passo.
- [*The confused deputy problem*](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html), na AWS: por que existe o `external_id`.
