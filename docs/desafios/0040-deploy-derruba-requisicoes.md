# 0040 — Cada deploy derruba requisições por alguns segundos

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

O chart base passa a esperar 15 s antes de encerrar o pod, com o prazo total de 45 s ([ADR 0068](../decisoes/0068-pod-espera-o-alb-antes-de-encerrar.md) e [PR #21](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/21)). O pod segue atendendo enquanto o ALB para de usá-lo.

Medido em 20/12, com o k6 a 1 req/s, nas duas trocas de pods dos mesmos serviços:

| Serviço | Pods que saíram **sem** a espera | Pods que saíram **com** a espera |
|---|---|---|
| `donation-service` (2 réplicas) | 12:41–12:42: 1 requisição perdida (timeout) | 12:48–12:49: nenhuma |
| `ngo-service` (1 réplica) | 12:44: 3 perdidas (dois 502 e um timeout) | 12:48: nenhuma |
| Erros de conexão e 5xx do ALB | 3 às 12:44 | 0 |

O `ngo-service` é a prova mais forte: recebe 70% do tráfego do k6 e tem um pod só, sem outro para cobrir a troca. No `donation-service`, com 20% do tráfego, uma troca limpa pode ser em parte sorte.

Em 25/12, outra troca do `donation-service`, das 10h14 às 10h15 de Brasília, também foi limpa: nenhuma falha no log do k6, nenhum 5xx e nenhum erro de conexão no ALB.

**Lição:** a primeira explicação parecia completa e estava metade errada. As métricas do ALB chegam com alguns minutos de atraso, e foram elas que mostraram qual metade.

## Como verificar

Um deploy com o k6 rodando, sem nenhuma linha de falha em `kubectl logs -n trafego-sintetico deploy/trafego-sintetico` durante a troca dos pods.
