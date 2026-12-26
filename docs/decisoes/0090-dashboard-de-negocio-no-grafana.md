# 0090 — Dashboard de negócio no Grafana, no lugar de um aviso à diretoria

**Status:** aceita · **Domínio:** ITSM · Observabilidade · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** validada em 26/12. O dashboard abriu certo no Grafana do cluster, depois do [PR #34](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/34). Na prévia, com os mesmos dados, o arrecadado do dia ficou 0,2% atrás da API do `analytics-service`, menos de 1 minuto

## Contexto

O enunciado pede a comunicação aos stakeholders no ciclo de vida do incidente. A primeira proposta foi um canal no Slack para a diretoria, com mensagens sem termo técnico nos incidentes graves.

O usuário recusou: um problema desses deve chegar o mínimo possível na diretoria, e quem fala com ela é o Incident Manager. No lugar do aviso, ele quer dashboards voltados ao negócio.

O dado já existia. Desde a [0010](0010-consumidor-soma-arrecadacao-por-causa.md), o `analytics-service` emite o valor arrecadado por causa, e o Thanos guarda 30 dias.

## Decisão

| # | Decisão |
|---|---|
| **B1** | **A diretoria não recebe aviso de incidente.** Quem fala com ela é o Incident Manager |
| **B2** | **Um dashboard de negócio no Grafana, como código,** no molde do de SLO ([0066](0066-dashboard-sre-com-cinco-paineis-por-slo.md)) |
| **B3** | **Quatro números e dois gráficos.** Arrecadado hoje, doações hoje, valor médio e arrecadado no mês; a arrecadação por minuto contra o dia anterior, e a de cada dia por causa |
| **B4** | **Nada de disponibilidade, erro ou latência nele.** Isso fica no dashboard de SLO e com o plantão |

## Por que assim

- **No Grafana, e não no Datadog:** o histórico precisa durar. A conta do Datadog é um trial de 14 dias, e os dados vão embora com ela ([0044](0044-conta-do-datadog-trocavel.md))
- **Pela métrica, e não pela API do `analytics-service`:** a API é exata, mas a tabela dela some no destroy da noite. No dia seguinte, o total de ontem volta vazio
- **Por minuto, e não por hora:** uma parada de 10 minutos deixaria a barra da hora só 17% menor. Na linha, ela vai a zero
- **O valor de um serviço, a contagem de outro:** as doações vêm do `donation-service`. Assim dá para separar "parou de entrar doação" de "parou de somar"

**Três contas que enganam:**

| Conta | Por quê |
|---|---|
| `increase`, e não o maior valor do dia | O contador recomeça a cada pod novo, e não à meia-noite. Com o ambiente ligado de um dia para o outro, o maior valor traria junto o dia anterior |
| Janela de `10m30s`, e não de `10m` | A métrica muda a cada 60 s e é lida a cada 30 s. Das 13h às 14h de 26/12 entraram R$ 4.568 por minuto: a janela de 10 min mostrou 4.777, e a de 10 min 30 s, 4.546 |
| `offset -1d` na barra de cada dia | Sem ele, o total de 25/12 apareceria em 26/12 |

## Alternativas descartadas

**Um canal da diretoria no Slack.** Foi a primeira proposta, recusada pelo motivo do contexto.

**O mesmo dashboard no Datadog.** Perderia o histórico a cada conta nova.

**Arrecadação por hora.** Era a ideia inicial. Esconderia uma parada curta, que é quando o número mais interessa.

**Arrecadação por ONG.** A métrica só tem o rótulo da causa, e pôr a ONG pede mudança no código. Hoje há duas ONGs, uma por causa, e o gráfico sairia igual.

## Consequências

- **Num incidente, dá para ver quanto deixou de entrar:** é a distância entre a linha do dia e a do dia anterior
- **Se só o `analytics-service` parar, a linha cai sem nenhuma doação perdida.** A fila guarda, e a linha sobe acima do normal quando ele volta. A descrição do painel avisa
- **Dezembro aparece uns R$ 184 mil menor.** A coleta começou em 17/12, com o serviço já rodando, e o `increase` não conta o que veio antes da primeira leitura
- **Os valores são fictícios:** o k6 sorteia de R$ 10 a R$ 200 por doação
- **As datas de todos os dashboards passam a 25/12,** no lugar de 12/25. É uma configuração do Grafana inteiro

## O que esta decisão não resolve

- **Quando o Incident Manager leva um caso à diretoria.** Adiado pelo usuário
- **O desenho do ciclo de vida do incidente,** onde essa comunicação aparece. Será feito à parte
- **O custo por doação,** que cruzaria este dashboard com o gasto da AWS: frente de FinOps, com a ideia da [0067](0067-portal-de-finops-e-aiops-reutilizavel.md)
- **O acesso da diretoria.** O Grafana tem um usuário só, o `admin`, e só abre para IPs liberados

## Onde aprofundar

- [`increase`](https://prometheus.io/docs/prometheus/latest/querying/functions/#increase), no Prometheus: como ele trata o contador que recomeça, e por que o resultado é uma estimativa.
- [*Query options*](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/query-transform-data/#query-options), no Grafana: o `now/d` e o `now/M`, que prendem um painel ao dia ou ao mês, qualquer que seja o período escolhido na tela.
