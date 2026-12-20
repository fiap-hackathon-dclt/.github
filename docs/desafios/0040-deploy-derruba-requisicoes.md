# 0040 — Cada deploy do `donation-service` derruba requisições por alguns segundos

**Onde:** `solidarytech-gitops` (`charts/base`) · **Data:** 20/12/2026 · **Fase:** 5

## Sintoma

No deploy da rota `/donations/health`, às 11:59 UTC, a primeira chamada pela URL pública ficou 10 s pendurada e falhou. As seguintes responderam 200 em ~0,5 s. O k6, que chama a API a 1 req/s, perdeu duas doações na mesma janela:

```
11:59:39  POST /donations: esperado 201, veio 0 request timeout
11:59:53  POST /donations: esperado 201, veio 504
```

## Investigação

O k6 e o ALB desistem depois de 10 s de espera. Descontando isso, as três falhas **começaram 1 ou 2 segundos depois de um pod antigo ser encerrado**:

| Horário (UTC) | O que aconteceu |
|---|---|
| 11:59:28 | O pod novo 1 fica pronto, e o pod antigo 1 é encerrado na hora |
| ~11:59:29 | Começa o `POST` que o k6 abandona às 11:59:39 |
| 11:59:41 | O pod novo 2 fica pronto, e o pod antigo 2 é encerrado na hora |
| 11:59:42 | O AWS Load Balancer Controller termina de atualizar o target group |
| ~11:59:43 | Começam o `POST` que recebe 504 às 11:59:53 e a chamada manual que falhou |

- As métricas do ALB no minuto do deploy: 1 erro de conexão com um alvo (`TargetConnectionErrorCount`) e 1 resposta 504.
- O ALB teve sempre 2 alvos saudáveis (`HealthyHostCount`). A métrica é por minuto, então não exclui uma falta de poucos segundos.
- O `Deployment` não tem `preStop`. O desligamento gracioso da [ADR 0048](../decisoes/0048-donation-service-banco-fila-e-desligamento.md) termina as requisições em andamento, mas o processo para de aceitar novas assim que recebe o sinal.

> **Hipótese descartada:** a primeira versão deste desafio dizia também que os pods novos contavam como prontos antes de o ALB confiar neles. As métricas do ALB, que só chegaram depois, não mostram isso.

## Causa

O pod antigo morre rápido demais. O Kubernetes avisa o pod e o ALB ao mesmo tempo. O pod fecha a porta na hora, e o ALB leva alguns segundos para parar de mandar tráfego. O que chega nesse intervalo bate numa porta fechada.

## O SLI não viu

A série `donation:erros:taxa_5m` ficou em zero. O 504 foi gerado pelo ALB, e a requisição não chegou ao serviço. É o ponto cego que a [ADR 0059](../decisoes/0059-slis-e-slos-do-donation-service.md) já previa, agora com evidência: pelo SLI, a disponibilidade seguiu em 100%.

## Solução

**Em validação.** O chart base passa a esperar 15 s antes de encerrar o pod, com o prazo total de 45 s ([ADR 0068](../decisoes/0068-pod-espera-o-alb-antes-de-encerrar.md) e [PR #21](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/21)). Falta medir num deploy em que os pods que saem já tenham a espera.

## Como verificar

Um deploy do `donation-service` com o k6 rodando, sem nenhuma linha de falha em `kubectl logs -n trafego-sintetico deploy/trafego-sintetico` durante a troca dos pods.
