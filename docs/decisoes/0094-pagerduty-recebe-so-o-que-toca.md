# 0094 — O PagerDuty recebe só o que toca, e toca a cada 5 minutos

**Status:** aceita · **Domínio:** ITSM · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 30/12, na falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)), o celular tocou às 9h56 e o incidente foi assumido às 9h57. Falta ver o segundo toque, a volta em 30 min e o fechamento em 4 h

> Muda em parte a [0084](0084-severidade-por-impacto-e-urgencia.md), que mandava também o SEV3 para o PagerDuty. Responde, da [0092](0092-pagerduty-em-stage-propria-fora-do-destroy.md), em quanto tempo ele fecha um incidente esquecido.

## Contexto

São 3h da manhã, e as doações começam a dar erro. O celular toca uma vez, e ninguém acorda. Quando ele toca de novo?

No ToggleMaster, tocava [a cada 15 min, três vezes](https://github.com/fiap-tech-challenge-devops/togglemaster-iac/blob/main/pagerduty/main.tf). Aqui, um SEV1 pede alguém em 5 min e o serviço de volta em 15 (0084). No ritmo de lá, o segundo toque só viria quando esse prazo acabasse.

Há também o SEV3, como uma lista de voluntários lenta. Pela 0084, ele iria para o PagerDuty, avisaria uma vez e esperaria a manhã. Só que avisar sem insistir pede a urgência baixa, um recurso que [a conta precisa ter](https://registry.terraform.io/providers/PagerDuty/pagerduty/3.38.0/docs/resources/service) e que o plano gratuito pode não trazer.

## Decisão

| # | Decisão |
|---|---|
| **Z1** | **O PagerDuty recebe só o que toca:** as 9 situações de SEV1 e SEV2. As 8 de SEV3 avisam só no Slack, onde já ficavam as de SEV4 |
| **Z2** | **Ele toca a cada 5 min até alguém assumir, no máximo 10 vezes.** De plantão fica uma pessoa só, o usuário |
| **Z3** | **Assumido e não resolvido, volta a tocar em 30 min. Com 4 h, o incidente fecha sozinho.** Os dois tempos são os do ToggleMaster |
| **Z4** | **A mensagem do alerta mostra o nível,** de SEV1 a SEV4 |

## Alternativas descartadas

**O SEV3 no PagerDuty, com urgência baixa, como na 0084.** Lá ficaria registrado quem assumiu e quando. Mas pede dois serviços, duas chaves e um recurso que a conta pode não ter, para dar um aviso que o Slack já dá. Pode entrar depois, sem refazer nada do que for feito agora.

**O SEV3 tocando como os outros.** Um serviço só, com tudo registrado. Mas acordaria alguém por causa de uma lista lenta, e a 0084 existe para evitar isso.

**A cada 15 min, três vezes, como no ToggleMaster.** Incomoda menos. Mas quem não ouvir o primeiro toque perde o prazo do SEV1.

## Consequências

- **O SEV3 depende de alguém ver o Slack.** O aviso chega uma vez, então as notificações do `#alertas` precisam estar ligadas no celular. Quem pegar o caso anota a hora, como diz a [0091](0091-mttr-sai-do-registro-de-cada-incidente.md)
- **O SEV2 toca no ritmo do SEV1.** Ele tem 15 min para ser assumido, mas o plano gratuito só dá uma política de escalonamento
- **Depois de 50 min, para de tocar.** O incidente segue aberto, e não há outra pessoa para quem passar
- **Uma falha de mais de 4 h fecha no PagerDuty sem ter voltado,** porque o relógio [conta mesmo depois que alguém assume](https://docs.pagerduty.com/incident-management/services/configurable-service-settings#auto-resolution). São 4 vezes o prazo do SEV2. O MTTR não muda: a hora da volta sai das métricas (0091)
- **O incidente que o destroy da noite deixar aberto também fecha nessas 4 h**

## O que esta decisão não resolve

- **Onde fica o token do PagerDuty.** O Terraform precisa dele para criar o serviço e para ligar o Datadog à conta

  > 26/12/2026 — respondido pela [0095](0095-datadog-abre-e-fecha-incidente-por-webhook.md): só na stage `pagerduty`. O Datadog não recebe o token, e abre e fecha o incidente por webhook, com a chave da integração.

- **Por onde o celular toca:** aplicativo, SMS ou ligação. É uma [escolha no perfil](https://docs.pagerduty.com/account-admin/user-profile/notification-rules) de quem está de plantão, e não passa pelo Terraform
- **Como o nível entra na mensagem.** Fica para quando o código for escrito

  > 26/12/2026 — no Datadog, é a primeira palavra do texto e do título do incidente: `SEV1 · Mais de 10% das respostas…`. No Grafana, vale o mesmo desde 27/12 ([gitops #36](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/36)).

## Onde aprofundar

- [*Escalation Policies*](https://docs.pagerduty.com/incident-management/schedules/escalation-policies), na ajuda do PagerDuty: a política se repete até nove vezes, e com a primeira são dez.
- [*Configure your Slack notifications*](https://slack.com/help/articles/201355156-Configure-your-Slack-notifications): como fazer um canal só avisar no celular.
