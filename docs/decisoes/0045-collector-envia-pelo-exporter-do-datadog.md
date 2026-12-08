# 0045 — O Collector envia ao Datadog pelo exporter e pelo connector do Datadog

**Status:** aceita · **Domínio:** Observabilidade · **Data:** 04/12/2026 · **Fase:** 5 · **Validação:** validada em 08/12. O catálogo do APM mostrou o `ngo-service`, o `donation-service` e o `analytics-service` com `env:prod`, tráfego, latência e taxa de erro, e o Flow Map e a lista de spans trouxeram os traces da doação. O `volunteer-service` não apareceu porque não recebeu tráfego na janela de 1 hora, e passa pelo mesmo Collector. Em 04/12: o Collector contrib 0.166.0 subiu com o exporter e o connector do Datadog nos pipelines, o exporter registrou "API key validation successful", e a telemetria de teste foi enviada a `api.datadoghq.com` sem erro no log

## Contexto

A [0044](0044-conta-do-datadog-trocavel.md) deixou toda a parte do Datadog num template do Collector, ligada por `datadog.enabled`. Faltava decidir como o Collector entrega ao Datadog.

O ToggleMaster usou o Datadog Exporter, mais o connector do Datadog, que calcula as estatísticas de APM (hits, erros e latência por serviço) a partir dos traces. Ele entregou APM, trace distribuído e Watchdog com esse desenho.

Ao conferir a documentação em 04/12, apareceu uma mudança: para um Collector gerenciado pelo próprio time, o Datadog **recomenda, para configurações novas**, o exporter OTLP padrão (`otlp_http` para `https://otlp.<site>`), o connector genérico `span_metrics` e o processor `cumulativetodelta`, porque a entrada OTLP do Datadog só aceita métricas delta. O Datadog Exporter e o connector "continuam suportados, e configurações existentes não precisam migrar".

## Decisão

**O Datadog Exporter e o connector do Datadog, como no ToggleMaster.** Nas palavras do usuário: o desenho já funciona bem para este projeto, não há plano de trocar o Datadog, e a funcionalidade foi validada no ToggleMaster.

## Alternativas descartadas

**OTLP padrão com `span_metrics`, a recomendação atual do Datadog.** É mais neutra: trocar de fornecedor viraria trocar endereço e headers. Mas:
- a configuração é bem maior, com cinco pipelines, dimensões, detecção de recurso e conversão para delta separada da que o Prometheus precisa;
- a documentação não deixa claro se as páginas de serviço do APM usam as métricas do `span_metrics`, e elas são item obrigatório da demo;
- não há histórico deste time com ela, e cada conta é um trial de 14 dias.

O ganho principal, a neutralidade, não vale aqui: não há plano de trocar o Datadog.

## Consequências

- O Collector usa a imagem `contrib`, a única que traz o exporter e o connector do Datadog
- As estatísticas de APM chegam no formato que as páginas de serviço e o Watchdog esperam
- Migrar para o OTLP padrão no futuro é trocar o trecho do Datadog num template só ([0044](0044-conta-do-datadog-trocavel.md)) e testar com uma conta no ar

## O que esta decisão não resolve

- As métricas RED também no Prometheus. O `span_metrics` pode alimentar o Prometheus mesmo com o exporter do Datadog, e é uma opção para a frente de SRE

## Onde aprofundar

A [documentação do Datadog sobre o Collector próprio](https://docs.datadoghq.com/opentelemetry/setup/collector_exporter/), com o aviso sobre o Datadog Exporter, e as ADRs 0005 e 0022 do [registro do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/tree/main/docs/decisoes).
