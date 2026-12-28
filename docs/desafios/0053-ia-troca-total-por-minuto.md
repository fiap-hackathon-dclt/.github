# 0053 — A IA escreveu "por minuto" ao lado de um total de 5 minutos

**Onde:** `aiops-service`, nas instruções da IA ([ADR 0099](../decisoes/0099-perguntas-fixas-e-depois-a-ia-livre.md)) · **Data:** 28/12/2026 · **Fase:** 5

## Sintoma

No alerta de teste das 13h04, a mesma mensagem do Slack trouxe dois volumes para o `donation-service`:

| Quem escreveu | O que disse |
|---|---|
| Os fatos, pelo código | 70 pedidos por minuto |
| A IA, nas evidências | 177,8 `POST` e 163,3 `GET` por minuto, ou 341 no total |

Quem está de plantão não sabe em qual acreditar. Numa falha real, a IA poderia dizer que o tráfego quintuplicou.

## Investigação

A tabela guarda cada consulta da análise. A que a IA escreveu foi esta:

```
sum by (http_route, http_request_method, http_response_status_code)
  (increase(http_server_request_duration_seconds_count{...}[5m]))
```

Os números que ela citou são os que o Thanos devolveu. Divididos por 5, dão 68 por minuto, perto dos 70 dos fatos.

## Causa

`increase(...[5m])` conta quantos pedidos chegaram **em 5 minutos**. A IA leu o número certo e pôs a unidade errada. As instruções listavam as métricas, mas não diziam como chegar a um valor por minuto, que é a unidade dos fatos.

## Solução

Uma linha nas instruções: `increase` dá o total do período, e para falar em "por minuto" a consulta é `60 * rate(...)`, a mesma dos fatos. Está no ar desde 28/12, 13h56 ([microservices#29](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/29)).

O código não confere a unidade de um texto livre. O que protege quem lê é a mensagem: os fatos vêm do código, logo abaixo da hipótese.

## Como verificar

Num alerta de teste, compare o volume que a IA cita com a linha de fatos do mesmo serviço. Os dois têm de ser próximos.

No alerta de teste das 14h, a IA usou `rate` e citou 0,7296 `POST` por segundo, "≈44/min". Com os 49 `GET` por minuto da mesma consulta, dá 93, o número dos fatos.
