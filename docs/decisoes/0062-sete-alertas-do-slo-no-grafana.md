# 0062 — Sete alertas no Grafana: burn rate, consumo do budget e sonda

**Status:** aceita, exceto no tempo da sonda, superada pela [0085](0085-um-incidente-por-falha.md) · **Domínio:** SRE · Observabilidade · **Data:** 18/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 20/12, os 7 alertas carregaram no Grafana do cluster e fizeram 21 avaliações sem falha, todos em "normal". Com dados simulados, num Grafana da mesma versão, cada um disparou e parou quando devia. Em 24/12, dois dispararam no cluster: o da sonda, na subida do ambiente, e o do budget de latência, ao passar de 50%. Em 30/12, na falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)), dispararam os três de erro: os dois de burn rate e o do budget. Faltam os dois de burn rate de latência

> **20/12/2026 — completada na etapa do código, com a aprovação do usuário.** Nenhum limiar mudou. Dois comportamentos foram definidos:
>
> - **O consumo do budget (A3) só vale a partir de 10 mil requisições gravadas**, cerca de 14 h de tráfego. No primeiro dia das regras, 2 requisições lentas já marcavam 16% do budget de latência, e um único erro marcaria 80% do de disponibilidade.
> - **Falta de dado:** a sonda dispara, porque sonda parada é ficar no escuro. Os outros seis não disparam, porque o ambiente nasce vazio toda manhã. O risco de um alerta de SLO ficar mudo por falta de dado é coberto pelo monitor de ausência da [0065](0065-stage-datadog-e-monitor-de-queda-total.md).

> **25/12/2026, superada em parte pela [0085](0085-um-incidente-por-falha.md).**
> - **O que caiu:** a sonda disparar com 2 min de falha (A4). Ela passa a esperar 15, e os 2 min ficam com uma sonda nova, que testa só o caminho até a aplicação. São oito alertas, e não sete.
> - **O que continua valendo:** os 4 de burn rate, os 2 de consumo do budget, os limiares deles e a regra da falta de dado.

## Contexto

A [0060](0060-o-alerta-nasce-onde-o-dado-mora.md) pôs no Grafana os alertas sobre dado do Prometheus. O chart do Grafana (14.7.1, dentro do kube-prometheus-stack 94.4.2) tem um sidecar `alerts`, com o rótulo `grafana_alert`, que provisiona alertas como código. Ele vem desligado.

O SRE Workbook alerta em várias janelas e em vários ritmos de gasto (*burn rate*). Os alertas que acordam alguém são dois:
- 2% do budget gastos em 1 h (14,4×, confirmado em 5 min);
- 5% do budget gastos em 6 h (6×, confirmado em 30 min).

Os de ticket usam 1 e 3 dias. Os números partem de um mês de 720 h de tráfego.

## Decisão

| # | Decisão |
|---|---|
| **A1** | **Sete alertas como código, provisionados pelo sidecar `grafana_alert` e consultando o Thanos Query** |
| **A2** | **4 de burn rate, para cada um dos 2 SLIs:** o rápido, com 1 h **e** 5 min acima de 14,4× (erro > 1,44%, lentas > 14,4%); o lento, com 6 h **e** 30 min acima de 6× (erro > 0,6%, lentas > 6%). A janela curta faz o alerta parar logo depois que o problema passa |
| **A3** | **2 de consumo do budget, um por SLI:** disparam quando 50% do budget de 30 dias foi consumido. São um aviso, o gatilho de uma política de error budget: revisar o que está gastando e segurar mudanças arriscadas. Só existem porque o Thanos guarda o mês |
| **A4** | **1 da sonda:** `probe_success = 0` por 2 min na rota de dependências da [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md). São 4 sondas seguidas a cada 30 s |
| **A5** | **Os limiares do burn rate são os do Workbook, por escolha do usuário.** Fica a **ressalva**: com ~300 h por mês, e não 720 h, 14,4× por 1 h gasta 4,8% do budget, e não 2%. E 6× por 6 h gasta 12%, e não 5%. Os alertas disparam depois de gastar 2,4 vezes mais budget do que o Workbook pretende |
| **A6** | **Sem alertas de ticket (1 e 3 dias).** Essas janelas não rodam no Prometheus ([0061](0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md)) e pressupõem um serviço no ar 24 h |

## Alternativas descartadas

**Recalibrar o burn rate para ~300 h** (6× e 2,5×). Mantém a intenção do Workbook, de gastar 2% e 5% do budget. Foi apresentada e não foi a escolhida.

**Sem o consumo do budget, 5 alertas.** Abriria mão do único alerta que depende dos 30 dias do Thanos.

**Só o mínimo, 3 alertas** (os burn rate rápidos e a sonda). Não pegaria um vazamento lento e constante que nunca chega a 14,4×.

**Budget a 75% ou a 100%.** O primeiro avisa tarde. O segundo só avisa depois de o SLO do mês já ter sido descumprido.

**Sonda a 1 min ou a 5 min.** Com 1 min, um pod reiniciando já gera alarme falso. Com 5 min, uma queda real demora mais para aparecer.

## Consequências

- **Na prática, com ~700 requisições por hora:**
  - o rápido de disponibilidade dispara com ~10 erros em 1 h, e pelo menos um deles nos últimos 5 min;
  - numa janela de 5 min, que tem ~58 requisições, um erro sozinho já dá 1,7%. Quem segura o alarme é a janela longa
- **A medição de 17/12** (0,43% de lentas) fica abaixo de todos os limiares. No ritmo medido, o mês gasta ~43% do budget de latência, e o aviso de 50% pode disparar se o GET continuar piorando

  > 24/12/2026 — disparou às 22:15:30 UTC, com 50,2% do budget consumido. A causa é a prevista: o `GET /donations`, que fica mais lento a cada doação gravada ([desafio 0032](../desafios/0032-get-donations-sem-paginacao.md)). Os de burn rate ficaram quietos, porque o ritmo não passou de 4,6×

- O sidecar de alertas passa a ser ligado nos values do kube-prometheus-stack
- Até a frente de ITSM, o estado aparece só na tela de alertas do Grafana

## O que esta decisão não resolve

- O destino das notificações ([0060](0060-o-alerta-nasce-onde-o-dado-mora.md), F4)

  > 25/12/2026 — respondido pela [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md): os seis de SLO vão só para o Slack; a sonda, para o PagerDuty e para o Slack.

- O que a política de error budget faz quando o aviso dispara: fica para o relatório
- **A sonda dispara toda manhã**, enquanto o ALB e o DNS sobem. Em 20/12, o endereço da API só resolveu ~8 min depois de as aplicações começarem a subir. Precisa ser tratado na frente de ITSM, antes de ligar as notificações

  > 24/12/2026 — medido: a sonda disparou duas vezes na subida, por 1 min e por 3 min, e voltou sozinha. Nas duas, o nome da API não resolvia. Na segunda, o registro já existia no Route 53 havia 7 min. A suspeita é uma resposta negativa guardada em cache de DNS, ainda não provada

  > 25/12/2026 — confirmada em duas subidas: o tráfego sintético pergunta pelo nome antes de ele existir, e o "não existe" fica guardado por 15 min ([desafio 0046](../desafios/0046-dns-guarda-o-nao-existe.md)). O que fazer ainda será decidido

  > 26/12/2026 — respondido pela [0086](0086-carencia-na-sonda-e-nao-existe-mais-curto-no-dns.md): 10 min de carência na sonda do caminho, e o "não existe" do DNS em 1 min.

## Onde aprofundar

- [*Alerting on SLOs*](https://sre.google/workbook/alerting-on-slos/), do SRE Workbook: a derivação dos 14,4× e 6× e a tabela de janelas.
- O [provisionamento de alertas do Grafana por arquivo](https://grafana.com/docs/grafana/latest/alerting/set-up/provision-alerting-resources/file-provisioning/).
