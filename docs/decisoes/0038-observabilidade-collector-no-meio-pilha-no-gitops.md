# 0038 — Observabilidade: Collector no meio, a pilha do ToggleMaster no GitOps e sem disco

**Status:** aceita, exceto em O5, superado pela 0050 · **Domínio:** Observabilidade · GitOps · FinOps · **Data:** 03/12/2026 · **Fase:** 5 · **Validação:** validada em 08/12. Na etapa 2, os traces dos serviços chegaram ao APM do Datadog pelo Collector, e o Flow Map mostrou a doação atravessando três serviços ([0046](0046-instrumentacao-dos-servicos.md)). Em 04/12: as 4 Applications da plataforma ficaram `Synced` e `Healthy`. Métrica, log e trace de teste, enviados por OTLP ao endereço único do Collector, voltaram `HTTP 200`: a métrica apareceu no Prometheus e o log no Loki, e o Prometheus raspa o Collector e o Loki. Nenhum PVC; o Prometheus usa `emptyDir` de 4 Gi e o Loki, de 2 Gi. Medido com a pilha parada: cerca de 970 Mi de memória e 83m de CPU (Prometheus 398 Mi, Grafana 395 Mi, Loki 55 Mi, Collector 49 Mi, o resto 74 Mi)

> **14/12/2026 — superada em parte pela [0050](0050-prometheus-em-duas-zonas-com-thanos.md).** Caiu: a O5 para o Prometheus, que passa a ter duas réplicas com disco e o histórico no S3 pelo Thanos. Continua valendo: a O1 a O4, e a O5 para o Loki.

## Contexto

O enunciado pede, na Fundação, observabilidade "(Prometheus, Grafana, Loki, OTel)" e um APM (Datadog ou New Relic), com tracing distribuído demonstrado. As frentes de SRE e AIOps dependem disso: SLIs e SLOs do `donation-service`, um dashboard de SLO e error budget, e a IA do APM.

Nenhum serviço tem OpenTelemetry. As ADRs [0009](0009-consumidor-da-fila-de-doacoes.md), [0010](0010-consumidor-soma-arrecadacao-por-causa.md), [0013](0013-valor-gravado-no-evento-e-causas-conhecidas-na-metrica.md), [0014](0014-ong-consultada-por-id-e-causa-desconhecida.md) e [0015](0015-processamento-filho-do-trace-da-doacao.md) já decidiram o que instrumentar e deixaram a implementação para esta frente.

O cluster não tem o driver EBS CSI, então nenhum volume persistente é atendido. O ambiente é destruído toda noite ([0033](0033-destroy-agendado-em-duas-tentativas.md)).

O ToggleMaster montou, na Fase 4, um OTel Collector que recebe dos serviços e reparte para o Datadog, o Prometheus e o Loki, mais o Grafana. De lá vieram três lições: instrumentar o código antes de existir o Collector deixou os serviços falhando em laço contra `localhost:4317`; o Prometheus ficou sem disco; e um chart de terceiro só entra no GitOps por um chart "embrulho".

## Decisão

| # | Decisão |
|---|---|
| **O1** | A pilha do ToggleMaster: OTel Collector, Prometheus, Grafana, Loki e Datadog |
| **O2** | Collector no meio: os serviços conhecem um endereço só, e todo o roteamento fica no Collector |
| **O3** | A plataforma antes do código: primeiro o Collector e os destinos, depois a instrumentação |
| **O4** | No `solidarytech-gitops`, em `platform/observability/`, pelo Argo CD, com cada chart de terceiro dentro de um chart "embrulho" |
| **O5** | Prometheus e Loki com `emptyDir` e retenção curta, sem volume persistente |

A frente vai em três etapas, com parada entre elas: a plataforma de telemetria; a instrumentação dos serviços, com o trace distribuído da doação até o `ngo-service`; e a fronteira com SRE e AIOps (SLOs, dashboard, alertas e Watchdog), que fica para a frente de SRE.

## Alternativas descartadas

**Só o Collector e o Datadog.** É mais leve, mas deixa de fora três ferramentas que o enunciado nomeia, e o Grafana é o plano B do dashboard SRE.

**O SDK do Datadog em cada serviço.** Prende o código ao fornecedor e dispensa o OTel, que o enunciado cita.

**Instrumentar o código primeiro.** É o problema que o ToggleMaster viveu.

**`helm_release` na stage `addons`.** O ToggleMaster tirou de lá, e a [0031](0031-stage-addons.md) deixou na `addons` só o que precisa de valores da `infra`.

**Ligar o EBS CSI.** Exige driver, role e StorageClass para guardar dados que morrem no destroy da madrugada, com o risco de volume órfão.

## Consequências

- As métricas e os logs guardados no cluster somem a cada destroy e a cada reinício do pod. O histórico longo fica no Datadog
- Os serviços dependem de um endereço só. Trocar ou acrescentar um destino é mudança no Collector, não no código
- Mais componentes no cluster. O consumo de memória e CPU é medido na etapa 1

## O que esta decisão não resolve

- A conta do Datadog, que será trocada a cada trial de 14 dias
- SLOs, dashboard SRE, alertas e Watchdog: a frente de SRE e AIOps
- O acesso ao Grafana: por port-forward, enquanto a exposição e o domínio estiverem adiados

## Onde aprofundar

As ADRs 0003, 0004, 0005, 0009 e 0022 do [registro do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/tree/main/docs/decisoes), e os desafios 08 e 09 do [`togglemaster-gitops`](https://github.com/fiap-tech-challenge-devops/togglemaster-gitops/tree/main/docs/desafios).
