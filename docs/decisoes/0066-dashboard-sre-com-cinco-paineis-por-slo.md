# 0066 — Dashboard SRE com cinco painéis por SLO

**Status:** aceita · **Domínio:** SRE · Observabilidade · GitOps · **Data:** 18/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 20/12, o dashboard carregou no Grafana do cluster sem erro. Com dados reais e com um mês simulado, num Grafana da mesma versão, os 10 painéis mostraram os valores certos, inclusive com o budget estourado. A versão revista, com 8 painéis, passou pelo mesmo teste e, em 24/12, carregou no Grafana do cluster sem erro. A consulta mais pesada não passou do tempo de uma consulta vazia no Thanos, mas só com ~3 h de séries. Falta vê-la com um mês de dados

> **20/12/2026 — revista pelo usuário ao ver o dashboard pronto: quatro painéis por SLO, e o budget mostrado como consumido.**
>
> - **O que caiu:** o painel 3, o budget em requisições, e o "restante" dos painéis 2 e 5.
> - **Por que o painel 3 saiu:** este dashboard diz se o budget está sendo gasto. Descobrir a causa é trabalho de outros painéis. Ele também repetia, em outra unidade, a conta do painel 2.
> - **Por que consumido:** chegar a 100% diz na hora que o budget acabou. Amarelo em 50%, o aviso da [0062](0062-sete-alertas-do-slo-no-grafana.md); vermelho em 100%. Estourado, o número passa de 100% e mostra por quanto. É a mesma conta do alerta de consumo.
> - **O que se perde:** com pouco tráfego, o medidor salta sem explicação na tela. Em 20/12, com ~5.200 requisições gravadas, um único erro gastaria ~19% do budget de disponibilidade.
> - **O que continua valendo:** uma linha por SLO, as fontes de dados e a conta dos 30 dias.

## Contexto

O enunciado pede um dashboard **exclusivamente** com SLO, SLI e error budget, no Grafana ou no APM. Em 14/12, o usuário escolheu o Grafana, como código no gitops.

O sidecar de dashboards do Grafana já está ligado, com o rótulo `grafana_dashboard: "1"`, mas o gitops ainda não tem nenhum dashboard próprio. No ToggleMaster, o dashboard do Grafana era um JSON versionado (0039 de lá).

## Decisão

**Uma linha por SLO (disponibilidade e latência), com cinco painéis cada:**

1. o SLI dos 30 dias comparado à meta;
2. o budget restante, em %, com uma faixa nos 50% do aviso da [0062](0062-sete-alertas-do-slo-no-grafana.md);
3. o budget em requisições, como "X de Y erros permitidos";
4. o burn rate atual em 1 h e 6 h, com as linhas de 14,4× e 6×;
5. o burn-down: o budget restante ao longo do mês.

O dashboard é um JSON num ConfigMap, no chart `slo`, e lê só as séries gravadas da [0061](0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md), pelo Thanos Query. A sonda fica fora, porque não é SLI, SLO nem budget.

## Alternativas descartadas

**O mínimo, com 3 painéis por SLO** (SLI, meta e budget restante). Atende o enunciado ao pé da letra, mas não tem o burn rate nem o burn-down, que explicam por que um alerta disparou.

**O dashboard pronto do Sloth (ID 14348).** Depende dos nomes de série do Sloth, que ficou de fora na 0061.

## Consequências

- **Cada painel responde uma pergunta do ciclo, nesta ordem:**
  - estamos cumprindo?
  - quanto sobra?
  - quanto isso dá em requisições?
  - está piorando agora?
  - como chegamos aqui?
- O painel de budget em requisições deixa o budget concreto para quem não é de SRE
- **Uma mudança feita na tela some no próximo sync:** o dashboard é provisionado, e mudá-lo é um PR no JSON

## O que esta decisão não resolve

- Os dashboards de operação (sonda, k6, Thanos), que ficam fora deste
- Os dashboards extras no Datadog, o "plus" além do enunciado

## Onde aprofundar

- A [0039 do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0039-dashboard-do-grafana-espelhando-o-datadog.md).
- O [*Implementing SLOs*](https://sre.google/workbook/implementing-slos/), do SRE Workbook, sobre como apresentar o budget.
