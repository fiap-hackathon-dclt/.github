# 0085 — Um incidente por falha: antes de tocar, o alerta filho confere o pai

**Status:** aceita · **Domínio:** ITSM · SRE · Observabilidade · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 25/12, no cluster, as duas sondas responderam 1 e os 8 alertas carregaram. No Datadog, o composto nasceu sem estado e ficou em OK depois de uma correção ([desafio 0045](../desafios/0045-composto-sem-estado.md)). Em 30/12, na primeira falha provocada, um alerta só abriu dois incidentes, porque dois avisos chegaram fora de ordem ([desafio 0056](../desafios/0056-segundo-incidente-depois-da-volta.md)). Faltam as falhas em que o pai e o filho disparam

> Responde como evitar dois chamados pela mesma falha, em aberto desde a [0060](0060-o-alerta-nasce-onde-o-dado-mora.md). Muda em parte a [0062](0062-sete-alertas-do-slo-no-grafana.md), a [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md) e a [0084](0084-severidade-por-impacto-e-urgencia.md).

## Contexto

São 3h da manhã, e o banco do `donation-service` cai. O telefone toca duas vezes: o Datadog acusa erro no serviço, e a sonda do Grafana diz que não dá para doar. O problema é um só, mas são dois incidentes, e a pessoa não sabe para qual olhar primeiro.

Isso acontece em duas das falhas previstas: a do banco do `donation-service` e a do banco do `ngo-service`. O PagerDuty gratuito não agrupa alertas ([0083](0083-pagerduty-chama-e-slack-recebe-tudo.md)), então o corte tem de vir antes dele.

O usuário já resolvia isso no monitoramento de infraestrutura, com uma hierarquia. O link de internet era o alerta pai, e os servidores atrás dele, os filhos. Se o link caísse, os servidores não disparavam.

## Decisão

| # | Decisão |
|---|---|
| **U1** | **Antes de tocar, o alerta filho confere se o pai já falhou.** Se falhou, o filho vai só para o Slack |
| **U2** | **Na mesma ferramenta, o filho pergunta ao pai.** As falhas no processamento (E3) só tocam se o `ngo-service` não deu erro nos últimos 10 min. Quem pergunta é um [monitor composto](https://docs.datadoghq.com/monitors/types/composite/) do Datadog, que dispara pela combinação do estado de outros dois |
| **U3** | **Entre ferramentas, cada alerta olha só o seu trecho.** Uma sonda nova testa o caminho até a aplicação, sem o banco, e toca com 2 min de falha. A sonda de hoje, que inclui o banco, passa de 2 para 15 min e vira um seguro |
| **U4** | **O que escapar se junta à mão no PagerDuty.** Fica o incidente mais antigo, com a severidade mais alta, e os outros não contam no MTTR |

### Quem toca em cada falha

| Falha | Tocariam, pela 0084 | Toca agora |
|---|---|---|
| Banco do `donation-service` fora | E1 dele e sonda | **E1 do `donation-service`** |
| Banco do `ngo-service` fora | E1 dele e E3 | **E1 do `ngo-service`** |
| `ngo-service` sem nenhum pod, ou DynamoDB recusando | E3 | Composto |
| DNS, certificado ou ALB com problema, ou `donation-service` sem nenhum pod | Sonda | Sonda do caminho |
| Fila recusando os envios | E2 | E2 |
| Cluster inteiro fora | Queda total | Queda total |

As siglas são as da [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md). O composto herda o SEV2 do E3, e as duas sondas são SEV1. O PagerDuty passa a receber 17 situações, das quais 9 tocam.

> 26/12/2026 — pela [0094](0094-pagerduty-recebe-so-o-que-toca.md), ele recebe só as 9 que tocam.

## Por que assim

- **A hierarquia já existia em dois pontos.** Com o cluster fora, os 12 monitores ficam quietos, e só a queda total toca (P4 da 0080). E a conta das doações pendentes desconta o que é culpa da fila ou do processamento (G3 da [0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md)). Esta decisão leva a mesma regra aos dois casos que faltavam
- **O pai do composto é um monitor próprio, que não avisa ninguém.** O alerta de erro do `ngo-service` entra e sai quase junto com o filho. Em 6 mil quedas simuladas, usá-lo como pai faria os dois tocarem em 12% a 44% delas. Com um pai mais sensível, de 3% de erro em 10 min, em no máximo 0,2%. A faixa existe porque a documentação não diz com que frequência o composto é reavaliado
- **A sonda do caminho aceita o 503 da aplicação.** Se quem respondeu foi o `donation-service`, o caminho está bom. A página de erro do ALB não conta. Num teste em container, com o Blackbox na versão do cluster, o banco fora derrubou a sonda de hoje e não a nova
- **15 min é o prazo do SEV1 para o serviço voltar.** Se a sonda completa tocar, a falha passou do prazo ou o Datadog não avisou

## Alternativas descartadas

**Deixar os dois tocarem e juntar à mão.** Foi a primeira recomendação, por não pedir código. Mas mantém o problema: às 3h, dois chamados e a dúvida sobre qual é a causa.

**Tudo num composto do Datadog, com a sonda dentro.** A hierarquia ficaria num lugar só. Mas a medida da sonda teria de passar pelo Collector e, sem o Datadog, ninguém seria chamado.

**A sonda se calar pela própria consulta, quando o serviço já dá erro.** Calada, a consulta volta vazia, e a sonda dispara quando não há dado (0062). Também não resolveria o caso do `ngo-service`.

**A mesma chave de incidente nas duas ferramentas.** O PagerDuty juntaria os dois avisos. Mas o primeiro que se recuperasse fecharia o incidente, com a falha ainda aberta no outro.

**Os recursos prontos das ferramentas.** A [inibição](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/inhibition-rules/) do Grafana só enxerga os alertas dele e, na nossa versão, não se cria por arquivo. A [correlação de eventos](https://docs.datadoghq.com/events/correlation/) do Datadog junta, mas não cala, e o provider do Terraform não a cobre. O [agrupamento](https://docs.pagerduty.com/ai-automation/aiops/noise-reduction/alert-grouping) do PagerDuty é pago.

## Consequências

- **O telefone toca uma vez e já diz onde olhar.** Sonda do caminho: DNS, certificado, ALB ou pod. Erro no `donation-service`: aplicação ou banco
- **O pai pode esconder um segundo problema.** Enquanto o `ngo-service` falha, e por ~11 min depois, outra falha no processamento aparece no Slack, mas não toca
- **Com o Datadog fora, a queda do banco toca em 15 min, e não em 3.** No tráfego de 25/12, são ~100 doações recusadas a mais
- **Mais peças para manter:** o Datadog passa de 13 para 15 monitores, e o Grafana, de 7 para 8 alertas
- **A hierarquia fica pequena de propósito.** O Google conta [sucesso limitado](https://sre.google/sre-book/monitoring-distributed-systems/) com hierarquias complexas de alertas, porque a infraestrutura dele muda sempre, e só as usa nas partes mais estáveis. Aqui é um par só, e a dependência está fixa no código. Se surgirem outros, vale rever

## O que esta decisão não resolve

- **O banco que trava em vez de recusar.** Tocam o erro e a lentidão do `donation-service`, porque as consultas ao banco não têm tempo limite. Junta-se à mão
- **A queda que passa de 15 min.** A sonda completa abre um segundo incidente. Também se junta à mão
- **Se juntar incidentes vale no plano gratuito.** A [documentação](https://docs.pagerduty.com/incident-management/incidents/edit-incidents) não diz. Precisa ser conferido no primeiro teste
- **As duas sondas no mesmo incidente.** Com o DNS fora por mais de 15 min, as duas disparam. Elas precisam ir no mesmo grupo de notificação do Grafana, na etapa dos destinos
- **O `ngo-service` que não subiu nenhuma vez no dia.** Os monitores nascem com o ambiente, e a documentação avisa que um monitor precisa ter avaliado algum dado antes de reagir à [falta dele](https://docs.datadoghq.com/monitors/configuration/#no-data). O pai pode ficar sem estado, e o composto, sem tocar. Precisa de teste
  > **25/12/2026:** o pai passou a somar um zero que vem do `analytics-service`, e assim tem valor mesmo sem o `ngo-service` ([desafio 0045](../desafios/0045-composto-sem-estado.md)). O teste continua faltando.
- **O alarme falso na subida do ambiente,** aberto na 0062. Agora ele é da sonda do caminho
  > **26/12/2026:** respondido pela [0086](0086-carencia-na-sonda-e-nao-existe-mais-curto-no-dns.md), com uma carência de 10 min na sonda e um "não existe" de 1 min no DNS.

## Onde aprofundar

- Os [casos de uso do monitor composto](https://docs.datadoghq.com/monitors/guide/composite_use_cases/) no Datadog, com o "um sem o outro" (`a && !b`) usado aqui.
- [*Monitoring Distributed Systems*](https://sre.google/sre-book/monitoring-distributed-systems/), no livro de SRE do Google: sintoma e causa, e por que um chamado tem de ser simples.
- A [inibição do Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/#inhibition), a mesma ideia no mundo Prometheus.
- Os [módulos do Blackbox](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/CONFIGURATION.md): os códigos aceitos e a conferência do corpo da resposta.
