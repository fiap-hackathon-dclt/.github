# 0108 — A falha provocada é um defeito escondido numa funcionalidade, com liga e desliga

**Status:** aceita · **Domínio:** SRE · AIOps · **Data:** 28/12/2026 · **Fase:** 5 · **Validação:** parcial. O código está no cluster desde 28/12, 19h01, desligado, e a troca dos pods não gerou nenhum erro. Falta ligar: os tempos abaixo são de simulação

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

## O que esta decisão não resolve

- **O dia e o roteiro:** as telas, os registros e quem faz o quê
- **O destino da trava depois do exercício:** corrigir os quatro defeitos ou tirar o código
- **O Watchdog do Datadog** ([0089](0089-ia-do-datadog-vigia-deploys-e-logs.md)). Ele compara versões, e ligar uma opção não cria uma. Continua valendo a falha do `volunteer-service`

## Onde aprofundar

- [*Feature Toggles*](https://martinfowler.com/articles/feature-toggles.html), de Pete Hodgson, no site do Martin Fowler: os tipos de opção de liga e desliga e o custo de cada uma.
- [*Making retries safe with idempotent APIs*](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/), na AWS Builders' Library: por que reconhecer um pedido repetido por um código enviado pelo cliente, e não comparando os dados, como a trava faz.
