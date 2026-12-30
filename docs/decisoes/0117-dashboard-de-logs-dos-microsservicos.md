# 0117 — Dashboard de logs dos microsserviços, no Grafana

**Status:** aceita · **Domínio:** Observabilidade · **Data:** 30/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. No ar às 11h32, pelo [gitops#50](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/50), sem reiniciar o Loki nem o Grafana. A tela foi conferida no Grafana do cluster, e as contagens batem com as do Loki: 171 erros no `donation-service` e 34 no `analytics-service`. Os filtros e o código do trace no link foram testados num Grafana à parte, da mesma versão

## Contexto

O Loki recebe os logs dos 4 microsserviços desde a [0046](0046-instrumentacao-dos-servicos.md), mas não havia tela para eles. Para ler um erro, era preciso escrever a consulta à mão.

O usuário pediu um dashboard de logs. O que o Loki tinha recebido em cerca de 1h20 de 30/12, o dia da falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)), definiu o desenho:

- **93% das linhas eram a mesma mensagem.** De 3.316, 3.083 diziam "doação somada". Os erros eram 205
- **O motivo do erro não está no texto da linha.** Ela diz "Erro ao salvar doação", e o "doação repetida" fica num campo à parte
- **Todos os 205 erros levavam o código do trace.** Os de subida e os da leitura da fila saem sem ele

## Decisão

**Uma tela só para os 4 microsserviços, como código, no chart do Loki.** Segue o molde dos outros dashboards ([0066](0066-dashboard-sre-com-cinco-paineis-por-slo.md)).

| Painel | Responde |
|---|---|
| Erros no período, por serviço | Quem está com problema? |
| Erros ao longo do tempo | Desde quando? |
| Linhas de log ao longo do tempo | Alguém parou de escrever, ou disparou? |
| Erros que mais se repetem, com o motivo | O que está acontecendo? |
| As linhas | O detalhe de cada caso |

- **Três filtros:** serviço, nível e busca. Os dois últimos valem só para a lista de linhas
- **O motivo aparece junto da mensagem,** na tabela e na lista
- **Cada linha com trace leva a ele no Datadog.** O link fica na fonte de dados do Loki, e por isso vale também no *Explore*

## Por que assim

- **Continua de pé sem o Datadog.** A conta dele é trocada a cada 14 dias ([0044](0044-conta-do-datadog-trocavel.md)). Sem ela, só o link para de funcionar
- **O erro vem antes do volume.** Uma lista comum mostraria quase só "doação somada"
- **O mesmo erro vira uma linha só.** Em 30/12, 34 falhas iguais se dividiam em duas, de 15 e 19, porque o endereço levava o número da ONG. Na tabela, esse número vira `N`, e o do pedido à AWS (`RequestID`), que muda a cada falha, vira `X`
- **A lista de serviços é escrita à mão.** Uma lista automática só mostraria quem escreveu algo no período, e esconderia o serviço quieto

## Alternativas descartadas

**Um modelo pronto do Grafana Labs,** como o [13639](https://grafana.com/grafana/dashboards/13639) ou o [15141](https://grafana.com/grafana/dashboards/15141). São de 2022 e 2021, filtram por rótulos que os nossos logs não têm e não mostram o motivo do erro.

**Os logs do cluster inteiro,** com o Argo CD, o KEDA e o `aiops-service`. Eles não chegam ao Loki. Trazê-los pede um coletor em cada nó, que a 0046 descartou. Pode vir depois, em cima desta tela.

## Consequências

- **Zero erro não garante serviço de pé.** Se ele cair antes de mandar o log, também aparece 0. Quem diz se está de pé são as sondas ([0097](0097-uma-sonda-de-health-por-microsservico.md))
- **O `ngo-service` e o `volunteer-service` quase não aparecem.** Eles só escrevem ao subir e quando há erro: uma linha cada um, em cerca de 1h20
- **O histórico é curto:** 24 h no máximo, e some a cada destroy ([0038](0038-observabilidade-collector-no-meio-pilha-no-gitops.md))
- **Um serviço novo precisa entrar na lista do filtro**
- **Os logs de erro aparecem em dois lugares.** O dashboard de incidente do Datadog ([0109](0109-dashboard-de-incidente-no-datadog.md)) mostra os do `donation-service`, e este, os dos quatro

## O que esta decisão não resolve

- **O que não passa pelo OpenTelemetry.** Um serviço que quebra antes de ligá-lo só deixa rastro no `kubectl logs`
- **O link de um trace que o Datadog não guardou.** Ele guarda uma parte, e a página pode abrir vazia

## Onde aprofundar

- [*LogQL*](https://grafana.com/docs/loki/latest/query/), na documentação do Loki: os filtros, o `line_format` e as contagens usadas aqui.
- [*Configure the Loki data source*](https://grafana.com/docs/grafana/latest/datasources/loki/configure/), na documentação do Grafana, na parte dos *derived fields*: como um campo do log vira link.
- [*Severity fields*](https://opentelemetry.io/docs/specs/otel/logs/data-model/#severity-fields), no OpenTelemetry: por que "erro" é o número 17.
