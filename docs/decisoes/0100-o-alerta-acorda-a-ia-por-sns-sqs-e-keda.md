# 0100 — O alerta acorda a IA por SNS, SQS e KEDA

**Status:** aceita, exceto em como o Datadog publica no tópico, superada pela [0104](0104-datadog-acorda-a-ia-por-um-workflow.md) · **Domínio:** AIOps · Observabilidade · **Data:** 27/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 27/12, às 12h12, uma mensagem de teste publicada no tópico chegou à fila em cerca de 3 s. Às 14h37, outra mensagem percorreu o caminho todo: o KEDA criou o pod, os fatos chegaram ao Slack em 70 s e o pod terminou. Às 15h42, o Grafana do cluster publicou um alerta de teste, e os fatos chegaram em 57 s. Em 28/12, às 8h22, foi a vez de um alerta de teste do Datadog. Em 30/12, um alerta real do Datadog percorreu a rota ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)). Falta um real do Grafana

> **28/12/2026, superada em parte pela [0104](0104-datadog-acorda-a-ia-por-um-workflow.md).** Caiu: o Datadog publicar pela integração que ele já oferece. Quem publica é um workflow dele, com um passo. Continua valendo: o tópico, a fila, o KEDA, o filtro na origem e o envio do Grafana.

## Contexto

O auxiliar ([0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md)) fica desligado enquanto não há incidente. O usuário pediu o KEDA, para não gastar infraestrutura à toa. Mas, desligado, o serviço não tem como receber um alerta: alguém precisa guardar a mensagem até ele subir.

O KEDA já está no cluster, com permissão para ler o tamanho das filas ([0020](0020-keda-na-plataforma.md)). Os alertas graves nascem em dois lugares: dois no Grafana, dentro do cluster, e seis no Datadog, fora dele.

## Decisão

```
Grafana ─┐
         ├─→ SNS ─→ fila SQS ─→ KEDA ─→ liga o serviço ─→ hipótese no Slack
Datadog ─┘                              └─→ termina e desliga
```

- **O Grafana e o Datadog publicam no mesmo tópico SNS,** com a integração que os dois produtos já oferecem
- **Só SEV1 e SEV2 são publicados.** O filtro fica na origem: um SEV3 nem acorda o serviço
- **O serviço roda no nosso cluster**
- **O Slack e o PagerDuty continuam como estão.** O aviso não depende desta fila: ele chega primeiro, e o diagnóstico depois
- **O Grafana entra primeiro, e o Datadog logo depois,** os dois na primeira versão

## Por que assim

- **Nenhum código nosso entre o alerta e a fila,** e nada novo ligado o tempo todo
- **Nenhum endereço aberto na internet.** O Datadog publica pela AWS, sem passar pela nossa allowlist
- **Uma falha no meio não perde o alerta.** A mensagem volta para a fila, e o serviço tenta de novo
- **O Grafana primeiro** prova o caminho com só duas sondas, sem depender de uma integração nova

## Alternativas descartadas

**Um receptor nosso, sempre ligado.** Um pod pequeno receberia o webhook e poria na fila. É mais código para manter, e os IPs do Datadog teriam de entrar na allowlist.

**O Amazon EventBridge,** a ideia da [0032](0032-copiloto-de-troubleshooting-com-ia.md). O Datadog publica nele, mas ele não aparece entre os [destinos do Grafana](https://grafana.com/docs/grafana/latest/alerting/fundamentals/notifications/contact-points/). Seriam dois caminhos.

**Uma Lambda, fora do cluster.** Funcionaria mesmo com o cluster fora do ar. O usuário preferiu manter tudo no cluster neste projeto e rever isso quando o serviço virar produto.

## Consequências

- **O diagnóstico não é imediato.** O KEDA olha a fila [a cada 30 s](https://keda.sh/docs/latest/reference/scaledjob-spec/), por padrão, e depois vem a subida do pod

  > 27/12/2026 — medido: 59 s até o KEDA criar o pod e mais 11 s até o Slack. Na consulta feita 29 s depois do envio, o KEDA ainda viu a fila vazia: a contagem do SQS é aproximada e [pode atrasar](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html). Conte com cerca de 1 min, e não 30 s.

  > 30/12/2026 — o KEDA passou a olhar a cada 5 s ([PR #52](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/52)). Na falha provocada do mesmo dia ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)), essa espera tinha sido de cerca de 30 s. Medido depois da troca, com dois alertas de teste: o Job nasceu 2 s depois do primeiro e 13 s depois do segundo, publicado com a IA já analisando o primeiro. O segundo esperou porque a contagem do SQS só mostrou a mensagem em análise mais de 10 s depois da leitura.

- **O Grafana ganha uma permissão na AWS,** só para publicar neste tópico
- **O Datadog ganha uma integração com a AWS, que hoje não existe.** É uma permissão para uma conta de fora, limitada a publicar neste tópico
- **A volta ao normal também pode chegar na fila.** O serviço precisa reconhecê-la e não analisar

  > 27/12/2026 — o Grafana não a manda para o tópico ([PR #40](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/40)): ela segue só para o Slack. O serviço continua sabendo ignorá-la, porque o Datadog ainda vai entrar.

## O que esta decisão não resolve

- **Se os dois envios funcionam.** Nenhum foi testado

  > 27/12/2026 — o do Grafana funciona ([PR #40](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/40)), com uma role própria e sem chave guardada. O teste foi pelo botão da tela, que fala direto com o destino e manda um alerta de exemplo, sem severidade nem serviço. A rota dos SEV1 e SEV2 foi testada fora do cluster, com os arquivos do PR: as duas sondas chegaram com os seis campos preenchidos. O do Datadog ainda falta.

  > 28/12/2026 — o do Datadog funciona, pelo workflow da 0104. O teste foi pelo botão do monitor de erro do `donation-service`.
- **Se o serviço é um ScaledJob ou um ScaledObject.** A 0020 escolheu o ScaledJob para o importador de relatórios, um caso parecido

  > 27/12/2026 — `ScaledJob`, um pod por mensagem ([PR #39](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/39)). O serviço trabalha e sai, e um `Deployment` o subiria de novo, sem parar. São até 8 pods juntos, um por alerta grave que existe hoje, e 8 min no máximo para cada um, menos que os 10 min em que a fila esconde a mensagem. O KEDA conta só a mensagem que ninguém pegou: no padrão, um pod que morresse no meio faria nascer pods inúteis até ela reaparecer.

  > 30/12/2026 — a conta mudou ([PR #52](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/52)): mensagens na fila ou em análise, menos todos os Jobs de pé. Olhando a cada 5 s, a conta anterior criaria um Job inútil a cada olhada, enquanto a contagem do SQS estivesse atrasada. O preço é o que ela evitava: se o pod morrer no meio, nasce um Job vazio atrás do outro por até 10 min, cerca de 16 pela conta. Eles não chamam a OpenAI, não escrevem no Slack e não gastam tentativa da fila. Mesmo sem falha, algum Job vazio ainda aparece: foi 1 nos dois alertas de teste, contra 3 em três alertas na manhã do mesmo dia.

- **Onde a fila é criada,** e para onde vai a mensagem que falhar várias vezes

  > 27/12/2026 — no `infra`, com o tópico, porque os dois só servem com o cluster no ar ([PR #44](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/44)). Depois de 3 tentativas, a mensagem vai para uma fila separada. E um alerta parado há mais de 1 h é descartado.

- **A troca do período de teste do Datadog,** que deve pedir a integração refeita na conta nova

  > 28/12/2026 — o Terraform refaz a conexão, a role e o workflow na conta nova. Sobra um passo manual, antes de aplicar: liberar a Application key na tela do Datadog (0104).

## Onde aprofundar

- [*Configure Amazon SNS*](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/configure-amazon-sns/), no Grafana: a permissão de publicar e o uso sem chave fixa.
- [*Amazon SNS*](https://docs.datadoghq.com/integrations/amazon-sns/), no Datadog: como um monitor publica num tópico.
- [*Scaling Jobs*](https://keda.sh/docs/latest/concepts/scaling-jobs/), no KEDA: um Job por mensagem, que termina sozinho.
