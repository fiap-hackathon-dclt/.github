# 0095 — O Datadog abre e fecha o incidente no PagerDuty por webhook

**Status:** aceita · **Domínio:** ITSM · Segurança · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 27/12, às 8h39, um alerta de teste do Datadog abriu o incidente e tocou no aplicativo do celular. Em 30/12, num alerta real, ele abriu e fechou sozinho, e a piora para SEV1 ficou no mesmo incidente. Mas um segundo abriu depois da volta. A correção está no ar desde o mesmo dia, e falta prová-la numa falha real ([desafio 0056](../desafios/0056-segundo-incidente-depois-da-volta.md))

> Responde onde fica o token do PagerDuty, em aberto desde a [0094](0094-pagerduty-recebe-so-o-que-toca.md).

## Contexto

São 3h da manhã, o monitor de erro do `donation-service` dispara, e o Datadog precisa chamar o PagerDuty. Lá existem duas chaves:

- **O token da conta** cria, muda e apaga qualquer coisa
- **A chave da integração** só abre e fecha incidentes num serviço

No ToggleMaster, o Datadog recebia as duas, pela integração nativa. O token parecia dispensável, mas [sem ele a integração não se instala](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0033-pagerduty-em-stage-proprio.md).

Aqui, as keys do Datadog ficam fora do state do Terraform ([0069](0069-terraform-do-datadog-le-as-keys-da-aws.md)). Com esse token não daria: o recurso da integração nativa [só o aceita num campo que vai para o state](https://github.com/DataDog/terraform-provider-datadog/blob/v4.35.0/docs/resources/integration_pagerduty.md).

## Decisão

- **O Datadog chama o PagerDuty por webhook, só com a chave da integração.** São dois: um abre o incidente, e o outro fecha

  > 26/12/2026 — **são três.** O que abre virou dois, um por nível, para o título do incidente começar com SEV1 ou SEV2. Cada monitor sabe qual chamar por uma tabela de níveis no Terraform, copiada da [0084](0084-severidade-por-impacto-e-urgencia.md).

- **O token da conta é usado só pelo Terraform, na stage `pagerduty`** ([0092](0092-pagerduty-em-stage-propria-fora-do-destroy.md)). Ele é digitado no environment `production`, vai para a AWS ([0040](0040-segredo-digitado-entra-pelo-github.md)) e é lido de lá sem passar pelo state, como na 0069

## Por que assim

- **O estrago possível é menor.** Quem tem a chave da integração abre e fecha incidentes num serviço. Quem tem o token pode apagar esse serviço, e os incidentes dele somem do relatório (0092)
- **O caminho já existe.** É o mesmo mecanismo do Slack ([0093](0093-datadog-chega-ao-slack-por-webhook.md)), que entregou a primeira mensagem em 26/12
- **O Grafana já trabalha assim.** O [destino PagerDuty](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/pager-duty/) dele só pede a chave da integração

## Alternativas descartadas

**A integração nativa com o token da conta, como no ToggleMaster.** Já provada: em 30/10, um incidente abriu e fechou sozinho lá. Mas deixaria no state um token que pode tudo na conta.

**A integração nativa com um segundo token, só de leitura.** O PagerDuty [permite criar um](https://docs.pagerduty.com/account-admin/api-access-keys). Mas é mais um segredo para digitar, e não se sabe se o Datadog se instala com ele.

## Consequências

- **São dois webhooks porque cada pedido tem de dizer se [abre ou fecha](https://docs.pagerduty.com/developer/send-alert-event).** O Datadog só informa que o alerta disparou ou voltou, com outras palavras, e não converte uma coisa na outra
- **Um código do alerta liga a abertura ao fechamento.** O Datadog [o repete do disparo até a volta](https://docs.datadoghq.com/integrations/webhooks/), e é por ele que o PagerDuty sabe qual incidente fechar

  > 26/12/2026 — **um SEV2 que piora para SEV1 continua no mesmo incidente.** O título não muda, e quem já assumiu não é chamado de novo. O nível novo aparece no Slack.

- **O texto do incidente é nosso,** e o nível do alerta (0094) pode ir no título

  > 26/12/2026 — vai no título. O gráfico fica só no Slack: a queda total não tem um, e o PagerDuty recusa pedido com imagem vazia (erro 400).

- **A chave da integração entra no state,** como o endereço do webhook do Slack e pelo mesmo motivo (0093). Se ela vazar, basta apagar a integração e criar outra
- **Se a chave estiver errada, nada acusa o erro.** O PagerDuty responde 202, de pedido aceito, até a uma chave que não existe (testado em 26/12), e o Datadog [só tenta de novo](https://docs.datadoghq.com/integrations/webhooks/) quando a resposta é um erro 5xx. O celular não toca, e só o Slack avisa. Por isso o teste vem antes de contar com ele

## O que esta decisão não resolve

- **Se ele abre e fecha de verdade.** O *Test Notifications* do Datadog prova a abertura. O fechamento pode ter de esperar a falha provocada ([0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md))

  > 30/12/2026 — abre e fecha. Faltou a volta: na descida de SEV1 para SEV2, o aviso chamou de novo, com o incidente já fechado, e abriu outro. A correção está no ar desde o mesmo dia, pelo [iac#58](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/58) ([desafio 0056](../desafios/0056-segundo-incidente-depois-da-volta.md)).

## Onde aprofundar

- [*Sending an Alert Event*](https://docs.pagerduty.com/developer/send-alert-event), no PagerDuty: os três tipos de pedido (abrir, assumir e fechar) e o código que liga um ao outro.
- [*Webhooks*](https://docs.datadoghq.com/integrations/webhooks/), no Datadog: o que pode ir no pedido e quando ele tenta de novo.
