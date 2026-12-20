# 0040 — Cada deploy do `donation-service` derruba requisições por alguns segundos

**Onde:** `solidarytech-gitops` (`charts/base`) · **Data:** 20/12/2026 · **Fase:** 5

## Sintoma

No deploy da rota `/donations/health`, às 11:59 UTC, a primeira chamada pela URL pública ficou 10 s pendurada e falhou. As seguintes responderam 200 em ~0,5 s. O k6, que chama a API a 1 req/s, perdeu duas doações na mesma janela:

```
11:59:39  POST /donations: esperado 201, veio 0 request timeout
11:59:53  POST /donations: esperado 201, veio 504
```

## Investigação

| Horário (UTC) | O que aconteceu |
|---|---|
| 11:59:15 | O pod novo 1 é criado |
| 11:59:28 | O pod novo 1 fica pronto para o Kubernetes, e o pod antigo 1 é encerrado na hora |
| 11:59:41 | O pod novo 2 fica pronto, e o pod antigo 2 é encerrado na hora |
| 11:59:42 | O AWS Load Balancer Controller termina de atualizar o target group |

- O ALB só considera um alvo saudável depois de 2 verificações, com 15 s de intervalo. Em 13 s, o Kubernetes já tinha encerrado um pod antigo.
- O `Deployment` não tem `preStop`, e os pods não têm *readiness gate* do ALB.
- O desligamento gracioso da [ADR 0048](../decisoes/0048-donation-service-banco-fila-e-desligamento.md) termina as requisições em andamento, mas o processo para de aceitar novas assim que recebe o sinal.

## Causa

O Kubernetes e o ALB não esperam um pelo outro. O pod antigo sai enquanto o ALB ainda manda tráfego para ele, e o pod novo conta como pronto antes de o ALB confiar nele.

## O SLI não viu

A série `donation:erros:taxa_5m` ficou em zero. O 504 foi gerado pelo ALB, e a requisição não chegou ao serviço. É o ponto cego que a [ADR 0059](../decisoes/0059-slis-e-slos-do-donation-service.md) já previa, agora com evidência: pelo SLI, a disponibilidade seguiu em 100%.

## Solução

**Em aberto.** Depende de uma escolha sobre como fazer o Kubernetes esperar pelo ALB.

## Como verificar

Um deploy do `donation-service` com o k6 rodando, sem nenhuma linha de falha em `kubectl logs -n trafego-sintetico deploy/trafego-sintetico` durante a troca dos pods.
