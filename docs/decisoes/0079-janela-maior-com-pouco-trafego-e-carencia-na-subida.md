# 0079 — Janela de 10 minutos onde há pouco tráfego, e carência de 5 minutos na subida

**Status:** aceita · **Domínio:** SRE · Observabilidade · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** parcial. No ar desde 25/12. Às 14h28 (Brasília), a janela de 10 min tinha cerca de 60 requests em cada um dos dois serviços, bem acima dos 20. Em 26/12, na primeira subida com os monitores, nenhum disparou. A carência de 5 min ainda não foi posta à prova: sem erros e com p95 de até 18 ms, não havia o que segurar

> Responde a pergunta do volume mínimo, em aberto na [0078](0078-limiares-dos-doze-monitores.md), e supera a janela dela em dois serviços.

## Contexto

A regra pedida pelo usuário: **um request sozinho nunca deve disparar um alerta**. O E1 e o L1 trabalham com porcentagem, então ela só falha quando há menos de 20 requests na janela. Com 20, um erro é exatamente 5%, e o aviso pede mais que isso. Com 5, um erro já é 20%.

Quantas janelas de 5 min tiveram menos de 20 requests, em 10 dias:

| Serviço | Janelas | Quando |
|---|---|---|
| `analytics-service` | 21 de 418 | Espalhadas pelo dia: ele recebe ~10% do tráfego do k6, que varia ao acaso |
| `volunteer-service` | 18 de 46 | Quase todas em 24/12, antes de o k6 passar a usá-lo ([0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md)) |
| `ngo-service` | 2 de 416 | Uma na subida, outra no desligamento |
| `donation-service` | 1 de 418 | No desligamento |

O alarme falso ainda não teria acontecido: nesses 10 dias não houve nenhum erro isolado, nem janela com o p95 acima de 250 ms. É prevenção, e por isso a solução precisava ser barata.

## Decisão

| # | Decisão | Onde |
|---|---|---|
| **V1** | **A janela passa de 5 para 10 min** | E1 e L1 do `analytics-service` e do `volunteer-service` |
| **V2** | **Carência de 5 min quando um serviço aparece** (`new_group_delay = 300`), com o monitor agrupado por serviço | E1 e L1 dos 4 serviços |

Os limiares da 0078 não mudam.

## Por que estes números

- **10 min:** refeita a conta com essa janela, só sobraram com menos de 20 requests as da subida, as do desligamento e as de antes de o k6 usar o `volunteer-service`. Na manhã de 25/12, o mínimo foi de 48 no `analytics-service` e 56 no `volunteer-service`. Com 48, são precisos 3 requests com erro para avisar
- **5 min de carência:** as primeiras chamadas são poucas e mais lentas. A pior janela do `volunteer-service`, com p95 de ~205 ms, foi logo quando ele começou a receber tráfego. Em 25/12, os 4 serviços já passavam de 20 requests nos primeiros 5 min
- **O desligamento não precisa de nada:** os monitores são destruídos antes do cluster ([0065](0065-stage-datadog-e-monitor-de-queda-total.md))

## Alternativas descartadas

**Monitor composto,** "taxa alta e pelo menos 20 requests". É a regra exata, e vale com qualquer tráfego. Mas pede mais 12 peças: 4 monitores de volume e 8 combinados. Com o volume constante do k6, seria peso sem retorno. **Em produção real, com madrugadas quase sem usuários, seria a escolha.**

**Deixar como está.** Não custa nada, mas aceita um aviso falso de vez em quando. Alerta em que ninguém confia deixa de ser olhado.

**Janela de 10 min nos quatro serviços.** O `ngo-service` e o `donation-service` não precisam: fora da subida e do desligamento, nunca ficaram abaixo de 20. Só perderiam velocidade.

**Aumentar o tráfego do k6 nos dois serviços menores.** Também resolveria, e o SRE Workbook sugere tráfego artificial para serviços com pouco uso. Mas mudaria o volume que serve de base às medições já feitas.

> 26/12/2026 — feito pela [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md), por outro motivo: a IA do Datadog só acompanha uma rota a partir de 0,5 requisição por segundo. A janela de 10 min continua.

## Consequências

- **Detecção um pouco mais lenta nos dois serviços menores:** numa queda total, o E1 crítico precisa de ~1 min de erros, em vez de ~30 s
- **O alerta demora mais para apagar:** até 10 min depois de resolvido, em vez de 5
- **Um defeito nos primeiros 5 min da subida só avisa depois da carência.** A sonda do Grafana cobre parte disso, no `donation-service`
- **Continuam com 5 min e sem carência** o L2, o E2, o E3 e o T1

## O que esta decisão não resolve

- **Se a carência vale na nossa subida.** O Datadog a aplica a um grupo "que não foi visto nas últimas 24 horas". O ambiente fica desligado umas 12 h, mas o monitor é recriado a cada manhã, e a documentação não diz qual dos dois conta. Confere-se na primeira subida com os monitores no ar. Se não valer, sobra um aviso falso raro na subida
- **O L2 na subida.** Ele também é um p95, e a primeira doação processada é mais lenta. O limite de 1 s dá folga, mas isso não foi medido

  > 26/12/2026 — medido: nos primeiros 10 min da subida, o p95 de cada minuto ficou entre 29 e 36 ms.

- **Vários alertas para a mesma falha,** aberto desde a [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md)

  > 25/12/2026 — respondido pela [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md): o crítico chama, e o aviso só informa.

## Onde aprofundar

- [*Low-Traffic Services and Error Budget Alerting*](https://sre.google/workbook/alerting-on-slos/), no SRE Workbook: por que pouco tráfego estraga um alerta por porcentagem, e as saídas.
- [*New group delay*](https://docs.datadoghq.com/monitors/configuration/#new-group-delay) e [monitores compostos](https://docs.datadoghq.com/monitors/types/composite/), na documentação do Datadog.
