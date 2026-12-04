# 0025 — O port-forward não alcançava o Collector: os receivers escutavam só no IP do pod

**Onde:** `solidarytech-gitops`, `platform/observability/otel-collector/templates/config.yaml` · **Data:** 04/12/2026 · **Fase:** 5

## Sintoma

Com a plataforma de observabilidade `Synced` e `Healthy`, o teste da etapa 1 mandou uma métrica, um log e um trace em OTLP/HTTP pelo port-forward do Collector. Os três envios voltaram `HTTP 000`, e o `kubectl port-forward` registrou:

```
Forwarding from 127.0.0.1:14318 -> 4318
Handling connection for 14318
E1204 … an error occurred forwarding 14318 -> 4318: error forwarding port 4318 to pod …
error: lost connection to pod
```

O Collector estava pronto, sem reinícios, e o Prometheus raspava ele normalmente (`up{job="otel-collector"} = 1`).

## Investigação

- Os receivers OTLP escutavam em `${env:MY_POD_IP}:4317` e `${env:MY_POD_IP}:4318`, o padrão do chart do Collector, copiado para o template na etapa 1.
- O `kubectl port-forward` entra no namespace de rede do pod e conecta em `localhost`. Com o receiver escutando só no IP do pod, ninguém atende em `127.0.0.1:4318`, e a conexão é recusada.
- O tráfego de dentro do cluster usa o Service, que entrega no IP do pod. Por isso a raspagem do Prometheus (`:8889`) e as probes do kubelet (`:13133`) funcionavam.
- O ToggleMaster usava `0.0.0.0:4317` e `0.0.0.0:4318`. A troca para `MY_POD_IP` entrou na etapa 1 sem ser apresentada como diferença em relação a ele.

## Causa

Os receivers OTLP escutavam só no IP do pod, e o port-forward chega pelo `localhost` do pod.

## Solução

Os receivers OTLP passaram a escutar em `0.0.0.0:4317` e `0.0.0.0:4318`, como no ToggleMaster (PR #6 do gitops). Dentro do pod, `0.0.0.0` é a interface do pod mais o loopback: nada fica exposto a mais, e o Service continua `ClusterIP`. As portas usadas só pelo Prometheus e pelo kubelet (`:8889`, `:8888`, `:13133`) continuam no IP do pod.

Verificado em 04/12, depois do sync: métrica, log e trace voltaram `HTTP 200` pelo port-forward. A métrica `teste_etapa1` apareceu no Prometheus e o log, no Loki.

**Lição:** ao partir do padrão de um chart, comparar com o que já funcionava no ToggleMaster e apresentar as diferenças antes da aprovação.

## Como verificar

O envio OTLP/HTTP pelo port-forward do Collector devolve `HTTP 200`, e a métrica de teste aparece no Prometheus.
