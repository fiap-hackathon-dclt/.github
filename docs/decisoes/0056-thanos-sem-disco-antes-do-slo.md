# 0056 — Thanos sem disco, antes do SLO, com os componentes do chart `stevehipwell/thanos`

**Status:** aceita, exceto na H1 no Receive, na H3 e no sidecar da H4, superados pela 0057, e no chart guardado no Git e no sha256 da H5, superados pela 0058 · **Domínio:** Observabilidade · GitOps · FinOps · Segurança · **Data:** 17/12/2026 · **Fase:** 5 · **Validação:** parcial. A H1, a H2, a H4 e a H5 foram validadas em 17/12. O Prometheus segue em `emptyDir`, e o Thanos entrou antes do SLO. Os componentes vêm do `stevehipwell/thanos` 1.24.3, com a imagem por digest. Antes da troca pelo Receive, cada sidecar enviou 2 blocos ao S3 pela IRSA, sem falha, com cerca de 42 MB por réplica a cada 2 h (perto de 1,5 byte por amostra). A H3 foi superada pela 0057

> **17/12/2026 — superada em parte pela [0058](0058-chart-do-thanos-baixado-como-os-outros.md).** Caiu a resposta sobre guardar o pacote do chart no Git: o `stevehipwell/thanos` volta a ser baixado do repositório do autor, como os outros charts. Na implementação, a pasta somou 69 arquivos e exceções que nenhum outro chart tem, e o usuário assumiu os riscos. Cai também o sha256 registrado na H5, que só servia para conferir a pasta. Continuam valendo a versão fixa, a imagem por digest, a revisão do que o chart renderiza e o chart próprio como plano B.

> **17/12/2026 — superada em parte pela [0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md).** Caiu a H3: a perda no destroy deixa de ser aceita. O Prometheus passa a enviar por `remote_write` a um Thanos Receive, que fecha e envia o bloco aberto ao ser desligado, e a esteira o desliga com calma antes do destroy. Caiu o sidecar da H4. Na H1, cai o "driver EBS CSI desligado": o Receive ganha um disco EBS pequeno. Continuam valendo o Prometheus em `emptyDir`, a H2, o chart `stevehipwell/thanos` da H4 e a H5. O número da H3 foi corrigido no lugar: a perda ia até ~3 h, e não ~2 h.

## Contexto

A [0050](0050-prometheus-em-duas-zonas-com-thanos.md) decidiu o Thanos, com um disco EBS por réplica do Prometheus (R2), e pôs o SLO antes dele. Antes de implementar, três fatos mudaram o desenho.

O ambiente é destruído toda noite. Um disco EBS não guarda nada de um dia para o outro: ele só protege contra o pod reiniciar no meio do dia. Os volumes de um StatefulSet ficam para trás quando ele é apagado, e o destroy do cluster deixaria discos pagos e fora do state a cada noite.

O sidecar do Thanos só envia ao S3 os blocos que o Prometheus fecha a cada 2 horas. A documentação avisa que, se ele cair, perdem-se "~2 hours of metrics".

A medição de 16/12 se perdeu no destroy da noite. Em 17/12, o Prometheus tinha 107.434 séries e recebia ~3.750 amostras por segundo, em 19 alvos, com coleta a cada 30 s.

O usuário quer o Thanos pelo conhecimento e por ser um padrão de mercado: uma stack de observabilidade única para vários clusters e aplicações. Ele considerou o Mimir, pelo chart oficial, antes de escolher.

## Decisão

| # | Decisão |
|---|---|
| **H1** | **Sem disco EBS** (supera a R2 da 0050). O Prometheus continua em `emptyDir`, e o driver EBS CSI continua desligado. O histórico de mais de um dia vive só no S3 (R3) |
| **H2** | **O Thanos vem antes do SLO** (supera a ordem da 0050). O usuário escolheu assim por dois motivos: as regras e o dashboard do SLO nascem lendo do Thanos Query, sem retrabalho, e a medição para definir as metas deixa de se perder no destroy |
| **H3** | **Aceita a perda de até ~3 h por destroy, com média perto de 2 h.** O Prometheus só fecha um bloco quando a parte mais recente passa de 3 h. O que está na memória e no WAL do `emptyDir` quando o cluster cai não chega ao S3. O SLO conta só o que chegou |
| **H4** | **O Query, o Store Gateway e o Compactor vêm do chart `stevehipwell/thanos` 1.24.3** (Thanos v0.42.5, imagem oficial `quay.io/thanos/thanos`), num chart embrulho em `platform/observability/`, como os outros. O sidecar vem do próprio `kube-prometheus-stack` |
| **H5** | **Controles sobre o chart:** versão fixa, imagem por digest, o sha256 do pacote registrado (`a772c804…`, igual no repositório clássico e no OCI) e a revisão do que ele renderiza a cada atualização. Um chart próprio é o plano B |

Continuam valendo da 0050: a R1 (duas réplicas, uma por zona), a R3 (sidecar, Query, Store Gateway e Compactor com 30 dias), a R4 (o Grafana lê do Query), a R5 e a R6.

## Alternativas descartadas

**Mimir.** O `mimir-distributed` está sendo descontinuado pela equipe do Mimir e vai para um repositório da comunidade. No 3.x, o chart vem com a ingestão por Kafka ligada e só instala os microsserviços. O perfil `small.yaml` pede cerca de 27 vCPU e 49 GiB, contra os 4 vCPU e 16 GiB do cluster. A vantagem real, o `/ingester/flush` que acabaria com a perda de 2 h, não compensou.

**Amazon Managed Prometheus.** É grátis até 40 milhões de amostras e 10 GB por mês. Com as ~3.750 amostras/s medidas e 10 h por dia, todas as séries passariam de 4 bilhões de amostras por mês, cerca de US$ 248. Só as séries do SLO caberiam de graça, mas sem o aprendizado que motivou o Thanos.

**O disco EBS da R2.** Não guarda nada entre dias e deixaria volumes pagos a cada destroy.

**O chart da Bitnami.** Desde 28/08/2025, as versões fixas das imagens gratuitas foram para o `bitnamilegacy`, sem atualização, e o chart ainda usa o Thanos 0.39.2.

**kube-thanos.** Jsonnet, declarado experimental, com o exemplo ainda no Thanos v0.31.0.

**thanos-operator.** APIs em alpha e nenhuma versão publicada.

## Consequências

- O S3 deve guardar cerca de 13 GB em 30 dias, uns US$ 0,30/mês, antes da compactação. Em 17/12, cada réplica gerou cerca de 42 MB a cada 2 h (perto de 1,5 byte por amostra), e as duas réplicas da R1 dobram o volume
- Os componentes rodam nos nós baseline, que tinham 23% e 24% da memória reservada em 17/12. A segunda réplica do Prometheus (R1) reserva mais 1 GiB
- A ponta final de cada dia de uso some do histórico, e as janelas do SLO têm buracos nesses trechos
- As janelas de mais de 24 h, como a de 30 dias e as de burn rate de 1 e 3 dias, passam do que o Prometheus guarda e são lidas pelo Query
- O chart tem um mantenedor só e não assina as versões. O OpenSSF Scorecard de 12/12 deu 6,3: nota máxima em manutenção, dependências fixadas, testes e workflows seguros, e zero em revisão de código, versões assinadas e política de segurança. O H5 compensa
- O chart renderizado cria 1 Deployment, 2 StatefulSets, 3 Services, 3 ServiceAccounts e 1 Secret. Não cria nenhuma permissão de RBAC, `hostPath` ou container privilegiado. Os 3 containers rodam sem root, com o sistema de arquivos só leitura
- Está no repositório Helm clássico, então o `helm repo add` do CI do gitops funciona

## O que esta decisão não resolve

- Guardar no Git o pacote revisado do chart, em vez de baixá-lo a cada build, contra a regravação de uma versão já publicada

  > **17/12/2026:** respondido. Só o chart do Thanos fica guardado, descompactado em `platform/observability/thanos/charts/thanos/` e declarado no `Chart.yaml` sem `repository`, o que faz o Helm usar a pasta. O CI e o Argo CD renderizam o que foi revisado no PR, sem baixar nada, e uma atualização aparece como diff dos templates. O `.gitignore` passa a ignorar só os `.tgz` baixados. O `LICENSE` (MIT) do repositório do autor vai junto, porque o gitops é público.
  >
  > O critério é o risco. O OpenSSF Scorecard deu nota 0 em revisão de código ao repositório do Thanos, e nota 10 a quase todos os outros 11 charts do projeto (o argo-helm tem 4). A assinatura não diferencia, porque quase nenhum deles publica versões assinadas. Os outros seguem baixados, com a versão fixa. Um repositório ou registry espelho, com varredura e assinatura próprias, fica como evolução para quando houver vários clusters.
- Uma forma de enviar ao S3 o bloco em aberto antes do destroy: nenhuma está documentada para o sidecar
- A varredura de segurança dos manifestos renderizados e das imagens no CI do gitops, que hoje só valida o schema

  > **17/12/2026:** respondido em parte. O `validate.yml` do gitops passa o Trivy `config` em tudo o que renderiza, em modo relatório, sem reprovar nada. A tabela por chart e por regra vai para o resumo do job. Os JSONs, com todas as severidades, ficam 30 dias como artefato, no caminho das esteiras (`solidarytech-gitops/<chart>/<sha>/`), que o parser "Trivy Scan" do DefectDojo lê. Na primeira execução, foram 4 CRITICAL e 27 HIGH. Os 18 do chart base, sem `securityContext` e com escrita no sistema de arquivos, pedem endurecimento. Os 13 dos charts de terceiros, como o node-exporter no host e a leitura de Secrets pelo operator e pelo Reloader, pedem exceção justificada. Só depois disso a varredura passa a bloquear. Continuam em aberto o envio ao S3, que entra com a frente do DefectDojo, e a varredura das imagens.
- A replicação do bucket para a região secundária (R6), na frente de DR

## Onde aprofundar

O [sidecar](https://thanos.io/tip/components/sidecar.md/) e o [Compactor](https://thanos.io/tip/components/compact.md/) do Thanos, o [chart `stevehipwell/thanos`](https://github.com/stevehipwell/helm-charts/tree/main/charts/thanos) e o [OpenSSF Scorecard](https://securityscorecards.dev/).
