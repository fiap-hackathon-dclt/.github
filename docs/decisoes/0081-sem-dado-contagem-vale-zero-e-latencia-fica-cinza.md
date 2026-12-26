# 0081 — Sem dado, a contagem vale zero e a latência fica cinza

**Status:** aceita · **Domínio:** SRE · Observabilidade · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 25/12, com o tráfego normal, os 5 monitores de latência ficaram verdes no Datadog, e não cinza: os nomes das métricas estão certos também na conta. Falta o T1 com o `analytics-service` parado

> Completa a P4 da [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md), "falta de dado não dispara nenhum dos 12", e define a conta do T1, em aberto desde a [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md).

> **25/12/2026 — completada pelo [desafio 0045](../desafios/0045-composto-sem-estado.md).** O zero da G1 só vale depois que o monitor recebeu algum dado. Antes disso, ele fica verde sem ser avaliado, e um composto que dependa dele fica sem estado. Por isso o E3 passou a somar `0 ×` as doações processadas.

## Contexto

No ToggleMaster, os monitores de latência [nasceram mudos](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0029-dois-golden-signals.md): o nome e a unidade da métrica estavam errados. Eles foram criados, ficaram verdes e nunca disparariam.

Ao escrever os 12 monitores, esse risco voltou em duas perguntas:

1. **Que cor o monitor mostra quando não há dado?** O padrão do Datadog muda com a consulta: a contagem vale zero, e o p95 mantém o último estado
2. **O que conta como doação processada?** A métrica `hits` conta também o que falhou

Os nomes e as contagens foram testados num Collector local 0.166.0, a versão do cluster, com spans iguais aos dos serviços:

| Enviado | Métrica | `hits` | `errors` |
|---|---|---|---|
| 6 envios à fila, 1 com falha | `trace.Producer` | 6 | 1 |
| 5 processamentos, 2 com falha | `trace.Consumer` | 5 | 2 |
| 3 requisições HTTP: 200, 404 e 500 | `trace.http.server.request` | 3 | 1, o 500 |

## Decisão

| # | Decisão | Onde |
|---|---|---|
| **G1** | **Sem dado, a contagem vale zero,** e o monitor fica verde | E1, E2, E3 e T1 |
| **G2** | **Sem dado, a latência fica cinza,** sem avisar ninguém | L1 e L2 |
| **G3** | **Pendentes = publicadas − recusadas pelo SQS − processadas,** com ou sem sucesso | T1 |

## Por que

- **G1:** nos monitores de falha, não ter dado é não ter falha. O zero é a verdade
- **G2:** sem requisição não há tempo a medir. Com o `analytics-service` parado, um L2 verde diria que o processamento vai bem, sem processar nada
- **G2 também denuncia um nome errado:** latência cinza com tráfego passando quer dizer que a métrica não existe
- **G3:** sem descontar as recusadas, uma falha do SQS dispararia o E2 e o T1. Contando só as processadas com sucesso, uma queda do `ngo-service` dispararia o E3 e o T1

## Alternativas descartadas

**Latência com o último estado,** o padrão do Datadog no p95. Um alerta aberto continuaria vermelho até o dado voltar, o que ajuda quem acompanha o incidente. Mas um monitor verde continuaria verde sem medir nada.

**Latência verde sem dado** (`resolve`). Daria por resolvido o alerta de um serviço que parou de responder.

**Avisar quando falta dado.** Já descartado na P4 da 0080: a queda do cluster geraria 13 chamados.

**`default_zero()` na conta do T1.** Não mudaria nada: com `as_count()`, o Datadog já trata como zero o ponto que falta. Na taxa de erro, a documentação pede para evitá-lo.

## Consequências

- **Um serviço sem tráfego aparece com o erro verde e a latência cinza.** É o esperado, e não um defeito
- **Cada limiar fica num lugar só no código.** O nome, a consulta e a mensagem leem o mesmo número, e a API do Datadog recusa um crítico diferente entre a consulta e o limiar
- **O nome das métricas da fila não é escolhido por nós.** O conector do Datadog usa o tipo do span, `Producer` ou `Consumer`, quando não encontra o atributo antigo `messaging.operation`. No teste, com esse atributo, o nome virou `trace.aws_sqs.send`. Se uma versão nova do Collector mudar essa regra, o E2, o E3 e o T1 ficam cegos. **Ao atualizar o Collector, confira se o L2 não ficou cinza**

## O que esta decisão não resolve

- **O T1 com o `analytics-service` parado,** quando a série do processamento some. A documentação diz que ela vale zero; falta o teste
- **Um nome errado no envio.** Nenhum monitor de latência usa `trace.Producer`, então o E2 ficaria verde. Hoje o nome está certo: foi visto na conta em 24/12. Fixá-lo no código, com o atributo `operation.name`, funcionou no teste local e fica para avaliar
- **Se um chamado aberto fecha sozinho** quando a latência passa de vermelho a cinza: frente de ITSM

  > 26/12/2026 — ficou para um refino futuro, com os dois casos descritos na [0087](0087-o-mesmo-aviso-uma-vez-por-subida.md).

## Onde aprofundar

- A [falta de dados](https://docs.datadoghq.com/monitors/configuration/#no-data) nos monitores e a função [`default_zero()`](https://docs.datadoghq.com/dashboards/functions/interpolation/#default-zero), na documentação do Datadog.
- A [avaliação com `as_count()`](https://docs.datadoghq.com/monitors/guide/as-count-in-monitor-evaluations/): por que a taxa de erro soma antes de dividir.
- O código dos monitores, no [PR #31](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/31) do `solidarytech-iac`.
