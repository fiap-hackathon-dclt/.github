# 0024 — O Grafana morria na inicialização: o limite de memória estava abaixo do mínimo do próprio Grafana

**Onde:** `solidarytech-gitops`, `platform/observability/kube-prometheus-stack/values.yaml` · **Data:** 04/12/2026 · **Fase:** 5

## Sintoma

Depois do merge do PR #4, a plataforma de observabilidade subiu ([0038](../decisoes/0038-observabilidade-collector-no-meio-pilha-no-gitops.md)), mas a Application `kube-prometheus-stack` ficou `Synced` e **`Degraded`**. O container `grafana` estava em `CrashLoopBackOff`, com 6 reinícios em cerca de 10 minutos:

```
kube-prometheus-stack-grafana-…   Running   false,true,true   6,0,0   CrashLoopBackOff
último estado: OOMKilled exit=137
Readiness probe failed: Get "http://…:3000/api/health": connect: connection refused
```

O Prometheus, o operator, o Loki, o Collector, o kube-state-metrics e os node-exporters estavam prontos.

## Investigação

- O log anterior do container termina no meio da inicialização: o Grafana 13 registrando dezenas de APIs internas (`Adding GroupVersion … to ResourceManager`), sem nenhum erro de aplicação.
- O limite era de **256 Mi**, com 128 Mi pedidos. Esses números foram acrescentados na etapa 1: **os values do ToggleMaster, que serviram de base, não definiam recursos para o Grafana.** Eles entraram sem medição e sem consulta ao fabricante.
- A documentação da Grafana pede **no mínimo 512 MB** ([instalação](https://grafana.com/docs/grafana/latest/setup-grafana/installation/)), e o guia de Kubernetes, **750 MiB** ([Kubernetes](https://grafana.com/docs/grafana/latest/setup-grafana/installation/kubernetes/)).
- A validação do PR não tinha como pegar isso: schema e lint conferem a forma do YAML, e não se o processo cabe no limite.

## Causa

O limite de memória do Grafana, posto sem um número de base, estava abaixo do que ele usa para inicializar.

## Solução

Request de 512 Mi (o mínimo da documentação) e limite de 750 Mi (o número do guia de Kubernetes), escolhido pelo usuário (PR #5 do gitops). O ajuste fino vem do consumo medido, no rightsizing.

Verificado em 04/12, depois do sync: a Application ficou `Synced` e `Healthy`, e o container `grafana` ficou pronto sem reinícios, usando 266 Mi.

**Lição:** não definir requests e limits sem um número de base, seja o mínimo do fabricante ou uma medição.

## Como verificar

A Application `kube-prometheus-stack` fica `Synced` e `Healthy`, o container `grafana` fica pronto sem reinícios, e o login no Grafana funciona pelo port-forward.
