# 0057 — Thanos Receive no lugar do sidecar, com disco EBS e desligamento antes do destroy

**Status:** aceita · **Domínio:** Observabilidade · IaC · FinOps · Disaster Recovery · **Data:** 17/12/2026 · **Fase:** 5 · **Validação:** validada em 17/12. A V4 foi validada no destroy manual das 18:10 UTC. O `eks-cleanup` apagou as Applications, e o Receive, ao ser desligado, enviou o bloco aberto: no bucket há um bloco dele das 18:00 às 18:11 UTC. O job novo registrou "Nenhum disco órfão: o PVC levou o disco junto", e nenhum disco do driver sobrou na conta. A V1, a V2, a V3, a V5 e a V6 foram validadas no mesmo dia:

- O Prometheus envia por `remote_write` sem falhas e com atraso de 0 s. O Query lê o Receive e o Store Gateway e deduplica (42 séries de `up` viram 21).
- Um ingestor e um roteador rodam no baseline.
- O disco é gp3, de 10 GiB, criptografado, na zona do nó, com as tags obrigatórias e as do driver.
- A IRSA do Receive lê e grava, mas não apaga, no simulador do IAM. A role do sidecar foi removida.
- O ingestor usou de 804 a 853 MiB na primeira meia hora.

## Contexto

A [0056](0056-thanos-sem-disco-antes-do-slo.md) aceitou perder, a cada destroy, o bloco ainda aberto do Prometheus. O sidecar só envia blocos fechados, e o Prometheus só fecha um bloco quando a parte mais recente passa de 3 h (1,5 vez o bloco de 2 h). A perda vai até ~3 h, com média perto de 2 h. O sidecar entrou no ar em 17/12.

O usuário achou a perda grande e pediu alternativas. A pesquisa mostrou três coisas:

- O sidecar não consegue enviar o bloco aberto. A issue [#7295](https://github.com/thanos-io/thanos/issues/7295) e o PR [#7359](https://github.com/thanos-io/thanos/pull/7359), de um endpoint de flush, estão abertos desde 2024. Os mantenedores apontam o risco de blocos sobrepostos
- O operator aceita blocos menores (`blockSize`), com mínimo recomendado de 1 h para coleta a cada 30 s. A perda cairia para até ~1,5 h, sem zerar
- O Thanos Receive, ao ser desligado, fecha e envia o bloco aberto. Está no [changelog](https://thanos.io/tip/thanos/changelog.md/) da v0.42.3, como correção: "Preserve upload on shutdown behaviour"

## Decisão

| # | Decisão |
|---|---|
| **V1** | **O Prometheus envia por `remote_write` a um Thanos Receive**, no lugar do sidecar (supera a parte do sidecar na R3 da [0050](0050-prometheus-em-duas-zonas-com-thanos.md) e na H4 da 0056). O Query lê os dados recentes do Receive e o histórico do Store Gateway. O usuário escolheu assim para zerar a perda no destroy e para aprender o modelo em que os clusters empurram os dados para um ponto central |
| **V2** | **Um ingestor só** (fator de replicação 1), com o roteador que o chart põe na frente, sem estado, os dois nos nós on-demand (`role: baseline`) |
| **V3** | **Um disco EBS gp3 de ~10 GiB por PVC no Receive** (supera a H1 da 0056 no Receive). O driver EBS CSI é ligado no `infra`, com a role IRSA que o módulo EKS já cria. O StorageClass é gp3, criptografado, com `WaitForFirstConsumer` e as tags obrigatórias por `tagSpecification`. O disco protege o bloco aberto quando o pod muda de nó na mesma zona. O usuário considerou um disco pequeno um preço justo para não perder dados |
| **V4** | **Antes do destroy, a esteira desliga o Receive com calma**, para ele fechar e enviar o bloco aberto, **e apaga o PVC** enquanto o driver está vivo, para o disco não ficar órfão (supera a H3 da 0056: a perda no destroy deixa de ser aceita) |
| **V5** | **O Prometheus continua em `emptyDir`**, com as 2 réplicas por zona (R1) e o rótulo `cluster`. Sem o sidecar, ele só coleta e repassa em segundos |
| **V6** | **A role IRSA `sidecar` vira `receive`**, com as mesmas ações (`ListBucket`, `GetObject` e `PutObject`), na service account do Receive |

Continuam valendo: da 0050, a R1, a R4, a R5 e a R6; da 0056, a H2, o chart `stevehipwell/thanos` guardado no Git e os controles da H5, além do bucket e das roles do Store Gateway e do Compactor.

## Alternativas descartadas

**Ficar com o sidecar e aceitar até ~3 h.** É o estado da 0056.

**`blockSize: 1h` no sidecar.** A perda cairia para até ~1,5 h, com uma linha no values, mas não zera.

**Snapshot do TSDB e envio manual no destroy.** É o contorno que o upstream não aceitou em dois anos, com o risco de sobreposição apontado pelos mantenedores.

**Dois Receives replicados, em `emptyDir`.** Protegeriam também contra a queda de uma zona, mas dobram a memória do Receive e exigem a hashring.

**Um Receive em `emptyDir`.** Perde o bloco aberto quando o pod muda de nó.

**Disco no Prometheus.** No modelo de empurrar, ele não guarda nada que precise durar.

**O Receive num cluster central, fora do ambiente.** É o desenho de mercado para vários clusters, mas exige um cluster sempre ligado.

## Consequências

- A perda no destroy vai a ~0 se o passo da esteira funcionar. O envio no desligamento já foi corrigido uma vez, na v0.42.3, e precisa ser testado aqui
- Se uma zona cair, o Receive fica fora até ela voltar, porque o disco EBS fica preso à zona. Enquanto isso, o Prometheus segura as amostras na fila do `remote_write`
- O Receive guarda as séries recentes das duas réplicas do Prometheus (~107 mil cada, medido em 17/12). A estimativa é de 1 a 2 GiB de memória, a medir
- O disco custa US$ 0,08 por GB-mês, cerca de US$ 0,30/mês com 10 GiB e o ambiente ~10 h por dia. As peças novas são o driver, a role dele, o StorageClass, as tags e a limpeza no destroy
- O sidecar que entrou no ar em 17/12 sai do Prometheus. As 2 réplicas e o rótulo `cluster` ficam
- A etapa 4 passa a instalar o Receive, além do Query, do Store Gateway e do Compactor

## O que esta decisão não resolve

- A queda de uma zona, aceita como risco
- O Receive num cluster central, para vários clusters
- O tamanho da memória do Receive e da retenção local dele, definidos ao implementar

## Onde aprofundar

O [Thanos Receive](https://thanos.io/tip/components/receive.md/), as [tags do driver EBS CSI](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/docs/tagging.md) e a issue [#7295](https://github.com/thanos-io/thanos/issues/7295), que acompanha um flush no sidecar.
