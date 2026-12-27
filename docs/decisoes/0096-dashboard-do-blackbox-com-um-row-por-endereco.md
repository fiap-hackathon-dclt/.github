# 0096 — Dashboard do Blackbox, com um row por endereço testado

**Status:** aceita · **Domínio:** Observabilidade · **Data:** 27/12/2026 · **Fase:** 5 · **Validação:** validada em 27/12. Num Grafana de teste com os dados do cluster, duas sondas selecionadas mostraram dois rows, e uma mostrou um. Depois do [PR #37](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/37), o Grafana do cluster carregou o arquivo: passou de 26 para 27 dashboards

## Contexto

As sondas do Blackbox ([0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md)) já tinham alerta, mas nenhuma tela. Para saber por que uma delas falhou ou ficou lenta, era preciso escrever a consulta à mão.

O usuário pediu um dashboard a partir de um que já existe no Grafana Labs, com o endereço escolhido por variável. Dá para escolher vários, e cada um aparece num row próprio.

## Decisão

| # | Decisão |
|---|---|
| **K1** | **A base é o [7587 do Grafana Labs](https://grafana.com/grafana/dashboards/7587),** refeito com os painéis atuais, e como código, no molde dos outros dois ([0066](0066-dashboard-sre-com-cinco-paineis-por-slo.md)) |
| **K2** | **Um seletor de endereço, com um, vários ou todos.** Cada selecionado ganha um row, que se repete sozinho |
| **K3** | **O seletor filtra pelo nome da sonda e mostra o nome e a URL.** Uma sonda nova no `values.yaml` aparece sem mexer no dashboard |
| **K4** | **No topo, todos os selecionados juntos:** a situação ao longo do tempo e o tempo de resposta |
| **K5** | **Em cada row, seis números e um gráfico.** Situação, disponibilidade no período, código HTTP, resposta (p95), DNS e prazo do certificado; e o tempo separado em DNS, conexão, TLS, espera e transferência |

## Por que assim

- **Pelo nome, e não pela URL:** as duas sondas de hoje chamam o mesmo endereço, com critérios diferentes ([0085](0085-um-incidente-por-falha.md)). Pela URL, elas virariam um row só, com os dados misturados
- **Painéis refeitos:** o 7587 é de 2018 e usa dois tipos de painel que o Grafana aposentou
- **O tempo em etapas mostra onde está a lentidão.** Na manhã de 27/12, os picos de 80 a 160 ms foram quase todos DNS, e não a aplicação
- **A linha do total sobre as etapas:** numa sonda que estoura o tempo limite, as etapas podem somar pouco. A distância entre a linha e as áreas mostra o tempo perdido

## Alternativas descartadas

**Importar o 7587 como está.** Os painéis são antigos, e ele não mostra disponibilidade nem histórico de quedas.

**O [14928](https://grafana.com/grafana/dashboards/14928), mais novo.** Já usa os painéis atuais, mas não repete o row por endereço, que era o pedido.

**Seletor pela URL.** É o que o 7587 faz. Misturaria as duas sondas.

**Manter a versão do HTTP e o "SSL sim ou não".** Estão no original. O prazo do certificado já mostra que há SSL, e a versão do HTTP não muda nenhuma ação.

## Consequências

- **Hoje aparecem dois rows com a mesma URL,** porque só o `/donations/health` é testado
- **A disponibilidade daqui não é a do SLO.** Ela conta sondas, e não requisições de usuários, e inclui os minutos de subida: em 27/12, 2 minutos de falha deixaram 93,67% em pouco mais de meia hora
- **Hora com o ambiente desligado não conta** ([0091](0091-mttr-sai-do-registro-de-cada-incidente.md)): sem sonda, não há dado
- **O 503 aparece como "no ar" na `donation-caminho`,** porque a aplicação respondeu. A descrição do painel avisa

## O que esta decisão não resolve

- **Quais outros endereços testar,** e se a falha deles deve chamar alguém

  > 27/12/2026 — respondido pela [0097](0097-uma-sonda-de-health-por-microsservico.md): o `/health` dos quatro microsserviços, por dentro do cluster, e nenhum chama ninguém. O dashboard passou de dois para seis rows.

- **Por que o DNS demora nesses picos.** Não foi investigado

## Onde aprofundar

- [Repetir painéis e rows](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/create-dashboard/#configure-repeat-options), no Grafana: o `repeat` ligado a uma variável.
- [`query_result`](https://grafana.com/docs/grafana/latest/datasources/prometheus/template-variables/), nas variáveis do Prometheus: a consulta que monta a lista com nome e URL.
