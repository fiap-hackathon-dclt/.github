# 0031 — A doação para ONG inexistente aparece como erro no APM

**Onde:** `solidarytech-microservices` (`analytics-service`) · **Data:** 08/12/2026 · **Fase:** 5

## Sintoma

Na prova da 2e, com três doações (ONG 1, ONG 2 e ONG 99, que não existe), o Flow Map do Datadog mostrou o `ngo-service` chamado pelo `analytics-service` em vermelho, com **33,3% de erro**. Na lista de spans, o mesmo 404 aparece de dois jeitos:

```
analytics-service  GET                      404   marcado como erro
ngo-service        GET /ngos/<int:ngo_id>   404   sem erro
```

A [ADR 0014](../decisoes/0014-ong-consultada-por-id-e-causa-desconhecida.md) trata esse 404 como resultado de negócio: a doação soma como `desconhecida`, gera um aviso no log e conta na métrica `ong_inexistente`. Ela descartou a *dead-letter queue* justamente por misturar resultado de negócio com falha.

## Investigação

- No `otelhttp` v0.73.0, o status do span segue a convenção do OpenTelemetry: **no cliente, qualquer código ≥ 400 é erro**; no servidor, só ≥ 500. Para quem chamou, um 404 é um pedido que não foi atendido; para quem respondeu, recusar foi o funcionamento correto.
- A biblioteca não tem opção para mudar essa regra.
- O impacto fica no span do cliente: o span `process` termina sem erro, e a taxa de erro do `analytics-service` no catálogo do APM é 0%, porque ela conta os spans de entrada do serviço.

## Causa

A convenção do span de cliente não conhece a regra de negócio da ADR 0014.

## Solução

Aceito e documentado, por escolha do usuário: o 404 continua como erro no span de cliente, como manda a convenção. Os monitores de erro da etapa 3 usam a taxa de erro do serviço, calculada pelos spans de entrada, que fica em 0%. O sinal de negócio é a métrica `solidarytech.doacoes.ong_inexistente`. No vídeo, o vermelho do Flow Map é explicado: o cliente pediu e não encontrou.

Descartados: código próprio no cliente do `analytics-service` para não marcar o 404 como erro, que contrariaria a convenção e existiria só por causa da telemetria; e o `ngo-service` responder 200 com corpo vazio, que mudaria a API da ADR 0014.

**Lição:** o mesmo código HTTP significa coisas diferentes para quem chama e para quem responde, e o monitor de erro precisa olhar o lado certo.

## Como verificar

Uma doação para uma ONG inexistente e o Flow Map do Datadog na última hora.
