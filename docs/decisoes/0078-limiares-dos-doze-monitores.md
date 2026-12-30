# 0078 — Os limiares dos doze monitores: agir na hora é com o Datadog, analisar é com o SLO

**Status:** aceita, exceto na janela de dois serviços, superada pela [0079](0079-janela-maior-com-pouco-trafego-e-carencia-na-subida.md), e nos limites do E3 e do T1, superados pela [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md) · **Domínio:** SRE · Observabilidade · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** parcial. No ar desde 25/12, em OK com o tráfego normal ([0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md)). Falta ver um aviso e um crítico numa falha provocada

> Responde a primeira pergunta em aberto da [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md): a partir de quanto cada monitor avisa.

> **26/12/2026, superada em parte pela [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md).**
> - **O que caiu:** os limites do E3 (5 e 20) e do T1 (10 e 20), que contam doações e foram escolhidos para 9 por minuto. Com 42, passam a 25 e 80, e a 50 e 150.
> - **O que continua valendo:** o E2 e todos os limites em porcentagem ou em tempo.

> **25/12/2026, superada em parte pela [0079](0079-janela-maior-com-pouco-trafego-e-carencia-na-subida.md).**
> - **O que caiu:** a janela de 5 min no E1 e no L1 do `analytics-service` e do `volunteer-service`. Passa a ser de 10 min.
> - **O que continua valendo:** todos os limiares, a janela de 5 min nos outros monitores e a espera de 1 min pelos dados.

## Contexto

A 0074 escolheu os 12 monitores. Faltava o número de cada um. O que foi medido no nosso ambiente, em 10 dias:

- **Erros:** ~142 mil requisições e 39 respostas 5xx, todas de um episódio só: o `volunteer-service` em 24/12, enquanto uma permissão nova do DynamoDB não valia ([desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md));
- **Latência:** o p95 de cada rota ficou entre 7 e 39 ms. A exceção foi o `GET /donations`, com 88 ms, que era defeito e foi corrigido ([0077](0077-get-donations-paginado-por-marcador.md)). Nenhuma janela de 5 min passou de 250 ms em nenhum serviço;
- **Fila:** em 24/12, das 8h30 às 21h30, em 156 janelas de 5 min, a diferença entre as doações que entraram e as que saíram foi sempre zero.

O golden signal diz o que olhar, e não que número usar. O SRE Workbook separa as requisições em classes: 90% em até 100 ms para as rápidas, e 1 s para as pesadas, como gerar um relatório.

## Decisão

| # | Monitor | Quantos | Aviso | Crítico |
|---|---|---|---|---|
| **E1** | Taxa de 5xx do serviço | 4 | acima de 5% | acima de 10% |
| **L1** | p95 do serviço | 4 | acima de 250 ms | acima de 500 ms |
| **L2** | p95 do processamento da fila | 1 | acima de 1 s | acima de 3 s |
| **E2** | Falhas no envio à fila | 1 | a partir de 1 | a partir de 5 |
| **E3** | Falhas no processamento | 1 | a partir de 5 | a partir de 20 |
| **T1** | Doações publicadas menos processadas | 1 | acima de 10 | acima de 20 |

- **Todos olham os últimos 5 min** e esperam 1 min pelos dados (`evaluation_delay`)

  > 30/12/2026 — os 60 s ficam. A ideia era baixar para 30 s e adiantar o alerta e o diagnóstico da IA. Medido em três rodadas, com o tráfego do k6: a métrica chega completa ao Datadog entre 38 e 48 s depois, e nada aparece antes de 35 s. Com 30 s, o alerta sairia no máximo uns 10 s antes, e o T1 poderia dar alarme falso: as doações publicadas às vezes aparecem antes das processadas, com diferença passageira de até 7, e o aviso é acima de 10. Com 50 s, a folga sobre o pior caso seria de 2 s.

- **O mesmo limiar vale para os 4 serviços,** porque hoje todas as rotas são da classe rápida
- **Uma rota pesada, se surgir, ganha monitor próprio e sai do L1.** Misturada, ela distorceria o p95 do serviço inteiro

## Por que estes números

- **E1:** com 5% e 10%, um erro isolado não dispara no tráfego normal, e uma queda total passa de 10% em cerca de 30 s. É a mesma escada do ToggleMaster
- **L1, escolha do usuário:** o monitor do Datadog é para agir de imediato, e o SLI e o SLO são para analisar e trabalhar em melhorias. O tempo é medido dentro do servidor: do Brasil, a rede soma ~130 ms numa conexão aberta e ~560 ms na primeira chamada. Com 500 ms no servidor, a primeira chamada passa de 1 s, o limite para o usuário não perder o fluxo
- **L2:** ninguém espera na tela. Com 1 s por doação, o `analytics-service` ainda processa 60 por minuto, e chegam cerca de 9. Com 3 s, ele desiste de esperar o `ngo-service`, e a lentidão vira falha
- **E2:** uma falha já é uma doação que não entra nos totais. O SDK tenta 3 vezes, e o código não reenvia
- **E3:** a mensagem volta para a fila até 5 vezes, a cada 30 s. Um reinício do `ngo-service` pode gerar algumas falhas que se resolvem sozinhas
- **T1:** um reinício rápido do pod acumula 4 ou 5 doações. Com o `analytics-service` parado, o crítico sai em cerca de 2 min 30 s

Os tempos de detecção são contas, sem o atraso do Datadog.

## Alternativas descartadas

**Aviso de latência em 100 ms.** Teria avisado do caso do `GET /donations` uma hora antes do alerta de budget. Mas 100 ms no servidor não pede ação imediata, e um vazamento lento é o trabalho do SLO, que o pegou.

**Aviso de erro em 1%.** Com 20 a 76 requisições por janela, um único erro avisaria em três dos quatro serviços.

**Detecção de anomalia no lugar de limiar fixo.** O normal de erros é zero, então qualquer um viraria anomalia. Na latência, precisa de histórico, e uma piora lenta pode ser aprendida como normal.

**Limiares de latência do ToggleMaster,** de 500 a 2.000 ms por serviço, sem aviso. O de 2.000 ms era o da porta de entrada, que chamava outros serviços a cada requisição. Aqui, nenhuma rota síncrona depende de outro serviço.

**1 e 5 falhas também no E3.** Mais simples, mas avisaria das falhas que se resolvem sozinhas.

## Consequências

- **O caso do `GET /donations` não dispararia o L1.** O p95 do serviço chegou a 182 ms em 24/12. Quem o pega é o aviso de budget do Grafana ([0062](0062-sete-alertas-do-slo-no-grafana.md))
- **Um ponto cego aceito:** só o `donation-service` tem SLO. Nos outros três, uma piora que pare entre 100 e 250 ms, ou um erro constante abaixo de 5%, não aparece em alerta nenhum
- **O E2 avisa com uma única falha, de propósito.** Um request lento passa; a doação fora dos totais fica errada até alguém corrigir

## O que esta decisão não resolve

- **Pouco tráfego.** Com 5 requisições na janela, um erro ou um request lento já é 20%. Em 10 dias, 21 das 418 janelas do `analytics-service` e 18 das 46 do `volunteer-service` tiveram menos de 20. Falta um volume mínimo

  > 25/12/2026 — respondido pela [0079](0079-janela-maior-com-pouco-trafego-e-carencia-na-subida.md): janela de 10 min nos dois, e carência de 5 min na subida.

- **Vários alertas para a mesma falha,** aberto desde a 0074

  > 25/12/2026 — respondido pela [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md): o crítico chama, e o aviso só informa.

- **A conta do T1 quando uma das séries some,** também aberto desde a 0074. É o caso do `analytics-service` parado, e precisa de um teste

  > 25/12/2026 — respondido em parte pela [0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md): pela documentação, a série que falta vale zero. O teste continua pendente.

- **A meta de 100 ms do SLO.** Ela partiu do que o sistema já fazia ([0059](0059-slis-e-slos-do-donation-service.md)). Com usuários reais, seria combinada com quem cuida do produto

## Onde aprofundar

- [*Alerting on SLOs*](https://sre.google/workbook/alerting-on-slos/), do SRE Workbook: a seção *Alerting at Scale*, com as classes de requisição.
- [Os quatro golden signals](https://sre.google/sre-book/monitoring-distributed-systems/), no livro de SRE do Google, com as perguntas para saber se um alerta merece existir.
- [*Response Times: The 3 Important Limits*](https://www.nngroup.com/articles/response-times-3-important-limits/), do Nielsen Norman Group: 0,1 s, 1 s e 10 s.
