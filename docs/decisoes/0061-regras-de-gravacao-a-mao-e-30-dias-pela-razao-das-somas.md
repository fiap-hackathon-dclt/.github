# 0061 — Regras de gravação escritas à mão, e os 30 dias pela razão das somas

**Status:** aceita · **Domínio:** SRE · Observabilidade · GitOps · **Data:** 18/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 20/12, as 11 regras rodaram sem erro nas duas réplicas do Prometheus, e as 11 séries apareceram no Thanos Query. Falta a conta dos 30 dias, que chega com o dashboard

## Contexto

A conta de cada SLI da [0059](0059-slis-e-slos-do-donation-service.md) é uma expressão PromQL comprida, que se repetiria em cada painel e em cada alerta. Se alguém corrige um filtro num lugar e esquece outro, o dashboard e o alerta passam a medir coisas diferentes.

Uma **regra de gravação** guarda a conta uma vez só. O Prometheus executa a expressão a cada ciclo e grava o resultado como uma série nova, com nome. O `remote_write` já leva essa série ao Thanos ([0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md)).

A regra roda **dentro do Prometheus**, sobre os dados que ele guarda:
- `emptyDir`, com retenção de 24 h;
- o cluster fica no ar ~10 h por dia.

Uma janela de 30 dias calculada ali enxergaria só o dia.

## Decisão

| # | Decisão |
|---|---|
| **P1** | **`PrometheusRule` escrita à mão**, num chart próprio, `platform/observability/slo/`, no gitops. O Prometheus já seleciona regras de qualquer release (`ruleSelectorNilUsesHelmValues: false`) |
| **P2** | **11 regras de gravação:** a razão de cada SLI em 5 min, 30 min, 1 h e 6 h (8 regras), mais as contagens de 5 min de total, erros e lentas (3 regras) |
| **P3** | **Nenhuma janela de 1 dia ou mais roda no Prometheus.** Ela gravaria no Thanos, como se fosse o mês, um número calculado só com o dia |
| **P4** | **Os 30 dias são a razão das somas, calculada pelo Grafana no Thanos Query:** `sum_over_time(erros_5m[30d]) / sum_over_time(total_5m[30d])`. O budget restante é `1 − razão ÷ (1 − meta)`. Cada requisição pesa o mesmo, que é a definição de um SLO por requisições |

## Alternativas descartadas

**Sloth CLI (v0.16.0).** O pacote que ele gera sempre traz janelas de 1 dia, 3 dias e 30 dias, executadas no Prometheus. Pela documentação, a de 30 dias é `sum_over_time(slo:sli_error:ratio_rate5m[30d]) / count_over_time(…)`. Aqui, isso seria "desde que o pod subiu hoje", gravado como verdade. Os alertas que ele gera seriam desligados, porque os nossos ficam no Grafana, e o arquivo gerado iria para o Git, o mesmo incômodo da [0058](0058-chart-do-thanos-baixado-como-os-outros.md).

**Controller do Sloth.** Não deixa arquivo gerado no Git, mas acrescenta um componente e tem o mesmo problema das janelas longas.

**Thanos Ruler.** Ele existe no kube-prometheus-stack 94.4.2 (`thanosRuler`, desligado) e avaliaria as regras longas contra o Query. Seria mais um componente, com estado próprio, que morre no destroy.

**Sem regras de gravação.** A conta do SLI se repetiria em cada painel e em cada alerta, e os 30 dias leriam os buckets crus do período.

**Média das razões** (`avg_over_time` da razão de 5 min). Cada fatia pesa o mesmo, tenha 60 ou 600 requisições. Exemplo: uma fatia normal (60 requisições, 0 erros) e um pico (600 requisições, 60 erros) dão 5% pela média e 9,1% pela razão das somas. Os picos imprevisíveis do enunciado ficariam com o peso diminuído.

**Direto do contador cru** (`increase(…[30d])`). É exato, mas repete a conta do SLI no dashboard e é mais pesado.

## Consequências

- Os nomes das séries seguem uma convenção nossa, e o dashboard pronto do Sloth não serve
- Nas primeiras horas de cada dia, a janela de 6 h enxerga menos de 6 h, como qualquer serviço recém-ligado
- As duas réplicas do Prometheus gravam as mesmas séries, e o Query deduplica as duas pelo `prometheus_replica`
- Os 30 dias são ~300 h de dados, e as horas desligadas não entram na conta

## O que esta decisão não resolve

- Se o Prometheus ganhar disco e uma retenção maior, as janelas longas no Prometheus, e com elas o Sloth, voltam a ser opção
- Os nomes e as expressões exatas ficam para o código
  > 20/12/2026 — respondido no código, em `platform/observability/slo/`. As três "contagens" da P2 são gravadas como **taxa** (requisições por segundo na janela de 5 min): é a mesma conta dividida por 300 s, e a razão das somas não muda. O grupo roda a cada 30 s fixos, então `sum_over_time(taxa) × 30` devolve o número de requisições.
- **O primeiro erro de cada série não é contado.** O `rate` precisa de um valor anterior, e uma série de 5xx (por pod, método e código) já nasce valendo 1. No teste com o `promtool`, 1 erro virou 0 e 3 viraram 2. O SLI fica um pouco otimista. O contorno em PromQL, somar a série recém-nascida, contaria erros antigos como novos a cada reinício do Prometheus. O limite fica aceito

## Onde aprofundar

- As [regras de gravação do Prometheus](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).
- O [*Implementing SLOs*](https://sre.google/workbook/implementing-slos/), do SRE Workbook.
- O [exemplo sem alertas do Sloth](https://sloth.dev/examples/default/no-alerts/), que mostra todas as regras geradas, inclusive a de 30 dias.
