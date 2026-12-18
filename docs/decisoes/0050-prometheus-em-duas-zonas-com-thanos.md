# 0050 — Observabilidade resiliente: Prometheus em duas zonas, com o histórico no S3 pelo Thanos

**Status:** aceita, exceto na R2 e na ordem, superadas pela 0056, e no sidecar da R3, superado pela 0057 · **Domínio:** Observabilidade · Disaster Recovery · **Data:** 14/12/2026 · **Fase:** 5 · **Validação:** parcial. A R1, a R3 e a R4 foram validadas em 17/12. As duas réplicas do Prometheus subiram em us-east-1a e us-east-1b, com anti-afinidade `hard`. O Query deduplica: eram 46 séries de `up` sem dedup e 23 com ela; depois, com o Receive, 42 e 21. O Store Gateway serve os blocos do S3 (das 12:09 às 14:00 UTC), e o Compactor sincroniza o bucket sem erro. A fonte de dados padrão do Grafana aponta para o Query. Faltam a retenção de 30 dias, que só se confirma com o tempo, e a R6, na frente de DR

> **17/12/2026 — superada em parte pela [0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md).** Caiu o sidecar da R3: o Prometheus envia por `remote_write` a um Thanos Receive, que fecha e envia o bloco aberto ao ser desligado, antes do destroy. O disco volta, mas no Receive, e não no Prometheus, então a R2 continua superada. Continuam valendo a R1, o resto da R3 (o Query, o Store Gateway e o Compactor com 30 dias), a R4, a R5 e a R6.

> **17/12/2026 — superada em parte pela [0056](0056-thanos-sem-disco-antes-do-slo.md).** Caiu a R2: o ambiente é destruído toda noite, e um disco EBS não guardaria nada de um dia para o outro, além de deixar volumes pagos a cada destroy. O Prometheus segue em `emptyDir`, e o driver EBS CSI continua desligado. Caiu também a ordem: o Thanos vem antes do SLO. Continuam valendo a R1, a R3, a R4, a R5 e a R6. A 0056 registra ainda a perda de até ~3 h por destroy, porque o sidecar só envia os blocos fechados, e a escolha do chart `stevehipwell/thanos` para o Query, o Store Gateway e o Compactor.

## Contexto

A frente de SRE precisa de um SLO com janela de 30 dias. A O5 da [0038](0038-observabilidade-collector-no-meio-pilha-no-gitops.md) deixou o Prometheus num `emptyDir` com retenção de 24 h: ele zera a cada destroy, e o cluster nem tem o driver EBS CSI.

A primeira ideia foi um EBS fixo no stage `foundation`, que nunca é destruído, ligado ao Prometheus por um PV estático. Resolve a persistência, mas prende o Prometheus a um disco só, numa zona de disponibilidade só. O DR também é um tópico do PCN, e a observabilidade deveria sobreviver à perda de um disco, de uma zona e, depois, de uma região.

## Decisão

| # | Decisão |
|---|---|
| **R1** | **Duas réplicas do Prometheus, uma em cada zona** (`topologySpreadConstraints`) |
| **R2** | **Um disco dinâmico gp3 por réplica**, de um StorageClass com `WaitForFirstConsumer`: o disco nasce na zona onde a réplica subiu. O driver EBS CSI passa a ser ligado. O disco guarda só algumas horas |
| **R3** | **Thanos:** o sidecar envia os blocos do Prometheus para um bucket S3 no `foundation`; o Query junta as réplicas e remove as duplicatas; o Store Gateway lê o histórico; o Compactor aplica a retenção de 30 dias ou mais |
| **R4** | **O Grafana lê do Thanos Query.** As regras de SLO usam o mesmo PromQL |
| **R5** | **Sem snapshot do disco do Prometheus:** o S3 já é a cópia durável. A prática do snapshot vale para o RDS das doações, na frente de DR |
| **R6** | **O bucket fica pronto para ser replicado para a região secundária**, como parte da frente de DR |

A ordem: primeiro o SLO e o dashboard no Prometheus atual, com janelas curtas; depois esta decisão; por último, a replicação do bucket, junto com o DR.

## Alternativas descartadas

**EBS fixo no `foundation`, com PV estático.** Persistente e barato, mas um disco numa zona só: se a zona cai, a coleta para. E não ajuda o DR entre regiões.

**Amazon Managed Prometheus.** Menos operação, mas cobrado por amostra e com menos aprendizado. A replicação entre regiões não foi conferida.

**Snapshot do disco do Prometheus.** Redundante com o histórico no S3.

**Manter o `emptyDir` de 24 h.** A janela de 30 dias ficaria impossível de medir.

**Deixar o ambiente ligado uma semana antes da gravação.** Cerca de US$ 59 (168 h a US$ 0,35/h, medidos na [0029](0029-stage-infra.md)), e o histórico continuaria sem disco persistente.

## Consequências

- A janela de 30 dias é medida de verdade, com as lacunas das noites desligadas. Como o SLI conta requisições, as horas sem tráfego não gastam budget
- A perda de um disco ou de uma zona não apaga o histórico
- A pilha de observabilidade passa de 1 Gi de memória (estimativa; a 0038 mediu cerca de 398 Mi para um Prometheus). O node group base pode precisar crescer
- O driver EBS CSI passa a existir no cluster, e serve também ao banco do DefectDojo, se ele precisar de disco
- O bucket entra no forecast de FinOps
- No documento de frentes da equipe, esta decisão faz parte da frente de DR

## O que esta decisão não resolve

- O tamanho dos discos, a retenção local e a memória real das peças: medidos na implantação
- Se o Loki segue o mesmo caminho, também guardando no S3
- Qual chart instala o Query, o Store Gateway e o Compactor. O `kube-prometheus-stack` já sabe ligar o sidecar

## Onde aprofundar

A documentação do [Thanos](https://thanos.io/tip/thanos/quick-tutorial.md/) e a da [alta disponibilidade do Prometheus](https://prometheus.io/docs/introduction/faq/#can-prometheus-be-made-highly-available).
