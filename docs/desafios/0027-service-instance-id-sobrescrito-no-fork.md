# 0027 — Nos serviços Python, o `service.instance.id` vira um UUID, e não o nome do pod

**Onde:** `solidarytech-gitops` (`charts/base`) e os serviços Python de `solidarytech-microservices` · **Data:** 07/12/2026 · **Fase:** 5

## Sintoma

O chart base define `service.instance.id=$(POD_NAME)` em `OTEL_RESOURCE_ATTRIBUTES` ([ADR 0046](../decisoes/0046-instrumentacao-dos-servicos.md), I5), e a variável chega certa ao pod: `service.instance.id=ngo-service-5cd5987cfb-s7w7h`.

Na telemetria do `ngo-service` e do `volunteer-service`, porém, o atributo é um UUID:

```
Prometheus: exported_instance="fcd90555-594c-46c1-830c-001a358656f9"
Loki:       service_instance_id="fcd90555-594c-46c1-830c-001a358656f9"
```

## Investigação

- O SDK Python 1.46 tem um detector que gera o `service.instance.id` como UUID. A documentação do próprio detector diz que, depois de um `fork`, ele gera um valor novo e o grava por cima do recurso, **inclusive sobre um valor definido em `OTEL_RESOURCE_ATTRIBUTES`**.
- O gunicorn faz exatamente isso: o `opentelemetry-instrument` inicia o SDK no processo mestre, e o worker que atende as requisições nasce de um `fork`.
- O pod continua identificável: o `k8s_attributes` do Collector acrescenta `k8s.pod.name`, `k8s.deployment.name` e `k8s.namespace.name` a traces, métricas e logs. No Loki, o mesmo log traz `k8s_pod_name="ngo-service-75ddbbc677-8nlvq"`.
- Nos serviços Go não há `fork`, e o valor do chart deve valer. Isso será conferido na 2c.

## Causa

O SDK Python sobrescreve o `service.instance.id` depois do `fork` do gunicorn, por desenho da especificação.

## Solução

Aceito e documentado, por escolha do usuário: nos serviços Python, o `service.instance.id` identifica o processo, e o pod se identifica pelo `k8s.pod.name` que o Collector acrescenta. O chart continua definindo o nome do pod, que vale nos serviços Go. Uma nota nas consequências da [ADR 0046](../decisoes/0046-instrumentacao-dos-servicos.md) registra a diferença.

Descartado: um hook `post_fork` no gunicorn para regravar o atributo, que seria código a mais brigando com o comportamento do SDK.

**Lição:** um atributo definido por variável de ambiente pode ser sobrescrito pelo SDK; o que vale é conferir no destino, e não no pod.

## Como verificar

O `k8s.pod.name` chega nos quatro serviços. Nos Python, conferido no Loki em 07/12.

No `donation-service`, em Go, o `service.instance.id` é o nome do pod, como o chart define: `donation-service-5956659868-fbtsp` no Loki e no `exported_instance` do Prometheus, conferido em 07/12.
