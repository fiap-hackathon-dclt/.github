# 0080 — Cada alerta tem um papel: chamar alguém na hora ou só informar

**Status:** aceita, exceto no papel de 10 situações, superada pelas [0084](0084-severidade-por-impacto-e-urgencia.md) e [0085](0085-um-incidente-por-falha.md) · **Domínio:** SRE · Observabilidade · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 25/12, os 7 alertas do Grafana ganharam o rótulo do papel no cluster ([PR #30](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/30)): 6 informam, e a sonda chama. Falta conferir a tabela das falhas com uma falha provocada

> Responde a pergunta dos vários alertas para a mesma falha, em aberto desde a [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md).

> **25/12/2026, superada em parte pela [0084](0084-severidade-por-impacto-e-urgencia.md).**
> - **O que caiu:** todo crítico chamar na hora (P2) e todo aviso só informar (P3). Com a severidade, 7 críticos avisam uma vez e esperam a manhã, e 2 avisos passam a ir para o PagerDuty: o de erro no `donation-service`, que toca, e o de envio à fila, que não toca.
> - **O que continua valendo:** a queda total, a sonda e os outros 5 críticos tocam na hora; os 6 alertas de SLO só informam; e falta de dado não dispara nenhum dos 12 (P4). Na tabela das falhas, só muda o `analytics-service` parado, que passa a esperar a manhã.
> - **26/12/2026:** pela [0094](0094-pagerduty-recebe-so-o-que-toca.md), o aviso de envio à fila volta a ir só para o Slack.

> **25/12/2026, superada em parte também pela [0085](0085-um-incidente-por-falha.md).**
> - **O que caiu:** as falhas no processamento (E3) chamarem sempre que ficam críticas. Elas só tocam se o `ngo-service` não deu erro. Na tabela das falhas, os dois casos com 2 chamados passam a ter 1.
> - **O que continua valendo:** o papel dos outros alertas, já com as mudanças da 0084.

## Contexto

São 3h da manhã, e o banco do `donation-service` cai. Em 2 a 3 min, disparam cinco alertas sobre a mesma falha:

| Ferramenta | O que o alerta diz |
|---|---|
| Datadog | Mais de 10% das respostas do serviço são erro |
| Grafana | A sonda não consegue doar |
| Grafana | Os erros gastam o budget rápido |
| Grafana | Os erros vazam o budget |
| Grafana | Metade do budget do mês foi consumida |

Nenhum está errado, mas o problema é um só. Isso acontece porque o `donation-service` é o único vigiado pelas duas ferramentas. Ao todo, serão 20 alertas: 7 no Grafana e 13 no Datadog.

A pergunta era: **quais deles devem fazer o telefone tocar?**

## Decisão

| # | Decisão |
|---|---|
| **P1** | **Cada alerta chama ou informa.** Chamar é pedir ação na hora. Informar é deixar uma mensagem para ler depois, analisar e melhorar |
| **P2** | **Chamam:** o crítico dos 12 monitores do Datadog, a queda total do cluster e a sonda |
| **P3** | **Informam:** o aviso dos 12 monitores e os 6 alertas de SLO do Grafana |
| **P4** | **Falta de dado não dispara nenhum dos 12 monitores.** Sem isso, a queda do cluster geraria 13 chamados. Quem cobre esse caso é o monitor de queda total |

No Datadog, o papel é o próprio nível do monitor. No Grafana, é um rótulo em cada alerta.

> 25/12/2026 — o rótulo é `papel`, com o valor `chamar` ou `informar`. O molde dos alertas recusa papel ausente ou com erro de digitação. Sem isso, o alerta que chama iria para o destino de quem só informa, e o erro só apareceria na primeira falha.

## Por que estes papéis

- **É a regra do usuário, a mesma da [0078](0078-limiares-dos-doze-monitores.md):** o Datadog é para agir na hora, e o SLI e o SLO são uma notificação, para analisar e melhorar
- **A sonda é a exceção.** Ela mora no Grafana, mas chama, porque só ela enxerga o caminho de fora: DNS, certificado e ALB
- **Um alerta só não bastaria.** A sonda testa o caminho inteiro, mas só da doação. O Datadog vê os quatro serviços, mas não vê o que está antes deles

## O que muda em cada falha

| Falha | Disparam | Chamam |
|---|---|---|
| Banco do `donation-service` fora | 5: E1, sonda e os 3 de erro do SLO | **2:** E1 e sonda |
| Banco do `ngo-service` fora | 2: E1 e E3 | 2: os mesmos |
| `analytics-service` parado | 1: T1 | 1 |
| Fila recusando os envios | 1: E2 | 1 |
| DNS, certificado ou ALB com problema | 1: sonda | 1 |
| Cluster inteiro fora | 1: queda total. O Grafana cai junto | 1 |
| `GET /donations` lento, em 24/12 | 1: budget de latência | **nenhum** |

Só a última linha aconteceu. As outras saem da leitura das regras e do código, com o banco recusando a conexão. **Se ele ficar mudo, sem recusar,** o request espera, porque o `donation-service` não põe tempo limite nas consultas. Entram também o L1 e os 3 de lentidão do SLO: 9 disparam e 3 chamam.

## Alternativas descartadas

**Tirar os repetidos.** O Datadog deixaria de vigiar erro e latência do `donation-service`. O serviço mais importante ficaria sem monitor ao lado dos traces, onde se procura a causa.

**Todos chamam, e a ferramenta de chamados junta tudo num incidente.** Depende de uma ferramenta que só será escolhida na frente de ITSM. Até lá, seriam cinco toques pela mesma falha.

## Consequências

- **O caso do `GET /donations` informaria, sem acordar ninguém.** A listagem ficou mais lenta ao longo do dia, e a correção era no código, com calma ([desafio 0032](../desafios/0032-get-donations-sem-paginacao.md))
- **Afasta-se do SRE Workbook,** que manda chamar quando o SLO gasta 2% do budget em 1 h ou 5% em 6 h. Com ~690 requisições por hora, ~10 erros em 1 h já disparam o alerta rápido, e é pouco para acordar uma pessoa. Com mais usuários, vale rever
- **Um erro pequeno e constante não chama ninguém.** Só aparece se alguém ler o que os alertas informam

## O que esta decisão não resolve

- **Para onde cada papel vai, e como juntar dois chamados num incidente só:** frente de ITSM. Hoje nenhum alerta toca

  > 25/12/2026 — respondido em parte pela [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md): o que chama vai para o PagerDuty, e o Slack recebe tudo. Juntar os dois chamados segue em aberto.
  >
  > 25/12/2026 — respondido pela [0085](0085-um-incidente-por-falha.md): em vez de juntar, só um toca. O alerta filho confere o pai antes.

- **A sonda dispara toda manhã na subida,** aberto na [0062](0062-sete-alertas-do-slo-no-grafana.md). Como ela chama, precisa ser tratada antes de ligar as notificações

  > 26/12/2026 — respondido pela [0086](0086-carencia-na-sonda-e-nao-existe-mais-curto-no-dns.md): carência de 10 min na sonda, e o DNS esquece um "não existe" em 1 min.

- **A conta do T1.** Para a tabela valer, ele precisa descontar os envios que falharam e contar também os processamentos que falharam. Senão, dispara junto com o E2 e com o E3. Fica para o código dos monitores

  > 25/12/2026 — respondido pela [0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md): a conta é publicadas − recusadas pelo SQS − processadas, com ou sem sucesso.

- **A tabela precisa ser conferida com uma falha provocada**
- **Mudar um alerta disparado o fecha e reabre.** O Grafana zera o estado de toda regra alterada. Em 25/12, a entrada do rótulo fez isso com o de budget de latência: ele voltou a normal às 15h02min20 (Brasília) e disparou de novo 44 s depois. Com as notificações ligadas, seriam um "resolvido" e um chamado novo pela mesma falha. Na sonda, os 2 min de espera recomeçariam do zero. Fica para a frente de ITSM

  > 26/12/2026 — respondido pela [0087](0087-o-mesmo-aviso-uma-vez-por-subida.md): o que chama não se altera enquanto está disparado. Nem sempre o fecha e reabre vira mensagem, porque o Grafana só procura mudanças a cada 5 min.

## Onde aprofundar

- [*Alerting on SLOs*](https://sre.google/workbook/alerting-on-slos/), do SRE Workbook: a diferença entre chamar (*page*) e abrir um ticket.
- [Os golden signals](https://sre.google/sre-book/monitoring-distributed-systems/), no livro de SRE do Google: as perguntas para saber se um chamado merece existir.
- As [variáveis de notificação](https://docs.datadoghq.com/monitors/notify/variables/) do Datadog, que separam crítico de aviso na mesma mensagem, e os [rótulos dos alertas](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rules/annotation-label/) do Grafana.
