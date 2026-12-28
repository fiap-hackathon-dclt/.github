# 0107 — A IA lê a AWS pela role do pod, com três permissões de leitura

**Status:** aceita · **Domínio:** AIOps · Segurança · IaC · **Data:** 28/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 28/12, no cluster, o pod leu a AWS com a role dele e respondeu às três perguntas fixas. Falta a IA usar uma das duas consultas livres

> Responde quais permissões de leitura na AWS, em aberto desde a [0099](0099-perguntas-fixas-e-depois-a-ia-livre.md).

## Contexto

O GitHub mostra o que foi **pedido**. A AWS mostra o que **aconteceu**, inclusive o que alguém fez à mão. E a IA ainda não via os bancos nem as filas.

Na falha do `volunteer-service` em 24/12 ([desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md)), o CloudTrail, o registro da AWS de quem mudou o quê, tem 76 mudanças naquele período. Quase tudo é rotina. Tirando a rotina, sobram duas, e a segunda é a troca da permissão que faltava:

| Hora | O que a AWS mostra |
|---|---|
| 19h10min26s | O Terraform criou o índice na tabela de voluntários |
| 19h18 | *A lista de voluntários começa a dar erro* |
| 19h19min04s | O Terraform trocou a permissão do `volunteer-service` |

## Decisão

- **O pod lê a AWS com a role que já tem.** Nenhuma chave nova
- **Três perguntas fixas, em toda análise:** o que mudou na conta desde 1 h antes do alerta, o estado dos dois bancos, e as medidas dos bancos e das duas filas
- **Duas consultas livres para a IA:** abrir uma mudança e ver como um banco ou uma fila evoluiu no período

| Permissão | Alcance |
|---|---|
| `cloudtrail:LookupEvents` | A conta inteira: a AWS não aceita limite por recurso |
| `cloudwatch:GetMetricData` | A conta inteira: nas medidas dos próprios serviços da AWS, as que usamos, também não há limite por recurso |
| `rds:DescribeDBInstances` | Só os nossos dois bancos |

Um banco ou uma fila só entra na mensagem quando passa do limite:

| O que o código olha | Vira problema | O pior em 6 dias |
|---|---|---|
| CPU do banco | 80% ou mais | 50% |
| Conexões do banco | 60 ou mais, de um teto de no máximo 112 | 4 |
| Disco livre do banco | Menos de 2 GB | 18,3 GB |
| Fila de doações | Mensagem parada há mais de 1 min | 0 |
| Fila de falhas | Qualquer mensagem nova | 0 |
| Estado do banco | Fora de `available` e `backing-up` | Não medido |

> 28/12/2026 — a revisão antes do [PR #30](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/30) manteve os limites e mudou como eles são lidos:
>
> - **Vale o pior valor desde o começo do alerta.** Um pico que já baixou ainda pode ser a causa.
> - **Banco ou fila sem medida não passa por normal.** Sai em "Não consegui ver".
> - **O que uma pessoa mudou nunca é cortado da lista.** Os controladores do cluster cabem numa linha só, para não empurrar a causa para fora da lista.

## Por que assim

- **O filtro olha quem fez, e não o que foi alterado.** O Karpenter, os nós e a esteira de imagem mexem na conta o dia todo. Filtrar pelo serviço alterado esconderia alguém apagando uma fila
- **Onde a AWS não limita, o código limita.** De cada mudança saem só a hora, a ação, o recurso, a role e o pedido. O nome da pessoa, a chave de acesso e o IP de quem fez ficam de fora
- **O IP público vira `[ip]`, e o interno fica.** As regras de rede trazem o IP de quem administra a conta. O interno pode ser a pista ([0103](0103-os-guardrails-da-ia-ficam-no-codigo.md))

## Alternativas descartadas

**Só as perguntas fixas.** Usaria as mesmas três permissões, mas a IA não poderia abrir a mudança. Em 24/12, ela veria que uma permissão foi trocada, e não qual.

**Leitura da conta toda.** A IA consultaria qualquer serviço, e a permissão alcançaria muito mais do que a investigação precisa.

## Consequências

- **Cada análise fica cerca de 3 s mais lenta.** O custo no CloudWatch é de cerca de US$ 0,0001

  > 28/12/2026 — no cluster, as três perguntas levaram menos de 1 s.

- **Quem tomasse o pod leria o histórico da conta,** dos últimos 90 dias. Ele traz mais do que mudanças: também leituras, nomes de usuário e IPs, inclusive os liberados na allowlist. A máscara não protege nesse caso, porque o invasor falaria direto com a AWS. É o preço do alcance que a AWS não deixa limitar. A permissão não dá escrita, e as senhas vêm escondidas nos registros que olhamos
- **Na subida do ambiente, a lista cresce.** Na de 28/12 foram 250 mudanças, que saem agrupadas em 24 linhas para a IA

## O que esta decisão não resolve

- **O CloudTrail atrasa.** Medimos 52 s e 104 s em duas chamadas, e a AWS fala em cerca de 5 min, sem garantia. A troca da permissão em 24/12 poderia não aparecer a tempo. A IA é avisada disso
- **Vários alertas ao mesmo tempo.** O CloudTrail aceita [2 pedidos por segundo](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_LookupEvents.html) por região, na conta inteira. Com quatro leituras ao mesmo tempo, três pararam no meio. A análise usa o que leu e avisa que é só uma parte
- **Se a análise melhora de verdade.** Só uma falha real mostra ([0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md))

## Onde aprofundar

- [*Actions, resources, and condition keys for AWS CloudTrail*](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudtrail.html), na AWS: quais ações aceitam limite por recurso.
- [*Working with CloudTrail event history*](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html), na AWS: o que fica guardado por 90 dias, sem custo.
- [*Amazon RDS metrics*](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-metrics.html), no CloudWatch: o que cada medida do banco significa.
