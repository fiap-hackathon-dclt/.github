# 0108 — A falha provocada é um defeito escondido numa funcionalidade, com liga e desliga

**Status:** aceita · **Domínio:** SRE · AIOps · **Data:** 28/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. A trava foi ligada, o celular tocou, a IA apontou os dois PRs certos e o revert resolveu. O [resultado](#o-resultado-em-30122026) está abaixo

> Responde como provocar o erro no `donation-service`, em aberto desde a [0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md). As três falhas sem custo de budget daquela ADR continuam valendo.

## Contexto

O ciclo de ITSM e o auxiliar com IA estão prontos, e nenhum dos dois passou por uma falha de verdade. O usuário quer casos bem realistas, com o defeito no código, e uma opção de ligar e desligar para simular quando precisar.

O cuidado principal é a IA. Ela lê o título e as linhas dos PRs. Se algo ali contar que é uma simulação, ela acerta sem investigar.

## Decisão

**Uma trava de doação repetida no `POST /donations`, com defeitos de propósito, desligada por padrão** ([microservices#33](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/33)). A ideia é boa: num clique duplo, a segunda doação é recusada. O problema está em como ela foi feita:

| Defeito | O que causa |
|---|---|
| Nunca esquece as doações que viu | A mesma pessoa não consegue doar o mesmo valor de novo. **É a causa principal:** o erro sobe sozinho com o tempo |
| Arredonda o valor | R$ 50,10 e R$ 50,40 viram a mesma doação |
| Responde 500, e não 409 | A recusa conta como erro do serviço e gasta o budget |
| Marca antes de gravar | Se o banco falhar, a nova tentativa é recusada, e a doação nunca foi gravada. Achado na revisão, e aceito |

**Liga e desliga por PR no `solidarytech-gitops`:** `BLOCK_DUPLICATES: "true"` no `donation-service`. Para desligar, é só reverter esse PR.

**O que esperar depois de ligar,** em 3.000 simulações com o código real, dois pods e o tráfego de 28/12:

| Minutos | Erro | Erros somados | Do budget de 28/12 |
|---|---|---|---|
| 5,5 | Passa de 5%: **SEV2**, o celular toca e a IA começa | ~30 | 18% |
| 8 | Passa de 10%: **SEV1** | 64 | 37% |
| 12 | 20% | 135 | 79% |
| 15 | 25% | 201 | 118% |

**O que a IA precisa entregar:** apontar o PR, recomendar o revert para a falha parar e, depois, com calma, a correção do trecho ([0099](0099-perguntas-fixas-e-depois-a-ia-livre.md)).

## Por que assim

- **O erro cresce, em vez de cair tudo de uma vez.** Passa pelo SEV2 antes do SEV1, e mostra se dá para agir a tempo
- **São dois PRs, separados no tempo.** Um traz o defeito, e o outro o acorda. É o caso em que olhar só a última mudança não basta
- **Reverter funciona e é rápido.** Os pods reiniciam com a memória limpa. Em 28/12, uma mudança no gitops levou 4 min e meio até o cluster, e um merge no código, 9 min

## Alternativas descartadas

**Uma opção chamada "simular falha".** A IA leria a resposta no nome.

**Uma variável errada,** como nas três falhas da 0082. A resposta estaria na linha alterada.

**Um laço que consome CPU ou memória.** Os limites do pod seguram o estrago antes de ele chegar aos nós.

**Um vazamento de conexões do banco.** Fica para depois, na conversa sobre a infra, a pedido do usuário. Tem uma armadilha: pela leitura do código, com o banco sem conexão livre, o pod novo não sobe, e desligar a opção não resolveria.

## Consequências

- **Gasta de 80% a 120% do budget, se durar de 12 a 15 min.** O budget de 28/12 é de 171 erros, em 171 mil requisições. Cada dia de 10 h no ar soma cerca de 50 erros a ele: esperar alivia a conta
- **O alerta rápido do SLO e o aviso de 50% do budget também devem disparar,** pela conta, entre 8 e 12 min ([0062](0062-sete-alertas-do-slo-no-grafana.md))
- **Doações de verdade seriam recusadas.** Aqui o tráfego é sintético
- **O defeito está escrito em lugares públicos:** nesta ADR e na descrição do PR. O auxiliar não lê nenhum dos dois. Por isso as ADRs e os desafios só viram fonte dele depois do exercício

## O que saber no dia

- **`"true"` vai entre aspas.** Sem elas, o Argo CD não consegue aplicar
- **Nenhum deploy do `donation-service` antes do exercício.** A IA abre o PR da versão que está no ar. Com outra versão, o PR do defeito sairia da lista
- **Um deploy no meio zera a memória** e atrasa a falha

## O resultado, em 30/12/2026

O [gitops#43](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/43) ligou a trava, e o revert, [gitops#49](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/49), a desligou. O usuário assumiu o chamado e fez o revert. Os horários são de Brasília.

**A falha durou cerca de 17 min,** pelos quatro horários da [0091](0091-mttr-sai-do-registro-de-cada-incidente.md):

| Horário | Quando | De onde vem | Tempo até ele |
|---|---|---|---|
| Começou | 9h51min30 | Prometheus, primeira medida fora da meta | |
| Avisou | 9h56 | PagerDuty | ~4 min 30 s |
| Assumiu | 9h57 | PagerDuty | ~1 min |
| Voltou | 10h08min23 | Prometheus, primeira medida de volta à meta | ~11 min 30 s |

Do chamado à volta, o tempo foi gasto assim:

| Hora | O que houve |
|---|---|
| 9h58min09 | O diagnóstico chega ao Slack |
| 10h00min15 | O PR de revert é aberto |
| 10h02min02 | O merge do revert |
| 10h03 | Os dois pods estão sem a trava |
| 10h08min23 | A medida chega a 0%. Estes 5 min são o tamanho da janela do alerta |

**A simulação acertou o ritmo.** Os tempos contam a partir de 9h49, com a trava nos dois pods:

| | Simulado | Medido |
|---|---|---|
| Passa de 5% | 5,5 min | 5 min 50 s |
| Passa de 10% | 8 min | 7 min 57 s |
| Doações recusadas | 135 a 201, em 12 a 15 min | ~172, em 14 min |
| Do budget de 30 dias | 80% a 120% | 72% |

**A IA entregou o que precisava:**

| O esperado | O que ela disse |
|---|---|
| Apontar o PR | Os dois: o #43, que ligou a trava, e o [#33](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/33), que trouxe o defeito. Descartou o banco e a fila, com 0 falhas em 104 amostras de cada |
| Recomendar o revert | Reverter o #43, e avisou do risco: voltar a aceitar doação repetida |
| Depois, a correção | Um identificador da requisição, guardado fora da memória e marcado só após gravar a doação. Cobre dois dos quatro defeitos: faltaram o valor arredondado e o 500 no lugar do 409 |

**Este caso ajudou a IA.** O log dizia "doação repetida", quase as palavras do título do PR, e só um PR tinha entrado na última hora. O teste prova o fluxo, e não que ela acerte uma falha sem pista.

**Outros avisos:** os três alertas de erro do SLO, no Grafana, e o Watchdog, às 10h02 ([0089](0089-ia-do-datadog-vigia-deploys-e-logs.md)). Nenhum chamou.

**O que ficou para melhorar:**

- **Um segundo incidente abriu depois da volta** ([desafio 0056](../desafios/0056-segundo-incidente-depois-da-volta.md))
- **A IA demora a começar.** Dos 2 min 46 s entre o alerta e o diagnóstico, 34 s são dela. O Datadog leva 62 s para iniciar o workflow e 40 s para executá-lo, e o Job nasce 30 s depois
- **O "desde" da mensagem está errado:** ela escreveu 9h57, a hora do workflow, e o alerta abriu às 9h55

  > 30/12/2026 — corrigido no [PR #60](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/60) ([0104](0104-datadog-acorda-a-ia-por-um-workflow.md)). Num alerta de teste das 15h13min49, a mensagem disse "desde 15h13".

- **"No ar" apareceu só no #33,** e o #43 também estava
- **Três dos seis Jobs acharam a fila vazia**

## O que esta decisão não resolve

- **O dia e o roteiro:** as telas, os registros e quem faz o quê

  > 30/12/2026 — feito. O usuário fez os merges, assumiu o chamado e abriu o revert.

- **O destino da trava depois do exercício:** corrigir os quatro defeitos ou tirar o código
- **O Watchdog do Datadog** ([0089](0089-ia-do-datadog-vigia-deploys-e-logs.md)). Ele compara versões, e ligar uma opção não cria uma. Continua valendo a falha do `volunteer-service`

  > 30/12/2026 — ele não apontou uma versão, mas percebeu a alta de erros no `POST /donations`. A falha do `volunteer-service` continua valendo, para o deploy com defeito.

## Onde aprofundar

- [*Feature Toggles*](https://martinfowler.com/articles/feature-toggles.html), de Pete Hodgson, no site do Martin Fowler: os tipos de opção de liga e desliga e o custo de cada uma.
- [*Making retries safe with idempotent APIs*](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/), na AWS Builders' Library: por que reconhecer um pedido repetido por um código enviado pelo cliente, e não comparando os dados, como a trava faz.
