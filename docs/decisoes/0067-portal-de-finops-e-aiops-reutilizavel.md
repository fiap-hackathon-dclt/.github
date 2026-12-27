# 0067 — Um portal de FinOps e AIOps reutilizável em outros projetos (ideia em aberto)

**Status:** proposta · **Domínio:** FinOps · AIOps · **Data:** 20/12/2026 · **Fase:** 5

> Registro de uma ideia para discutir **depois do obrigatório**. **Nada aqui está decidido.** A ideia fica guardada com o que já se sabe e com as perguntas que faltam responder.
>
> 27/12/2026 — a parte de AIOps começou, em separado do portal ([0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md)), e o portal ficou em fatias ([0102](0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md)). A primeira só grava os passos da IA. A parte de FinOps continua em aberto, para depois da entrega.

## Contexto

A frente de FinOps do enunciado pede quatro coisas: as tags obrigatórias, o rightsizing por métrica medida, o forecast mensal e pelo menos uma recomendação nativa do provedor. Nenhuma delas exige um portal.

A ideia do usuário é um microsserviço com um portal que centralize FinOps, no espírito da CAST AI. Ele quer juntar nele a parte de AIOps e fazer um serviço **reutilizável em outros projetos**, e não só neste. A parte de AIOps conversa com o copiloto da [0032](0032-copiloto-de-troubleshooting-com-ia.md), também em aberto.

A ordem combinada em 20/12 é atacar primeiro o obrigatório e pensar no portal depois.

## A ideia

Um portal fino, só de leitura, que reúne o que as ferramentas prontas já calculam e acrescenta o que elas não mostram:

| Informação | Fonte | Já existe pronto? |
|---|---|---|
| Custo por serviço e namespace | OpenCost | Sim, com tela própria |
| Requests contra uso real | KRR, lendo o Thanos | Sim, por linha de comando |
| Gasto real e previsão | AWS Cost Explorer | Sim, no console |
| Recomendação nativa | AWS Cost Optimization Hub | Sim, no console |
| **Cobertura das tags obrigatórias** | APIs da AWS | Não neste formato |
| **Custo por doação** | Custo ÷ doações processadas | Não |

O valor próprio está nas duas últimas linhas. Num serviço reutilizável, o "custo por doação" vira **custo por unidade de negócio**, com a unidade definida por quem o instala.

## O que já foi levantado (20/12/2026)

| Tema | O que se sabe |
|---|---|
| CAST AI | O forte é a automação: rightsizing, compactação de pods em menos nós e spot. Aqui, o Karpenter já cuida dos nós e do spot ([0031](0031-stage-addons.md)). O site oferece 30 dias de teste e um modo só de leitura. Um plano gratuito permanente não foi confirmado |
| OpenCost | Projeto em incubação na CNCF. Aloca custo até o container, inclui custos de fora do cluster e tem tela própria |
| KRR | Ferramenta de linha de comando, com licença MIT. Recomenda requests e limits a partir do Prometheus e aceita o Thanos |
| Cost Explorer | A API cobra US$ 0,01 por requisição paginada. Os dados atualizam pelo menos uma vez a cada 24 h, então uma consulta por dia, guardada, basta |
| Compute Optimizer | Alimenta as recomendações de rightsizing do Cost Optimization Hub. Pede 30 h de métricas em 14 dias para EC2 e RDS, e 30 h seguidas com o volume anexado para EBS |

## O que o reuso pede

- **Nada da SolidaryTech no código:** tags exigidas, nome do cluster, moeda e unidade de negócio entram por configuração
- **Fontes com interface padrão:** qualquer endpoint compatível com Prometheus, e não o Thanos deste cluster
- **Repositório, imagem e chart Helm próprios**, com versão, para outro projeto instalar sem copiar código

## Alternativas em avaliação

- **Só ferramentas prontas, com um dashboard no Grafana:** sem serviço novo. Se bastar, inclusive para o custo por unidade de negócio, o portal não precisa existir
- **O portal fino descrito acima**
- **Um clone da CAST AI, com automação:** repete o que o Karpenter já faz e exige permissão de escrita no cluster
- **Usar a própria CAST AI:** pronta, mas um SaaS de terceiro com acesso ao cluster

## Riscos já identificados

- **A recomendação nativa, que é obrigatória, pode vir vazia.** O ambiente fica no ar ~10 h por dia e é recriado toda manhã, e o Compute Optimizer pede 30 h. É dedução a partir da documentação, e não foi testada. Vale com ou sem portal, e precisa de teste cedo na frente de FinOps
- **O histórico não pode morar no cluster**, que é destruído toda noite
- **Generalizar cedo demais:** com um projeto só, é difícil saber o que de fato varia entre projetos
- **Uma tela expõe custos e recursos da conta**, e precisa de autenticação, que os serviços de hoje não têm

## Perguntas em aberto

- FinOps e AIOps num serviço só ou em dois? Os ritmos são diferentes: o portal fica sempre no ar e lê custo uma vez por dia, e o copiloto da 0032 roda só quando chega um alerta. As permissões também são
- O Grafana basta como tela?
- Em que linguagem, e com que tela?
- Qual o escopo de uma primeira versão?

## Onde aprofundar

- [OpenCost](https://opencost.io/docs/) e [KRR](https://github.com/robusta-dev/krr)
- [Preço da API do Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/)
- [Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html) e os [requisitos do Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/requirements.html)
- [CAST AI](https://cast.ai/), como referência de produto
