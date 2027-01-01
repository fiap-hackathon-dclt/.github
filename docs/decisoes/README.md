# Registro de decisões

Decisões de arquitetura da SolidaryTech. Cada uma registra **o que foi decidido, o que foi descartado e por quê**, desde a primeira linha de código, e não retroativamente.

A série continua o raciocínio do [registro do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/tree/main/docs/decisoes), onde estão as 39 decisões das Fases 3 e 4. Quando a SolidaryTech resolve algo de forma diferente, a ADR daqui cita a de lá e diz o motivo da diferença.

## Formato

Um arquivo por decisão, em `NNNN-titulo-em-kebab.md`. O número é a **ordem de registro**: nunca é renumerado, nunca é reaproveitado.

Na linha 3, sempre: `**Status:** … · **Domínio:** … · **Data:** … · **Fase:** 5`, com `**Validação:**` quando a decisão faz uma afirmação que a execução pode confirmar ou desmentir.

Seções: **Contexto · Decisão · Alternativas descartadas · Consequências · O que esta decisão não resolve · Onde aprofundar.**

- **Alternativas descartadas é obrigatória.** Decisão sem alternativa descartada é relato, não decisão
- **O que esta decisão não resolve** é o que impede a ADR de parecer mais confiante do que é
- **Uma página.** Se não cabe, provavelmente são duas decisões

### Status e Validação são eixos diferentes

`Status` responde **"isto me vincula?"**: `aceita`, `revertida`, `superada por NNNN`, ou `aceita, exceto em X, superado pela NNNN`. Uma ideia registrada para discutir depois leva `proposta`: não vincula nada, e no lugar de *Decisão* e *Alternativas descartadas* traz *A ideia*, *Alternativas em avaliação* e *Perguntas em aberto*.

`Validação` responde **"a execução já confirmou?"**: `em execução`, `não validada`, `parcial`. Ausente significa que não há o que validar, não que ninguém testou.

Uma decisão pode estar aceita e não validada. Misturar os dois eixos num campo só faz o índice mentir.

### Decisão aceita não é reescrita, é superada

A antiga é marcada e ganha, no topo, uma nota datada dizendo **o que caiu e o que continua valendo**. A segunda metade é a que evita jogar fora a parte certa de uma decisão errada. O texto original não é editado.

### Correção factual não é decisão superada

Número errado, citação torta, nome de recurso que nunca existiu: corrige-se no lugar, sem nota. O teste: se a frase corrigida muda **o que foi decidido ou por quê**, é superação; se muda só o que é verdade sobre o mundo, é correção.

### Item em aberto que foi respondido

Quando uma pergunta de *O que esta decisão não resolve* é respondida, o texto original fica, porque era verdadeiro quando foi escrito, e a resposta entra **logo abaixo, em citação e com data**. Não é correção nem superação: a decisão continua intacta, só o mundo mudou de estado. A data importa porque o valor do registro é saber quando se passou a saber.

### O que também se registra

- **A decisão de não fazer.** É o registro que mais se perde e o que mais evita retrabalho
- **A previsão que falhou.** Quando a execução desmente o que uma ADR previu, isso vira ADR nova citando a anterior, com o mecanismo, não só o resultado

---

## Por domínio

As tabelas são escritas à mão: a descrição de cada linha diz por que aquela decisão importa **naquele domínio**, e isso não sai do título.

### AIOps

| # | Decisão | Status |
|---|---|---|
| [0032](0032-copiloto-de-troubleshooting-com-ia.md) | A ideia que deu origem ao auxiliar. O post-mortem automatizado e a IA que age sozinha continuam em aberto | proposta, exceto no diagnóstico |
| [0067](0067-portal-de-finops-e-aiops-reutilizavel.md) | O portal que junta AIOps e FinOps, reutilizável em outros projetos | proposta |
| [0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md) | A IA auxilia, e o diagnóstico final é do analista; só lê, só SEV1 e SEV2 a acordam, e não há teto por dia | aceita |
| [0099](0099-perguntas-fixas-e-depois-a-ia-livre.md) | Primeiro as perguntas de sempre, pelo código e sem tokens; depois a IA consulta o que precisar, até 15 vezes e em 5 min | aceita |
| [0100](0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md) | Grafana e Datadog publicam no SNS, a fila guarda, e o KEDA liga o serviço, que desliga ao terminar | aceita, exceto em como o Datadog publica |
| [0101](0101-openai-com-o-modelo-luna.md) | OpenAI com o Luna, a partir de US$ 5 de crédito; o modelo é configuração, e o Sol é o próximo a tentar | aceita, exceto na máscara |
| [0102](0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md) | Uma tabela é a memória do serviço e guarda cada passo; o portal vem em fatias, sobre esses dados | aceita |
| [0103](0103-os-guardrails-da-ia-ficam-no-codigo.md) | A IA não acessa nada: ela pede, e o nosso código consulta, dentro de limites | aceita |
| [0104](0104-datadog-acorda-a-ia-por-um-workflow.md) | O Datadog publica no tópico por um workflow de um passo, e não pela integração pronta | aceita |
| [0105](0105-a-ia-le-os-traces-pela-api-do-datadog.md) | Uma pergunta fixa e uma consulta livre sobre os traces, pela API, e não pelo MCP Server | aceita, exceto em como a chave chega ao serviço |
| [0106](0106-datadog-ao-lado-da-addons.md) | A chave dos traces chega na mesma lista do Slack e da OpenAI; sem ela, a IA não sobe | aceita |
| [0107](0107-a-ia-le-a-aws-pela-role-do-pod.md) | O que mudou na conta e como estão os bancos e as filas: três perguntas fixas e duas consultas livres | aceita |
| [0108](0108-falha-escondida-numa-funcionalidade-com-flag.md) | A prova da IA: achar o PR que trouxe o defeito e o que o ligou, recomendar o revert e, com calma, a correção | aceita |

### CI/CD

| # | Decisão | Status |
|---|---|---|
| [0001](0001-servicos-juntos-plataforma-separada.md) | Serviços juntos exigem CI por subdiretório e filtro de caminho por serviço | aceita, exceto no `.github` |
| [0002](0002-base-do-togglemaster-copiada-para-a-org.md) | Os workflows do ToggleMaster são copiados e adaptados aqui, por tag nova | aceita |
| [0005](0005-imagens-minimas-com-cache.md) | O build da imagem no CI ganha cache de camadas por serviço | aceita |
| [0019](0019-relatorios-no-s3-importados-pelo-keda.md) | A esteira grava os relatórios dos scanners no S3, só no push para a `main`, sem bloquear | superada por 0116 |
| [0021](0021-workflows-reutilizaveis-v1.md) | `reusable-workflows` v1.0.0: por subdiretório, Go do `go.mod`, `publish` opcional, cache por serviço | aceita |
| [0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md) | Cada scanner gera o relatório antes do gate, para um CRITICAL não deixar de ser enviado | superada por 0116 |
| [0023](0023-testes-fora-do-bandit.md) | No `python-ci` v1.1.0, o Bandit ignora `tests/` e `conftest.py` | aceita |
| [0025](0025-variables-pelo-terraform-segredos-na-aws.md) | As variables das esteiras são gravadas pelo provider `github` do Terraform, sem cópia manual | aceita, exceto nos segredos que uma pessoa digita |
| [0027](0027-esteira-de-iac-e-stage-foundation.md) | `reusable-workflows` v2.0.0: plan sem resumo por IA, Terraform 1.17.2 e state com KMS; plan no PR, apply no merge | aceita |
| [0028](0028-alpine-atualizado-a-cada-build.md) | `python-ci` v2.1.0: o estágio final das imagens Python é refeito a cada build, sem cache | aceita |
| [0030](0030-esteira-de-iac-por-ciclo-de-vida.md) | Um workflow de IaC por ciclo de vida, no desenho do ToggleMaster: `iac-apply`, `iac-destroy` e `iac-foundation` | aceita, exceto no destroy agendado, na aprovação do destroy manual e na expressão do environment |
| [0033](0033-destroy-agendado-em-duas-tentativas.md) | O `schedule` do GitHub não é garantido: o destroy roda fora do minuto cheio e com uma segunda tentativa | superada por 0110 |
| [0035](0035-cd-automatico-com-deploy-key-no-ssm.md) | O CD é um job no workflow do CI, depois da imagem publicada; o `cd.yml` v3.0.0 lê a chave no SSM e tenta o push até 3 vezes | aceita, exceto no ruleset do gitops |
| [0036](0036-dois-rulesets-na-main-do-gitops.md) | O check `Validate manifests` é obrigatório nos PRs do gitops, sem exigir a branch atualizada: cada deploy desatualizaria todos os PRs | aceita |
| [0037](0037-ci-e-cd-no-mesmo-workflow-por-servico.md) | CI e CD no mesmo arquivo por serviço, com o nome do serviço: o deploy fica preso à execução que testou a imagem, sem o `workflow_run` do ToggleMaster | aceita |
| [0039](0039-environment-production-sem-aprovacao.md) | O destroy manual roda depois de digitar `DESTROY`, sem esperar aprovação: quem dispara era o mesmo login que aprovava | aceita |
| [0040](0040-segredo-digitado-entra-pelo-github.md) | O `IaC — Foundation` ganha o botão e um job que copia os segredos do environment `production` para a AWS antes do Terraform | aceita, exceto no workflow da conta do Datadog |
| [0041](0041-workflow-proprio-para-a-observabilidade.md) | `IaC — Observability`, separado da `foundation`: trocar a key do Datadog não roda o Terraform da plataforma | aceita |
| [0042](0042-environment-production-e-o-que-muda-producao.md) | Todo job que muda produção declara o environment: a aba *Deployments* vira o histórico de applies e destroys | aceita |
| [0043](0043-destroy-agendado-so-de-madrugada.md) | O agendado confere a hora em Brasília e só derruba entre 00:00 e 06:59; o GitHub chegou a entregá-lo 9 horas atrasado | superada por 0110 |
| [0065](0065-stage-datadog-e-monitor-de-queda-total.md) | O stage `datadog` entra na matriz do plan, como job depois do `addons` no apply e como o primeiro a cair no destroy, com uma esteira própria para `datadog/**` | aceita, exceto em de onde o Terraform lê as keys e na ordem do apply |
| [0069](0069-terraform-do-datadog-le-as-keys-da-aws.md) | O `IaC — Observability` grava também a Application key do Datadog; a biblioteca de workflows não muda | aceita |
| [0070](0070-stage-datadog-no-apply-e-no-observability.md) | O `datadog` entra no `IaC — Apply` e no `IaC — Observability`, na mesma fila | aceita, exceto na checagem do cluster |
| [0071](0071-plan-do-datadog-com-a-permissao-que-ja-existe.md) | O `datadog` entra na matriz do plan como não obrigatório: a consulta errada aparece no PR, e a falha não trava o merge | aceita |
| [0106](0106-datadog-ao-lado-da-addons.md) | Dois jobs da esteira de subida passam a rodar juntos; o destroy continua em fila, com a `datadog` primeiro | aceita |
| [0110](0110-destroy-so-pelo-botao.md) | O `iac-destroy` perde o agendamento e a trava da madrugada: dos 51 agendados que chegaram, nenhum veio na hora | aceita |
| [0112](0112-servicos-e-gitops-no-defectdojo.md) | As esteiras dos 5 serviços passam a enviar os relatórios; a do GitOps vem em seguida, e a do IaC fica para depois | superada por 0116 |
| [0115](0115-reescanear-o-que-esta-em-producao.md) | A esteira só barra: o envio de relatórios ao DefectDojo sai depois que o CronJob for provado | superada por 0116 |
| [0116](0116-defectdojo-aposentado.md) | Cada scanner volta a rodar uma vez só, direto no gate; o Gosec e o Bandit continuam só informando | aceita |

### GitOps

| # | Decisão | Status |
|---|---|---|
| [0001](0001-servicos-juntos-plataforma-separada.md) | O estado desejado do cluster tem repositório próprio, e o CD escreve nele | aceita, exceto no `.github` |
| [0018](0018-defectdojo-no-eks-pelo-argo-cd.md) | O DefectDojo entra pelo chart oficial, gerido pelo Argo CD | superada por 0116 |
| [0031](0031-stage-addons.md) | O Argo CD sobe com a root application em `applications/` do `solidarytech-gitops`: tudo o que estiver lá entra no cluster | aceita, exceto em quem grava a senha do Argo CD e no acesso só por túnel |
| [0034](0034-gitops-servicos-no-cluster.md) | Layout do ToggleMaster: um chart base, um values por serviço, onde o CD grava a tag; segredo, migration e `Deployment` em ondas | aceita, exceto no acesso só por `ClusterIP` |
| [0035](0035-cd-automatico-com-deploy-key-no-ssm.md) | A `main` do gitops só aceita PR validado, com uma exceção: a deploy key do CD, que grava a tag direto | aceita, exceto no ruleset do gitops |
| [0036](0036-dois-rulesets-na-main-do-gitops.md) | Dois rulesets: a deploy key pula o PR, mas ninguém apaga a `main` nem reescreve o histórico de promoções | aceita |
| [0038](0038-observabilidade-collector-no-meio-pilha-no-gitops.md) | Collector, Prometheus, Grafana e Loki entram por `platform/observability/`, cada chart de terceiro num chart "embrulho" | aceita, exceto no disco do Prometheus |
| [0044](0044-conta-do-datadog-trocavel.md) | `datadog.enabled` no values do Collector liga e desliga a conta, o exporter e as variáveis; o Reloader reinicia o pod na troca | aceita, exceto na esteira e no nome do stage do Datadog |
| [0046](0046-instrumentacao-dos-servicos.md) | Um bloco `otel` no chart base, ligado por serviço; a lista de causas da métrica fica no values, e mudá-la é um PR sem build | aceita |
| [0051](0051-exposicao-com-dominio-e-allowlist.md) | O Ingress volta ao chart base; o external-dns cria os registros a partir dele, e a lista de IPs vive no gitops | aceita, exceto na delegação do subdomínio, na lista de IPs e no cadastro de voluntários |
| [0053](0053-allowlist-em-prefix-list-liberada-por-script.md) | O Ingress referencia a prefix list pelo ID, numa anotação fixa no template do chart base; nenhum IP no Git | aceita |
| [0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md) | Um chart próprio em `platform/trafego-sintetico/`, com o script num ConfigMap: mudar o script ou desligar o tráfego é um PR | aceita |
| [0056](0056-thanos-sem-disco-antes-do-slo.md) | O Query, o Store Gateway e o Compactor entram por um chart embrulho do `stevehipwell/thanos`; o sidecar, pelo `kube-prometheus-stack` | aceita, exceto no sidecar, na perda no destroy, no disco do Receive e no chart guardado |
| [0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md) | O Prometheus troca o sidecar pelo `remote_write` a um Receive, que entra pelo mesmo chart do Thanos, com um PVC num StorageClass gp3 | aceita |
| [0058](0058-chart-do-thanos-baixado-como-os-outros.md) | O chart do Thanos é baixado do repositório do autor, como os outros embrulhos: sem pasta guardada nem exceção no `.gitignore` | aceita |
| [0061](0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md) | Um chart próprio, `platform/observability/slo/`, com a `PrometheusRule` escrita à mão; mudar uma regra é um PR | aceita |
| [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md) | O Blackbox exporter com Application própria e um `Probe`; a rota de dependências é publicada pelo ingress do serviço | aceita |
| [0066](0066-dashboard-sre-com-cinco-paineis-por-slo.md) | O primeiro dashboard próprio: um JSON num ConfigMap lido pelo sidecar. Uma mudança feita na tela some no próximo sync | aceita |
| [0068](0068-pod-espera-o-alb-antes-de-encerrar.md) | O chart base ganha `preStop` de 15 s e prazo de 45 s para encerrar: vale para os quatro serviços, sem mexer no código deles | aceita |
| [0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md) | O chart base deixa escolher o tipo de caminho do Ingress: o `volunteer-service` publica só `/volunteers`, exato | aceita, exceto na divisão das chamadas |
| [0113](0113-importador-do-defectdojo-em-shell.md) | Um script num ConfigMap, na imagem oficial da AWS CLI, sem imagem própria | superada por 0116 |
| [0114](0114-defectdojo-pelo-dominio.md) | O Ingress do DefectDojo entra no ALB compartilhado, com as mesmas anotações do Grafana | superada por 0116 |
| [0115](0115-reescanear-o-que-esta-em-producao.md) | Um CronJob no chart do DefectDojo lê na `main` do gitops as tags em produção e entrega direto na API interna | superada por 0116 |
| [0116](0116-defectdojo-aposentado.md) | A aplicação do DefectDojo, o importador e o CronJob saem do cluster; o KEDA fica, para o `aiops-service` | aceita |
| [0120](0120-blue-green-com-teste-antes-da-troca.md) | O `donation-service` troca de versão pelo Argo Rollouts, com o peso do ALB; o chart base ganha o formato novo, desligado para os outros serviços | superada por 0121 |
| [0121](0121-blue-green-sai-do-projeto.md) | O Argo Rollouts sai do cluster e o `donation-service` volta a ser um `Deployment`; a volta é por PR de reversão, com o ambiente desligado | aceita |

### Documentação

| # | Decisão | Status |
|---|---|---|
| [0004](0004-documentos-de-entrega-no-relatorio.md) | SLI/SLO/SLA, forecast, PCN e ciclo de incidentes vivem no relatório; no Git, só código, READMEs e ADRs | aceita |

### Disaster Recovery

| # | Decisão | Status |
|---|---|---|
| [0003](0003-dr-em-warm-standby-em-outra-regiao.md) | Warm standby em outra região, e o dado das doações replicado fora do cluster | aceita |
| [0050](0050-prometheus-em-duas-zonas-com-thanos.md) | O histórico da observabilidade sai do cluster para um S3 que sobrevive ao destroy e pode ser replicado para a região secundária | aceita, exceto no disco, na ordem e no sidecar |
| [0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md) | O Receive é desligado com calma antes do destroy e envia o bloco aberto; a queda de uma zona fica como risco aceito, porque o disco EBS é preso à zona | aceita |

### FinOps

| # | Decisão | Status |
|---|---|---|
| [0010](0010-consumidor-soma-arrecadacao-por-causa.md) | A métrica de arrecadação tem um rótulo só: no APM, cada série customizada é cobrada | aceita |
| [0011](0011-consumidor-em-go-pelo-custo-de-execucao.md) | Medido parado: Go com 3,8 MiB e 26,6 MB, contra 62 MiB e 137 MB em Python. Requests menores põem mais pods por nó | aceita |
| [0012](0012-totais-do-consumidor-no-dynamodb.md) | Sob demanda: custo quase zero com a tabela parada, sem outra instância paga 24 horas por dia | aceita, exceto no modelo da causa e do marcador |
| [0013](0013-valor-gravado-no-evento-e-causas-conhecidas-na-metrica.md) | O rótulo da métrica aceita só causas conhecidas: entrada não autenticada não cria séries cobradas | aceita |
| [0016](0016-ranking-le-so-o-dia-e-marcador-expira.md) | O ranking lê uma partição, não a tabela inteira; o TTL apaga os marcadores sem custo | aceita |
| [0020](0020-keda-na-plataforma.md) | O importador do DefectDojo é um ScaledJob: zero pods enquanto ninguém roda a esteira | aceita |
| [0029](0029-stage-infra.md) | US$ 0,35/h ligada, medido: um NAT, EKS fora do suporte estendido, banco `db.t4g.micro` e os recursos de log e monitoramento com custo deixados de fora | aceita, exceto nos workflows de apply e destroy |
| [0030](0030-esteira-de-iac-por-ciclo-de-vida.md) | Destroy agendado toda noite: um esquecimento custa no máximo até a 01:00, e não US$ 8,40 por dia | aceita, exceto no destroy agendado, na aprovação do destroy manual e na expressão do environment |
| [0031](0031-stage-addons.md) | O Karpenter só sobe spot, com teto de 16 vCPU: a base on-demand é o node group fixo | aceita, exceto em quem grava a senha do Argo CD e no acesso só por túnel |
| [0033](0033-destroy-agendado-em-duas-tentativas.md) | A previsão da 0030 falhou na primeira noite: com duas tentativas, um esquecimento custa até a 01:23, ou até as 02:47 | superada por 0110 |
| [0034](0034-gitops-servicos-no-cluster.md) | Requests e limits de cada serviço no values, ponto de partida para o rightsizing por commit; sem autoscaling até haver métrica | aceita, exceto no acesso só por `ClusterIP` |
| [0038](0038-observabilidade-collector-no-meio-pilha-no-gitops.md) | Prometheus e Loki sem disco: sem EBS CSI, sem volume para guardar dados que morrem no destroy da madrugada | aceita, exceto no disco do Prometheus |
| [0043](0043-destroy-agendado-so-de-madrugada.md) | Um agendado atrasado não derruba o ambiente em uso; a rede de segurança de custo continua furada e o destroy manual ao fim do dia segue necessário | superada por 0110 |
| [0047](0047-metricas-http-no-padrao-estavel.md) | Sem o rótulo `http_host` do padrão antigo, um cliente não cria séries novas no Prometheus só por mandar outro `Host`; sem `http/dup`, nada em dobro | aceita |
| [0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md) | Custo a mais perto de zero: o pod cabe na sobra do node group, contra uns US$ 3/mês do Fargate | aceita |
| [0056](0056-thanos-sem-disco-antes-do-slo.md) | Sem EBS: um disco não guardaria nada entre os destroys e deixaria volumes pagos; o histórico no S3 sai por ~US$ 0,30/mês (medido, com as duas réplicas), contra ~US$ 248 no Managed Prometheus | aceita, exceto no sidecar, na perda no destroy, no disco do Receive e no chart guardado |
| [0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md) | Um disco gp3 de ~10 GiB no Receive, ~US$ 0,30/mês, apagado no destroy para não ficar órfão e pago | aceita |
| [0067](0067-portal-de-finops-e-aiops-reutilizavel.md) | Ideia em aberto: um portal fino de FinOps e AIOps, reutilizável, para depois do obrigatório. Traz o alerta de que a recomendação nativa da AWS pode vir vazia num ambiente recriado todo dia | proposta |
| [0101](0101-openai-com-o-modelo-luna.md) | ~US$ 0,01 por análise, contra ~US$ 0,25 num modelo maior; o gasto é gravado a cada uma, com aviso aos US$ 4 dos US$ 5 | aceita, exceto na máscara |
| [0110](0110-destroy-so-pelo-botao.md) | Sem destroy automático, um ambiente esquecido custa cerca de US$ 13 por dia (US$ 0,54 por hora, medido) até alguém derrubar | aceita |
| [0111](0111-disco-e-senhas-do-defectdojo-fora-do-destroy.md) | Um disco de 10 GB guardado, ~US$ 0,80 por mês, contra ~US$ 14 de um RDS sempre ligado | superada por 0116 |
| [0119](0119-aviso-diario-do-credito-da-aws-no-slack.md) | O saldo do crédito da AWS chega ao Slack às 8h (eram três avisos por dia até 30/12), com o gasto por dia e se há cluster no ar; abaixo de US$ 20, chama o canal | aceita |
| [0122](0122-observabilidade-no-mesmo-cluster.md) | Um segundo cluster custaria pelo menos US$ 0,27 por hora, metade a mais do que o ambiente inteiro gasta | aceita |

### IaC

| # | Decisão | Status |
|---|---|---|
| [0002](0002-base-do-togglemaster-copiada-para-a-org.md) | Os módulos do ToggleMaster são copiados para a org, consumidos sempre por tag | aceita |
| [0003](0003-dr-em-warm-standby-em-outra-regiao.md) | A região é parâmetro desde o primeiro módulo; estado da região secundária independente | aceita |
| [0012](0012-totais-do-consumidor-no-dynamodb.md) | Uma tabela pelo módulo `dynamodb`, sob demanda, acessada pelo papel IAM do pod, sem senha | aceita, exceto no modelo da causa e do marcador |
| [0019](0019-relatorios-no-s3-importados-pelo-keda.md) | O bucket de relatórios e a fila de notificação ficam no stage de infra; o bucket tem `force_destroy` | superada por 0116 |
| [0020](0020-keda-na-plataforma.md) | O KEDA entra na plataforma; o operador tem papel IAM próprio, só para ler o tamanho da fila | aceita |
| [0024](0024-bootstrap-em-bash.md) | O backend e as roles da esteira de IaC nascem de um script bash local e idempotente; o resto, no Terraform | aceita, exceto no token do GitHub |
| [0026](0026-provider-aws-6-e-modulos-v1.md) | Provider AWS `~> 6.0`, Terraform `~> 1.17`; módulos na `v1.0.0`, com os exemplos validando o código local | aceita |
| [0027](0027-esteira-de-iac-e-stage-foundation.md) | Stage `foundation` com ECR, role de CI e variable do GitHub, nunca destruída | aceita |
| [0029](0029-stage-infra.md) | Stage `infra`: VPC, EKS 1.37, PostgreSQL 18, DynamoDB, filas, IRSA e segredos, num ambiente que sobe e desce | aceita, exceto nos workflows de apply e destroy |
| [0031](0031-stage-addons.md) | Stage `addons`: a base da plataforma por `helm_release`, lendo o SSM da `infra`; a biblioteca na `v1.2.0` | aceita, exceto em quem grava a senha do Argo CD e no acesso só por túnel |
| [0040](0040-segredo-digitado-entra-pelo-github.md) | O bootstrap encolhe para o que vem antes do Terraform e a deploy key; os parâmetros dos segredos digitados são gravados pela esteira | aceita, exceto no workflow da conta do Datadog |
| [0051](0051-exposicao-com-dominio-e-allowlist.md) | A zona do subdomínio e o certificado no `foundation`, que nunca é destruído; a delegação é o passo manual | aceita, exceto na delegação do subdomínio, na lista de IPs e no cadastro de voluntários |
| [0052](0052-dns-do-dominio-na-cloudflare.md) | O DNS do `vitaolabs.com.br` passa para a Cloudflare, que delega `solidarytech` ao Route 53 por 4 registros NS: a Hostinger não aceita NS em subdomínio | aceita |
| [0053](0053-allowlist-em-prefix-list-liberada-por-script.md) | A prefix list da allowlist no `foundation`, com as entradas fora do Terraform; o destroy a esvazia | aceita |
| [0054](0054-trafego-sintetico-com-k6-no-fargate.md) | O gerador de tráfego no Fargate (ARM64), no stage `infra`: nasce no apply, morre no destroy, e grava o IP do NAT na allowlist | aceita, exceto no Fargate, no script, no liga e desliga, na taxa e na proporção das chamadas |
| [0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md) | O driver EBS CSI volta a ser ligado no `infra`, e a esteira de destroy ganha um passo: desligar o Receive e apagar o PVC antes de derrubar o cluster | aceita |
| [0065](0065-stage-datadog-e-monitor-de-queda-total.md) | Stage `datadog`, com state próprio: os monitores nascem com o ambiente e caem antes dele | aceita, exceto em de onde o Terraform lê as keys e na ordem do apply |
| [0069](0069-terraform-do-datadog-le-as-keys-da-aws.md) | O stage `datadog` lê as keys com `ephemeral`: o valor não vai para o state nem para o plan | aceita |
| [0070](0070-stage-datadog-no-apply-e-no-observability.md) | Um stage, duas esteiras: mudar um alerta não roda a cadeia da infra nem sobe o cluster | aceita, exceto na checagem do cluster |
| [0075](0075-lista-de-voluntarios-por-indice-e-com-todas-as-paginas.md) | A tabela de voluntários ganha um índice por ONG, e a role só pode consultar esse índice | aceita |
| [0092](0092-pagerduty-em-stage-propria-fora-do-destroy.md) | Stage `pagerduty`, com state próprio, a segunda que nunca é destruída; o plan dela não reprova PR | aceita |
| [0104](0104-datadog-acorda-a-ia-por-um-workflow.md) | A conexão, a role e o workflow ficam na stage `datadog`; a cada conta nova, um passo manual libera a Application key | aceita |
| [0105](0105-a-ia-le-os-traces-pela-api-do-datadog.md) | O Terraform cria a chave de leitura na stage `datadog`, e o valor fica no state | aceita, exceto em como a chave chega ao serviço |
| [0106](0106-datadog-ao-lado-da-addons.md) | No apply, a `datadog` espera só a `infra`: a chave que ela cria tem de existir antes de o Argo CD pedir | aceita |
| [0107](0107-a-ia-le-a-aws-pela-role-do-pod.md) | A role do `aiops-service`, na stage `infra`, ganha três ações de leitura | aceita |
| [0109](0109-dashboard-de-incidente-no-datadog.md) | O primeiro dashboard do Datadog entra na stage `datadog` como o JSON exportado da tela, e não em HCL | aceita |
| [0111](0111-disco-e-senhas-do-defectdojo-fora-do-destroy.md) | O disco e as senhas do DefectDojo nascem na stage `foundation`; o banco roda num pod, em cima desse disco | superada por 0116 |
| [0114](0114-defectdojo-pelo-dominio.md) | Um host a mais na stage `foundation`, com o certificado dele | superada por 0116 |
| [0116](0116-defectdojo-aposentado.md) | Saem o bucket, a fila, o disco, o segredo, o certificado e as duas roles que só o DefectDojo usava | aceita |
| [0119](0119-aviso-diario-do-credito-da-aws-no-slack.md) | A primeira Lambda do projeto, na stage `foundation`, para avisar também com o ambiente destruído | aceita |

### ITSM

| # | Decisão | Status |
|---|---|---|
| [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md) | O PagerDuty recebe só o que chama e guarda os horários do incidente, de onde sai o MTTR; o Slack recebe tudo e, depois, o diagnóstico do AIOps | aceita, exceto em de onde sai o MTTR |
| [0084](0084-severidade-por-impacto-e-urgencia.md) | Cada uma das 32 situações de alerta tem nível, prazo e o que vem depois: 3 são SEV1, 5 SEV2, 8 SEV3 e 16 SEV4 | aceita, exceto em quando o E3 toca e em por onde o SEV3 avisa |
| [0085](0085-um-incidente-por-falha.md) | O telefone toca uma vez por falha: o alerta filho fica só no Slack se o pai já falhou, e o que escapar se junta à mão no PagerDuty | aceita |
| [0086](0086-carencia-na-sonda-e-nao-existe-mais-curto-no-dns.md) | A subida não chama ninguém: 10 min de carência na sonda do caminho, e o "não existe" do DNS dura 1 min em vez de 15 | aceita |
| [0087](0087-o-mesmo-aviso-uma-vez-por-subida.md) | Os alertas de SLO avisam uma vez por subida, e não a cada 4 h; o que chama não se altera enquanto está disparado | aceita |
| [0089](0089-ia-do-datadog-vigia-deploys-e-logs.md) | A IA do Datadog entra como SEV4: diz no Slack o que fugiu do normal ou que versão tem defeito, e quem chama continua sendo o monitor com limite | aceita |
| [0090](0090-dashboard-de-negocio-no-grafana.md) | A diretoria não recebe aviso de incidente: quem fala com ela é o Incident Manager, e no lugar do aviso há um dashboard de negócio | aceita |
| [0091](0091-mttr-sai-do-registro-de-cada-incidente.md) | Cada incidente guarda quando começou, avisou, assumiu e voltou; o PagerDuty dá só os dois do meio | aceita |
| [0092](0092-pagerduty-em-stage-propria-fora-do-destroy.md) | O histórico do PagerDuty sobrevive ao destroy da noite, e só essa stage quebra se o plano gratuito acabar | aceita |
| [0093](0093-datadog-chega-ao-slack-por-webhook.md) | O Slack recebe os alertas por um app nosso: trocar a conta do Datadog não pede nenhum clique lá | aceita |
| [0094](0094-pagerduty-recebe-so-o-que-toca.md) | Só SEV1 e SEV2 abrem incidente e tocam até 10 vezes; o SEV3 avisa uma vez no Slack, e a mensagem mostra o nível | aceita |
| [0095](0095-datadog-abre-e-fecha-incidente-por-webhook.md) | Três webhooks, dois que abrem, um por nível, e um que fecha, no lugar da integração nativa: o texto do incidente é nosso | aceita |
| [0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md) | Tocou o celular, a IA investiga: uma hipótese chega ao Slack depois do aviso, e o SEV3 fica sem diagnóstico | aceita |

### Observabilidade

| # | Decisão | Status |
|---|---|---|
| [0006](0006-go-1-27-python-3-13.md) | A linha atual do OTel, sem a trava de versão do ToggleMaster | aceita |
| [0009](0009-consumidor-da-fila-de-doacoes.md) | O trace atravessa a fila: donation-service, consumidor e ngo-service num trace só | aceita, exceto no que o consumidor faz |
| [0014](0014-ong-consultada-por-id-e-causa-desconhecida.md) | Uma métrica de doações para ONG inexistente, como sinal de qualidade de dado, fora da DLQ | aceita |
| [0015](0015-processamento-filho-do-trace-da-doacao.md) | O processamento de cada mensagem é filho do trace da doação, com link: uma linha do tempo só no APM | aceita |
| [0017](0017-analytics-se-declara-doente-quando-o-laco-para.md) | O `/health` responde 503 se o laço parar; logs em JSON | aceita |
| [0010](0010-consumidor-soma-arrecadacao-por-causa.md) | A métrica de arrecadação leva só o rótulo de causa, para não multiplicar séries cobradas no APM | aceita |
| [0032](0032-copiloto-de-troubleshooting-com-ia.md) | A ideia de um copiloto de troubleshooting com a IA da AWS, além do Watchdog do Datadog | proposta, exceto no diagnóstico |
| [0038](0038-observabilidade-collector-no-meio-pilha-no-gitops.md) | A pilha do ToggleMaster com o Collector no meio: os serviços conhecem um endereço só, e a plataforma entra antes do código | aceita, exceto no disco do Prometheus |
| [0041](0041-workflow-proprio-para-a-observabilidade.md) | As contas das ferramentas de observabilidade têm workflow próprio: na troca de trial, gravar a key e remontar a conta é um clique | aceita |
| [0044](0044-conta-do-datadog-trocavel.md) | A plataforma sobe sem conta; uma conta nova se remonta sozinha, pelo Collector e pelo Terraform | aceita, exceto na esteira e no nome do stage do Datadog |
| [0045](0045-collector-envia-pelo-exporter-do-datadog.md) | Exporter e connector do Datadog, como no ToggleMaster, e não o OTLP padrão que o Datadog recomenda hoje: provado e sem plano de trocar de fornecedor | aceita |
| [0046](0046-instrumentacao-dos-servicos.md) | Uma doação vira um trace só; logs por OTLP com o `trace_id`; 100% dos traces, sem o `/health` | aceita |
| [0047](0047-metricas-http-no-padrao-estavel.md) | A mesma métrica HTTP nos quatro serviços: um SLI é uma consulta só | aceita |
| [0048](0048-donation-service-banco-fila-e-desligamento.md) | A passagem pela fila aparece no trace, e um deploy não perde o último lote de telemetria | aceita |
| [0049](0049-analytics-service-sqs-metricas-e-causas.md) | A lista de traces mostra só doações, sem uma leitura da fila a cada 20 s; as métricas de negócio não contam duplicata | aceita |
| [0050](0050-prometheus-em-duas-zonas-com-thanos.md) | O SLO de 30 dias é medido de verdade, e a perda de um disco ou de uma zona não apaga o histórico | aceita, exceto no disco, na ordem e no sidecar |
| [0056](0056-thanos-sem-disco-antes-do-slo.md) | O Thanos vem antes do SLO e sem disco: o histórico de dias fica no S3, e cada destroy perde até ~3 h, o bloco ainda aberto | aceita, exceto no sidecar, na perda no destroy, no disco do Receive e no chart guardado |
| [0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md) | O Receive no lugar do sidecar: os dados saem do Prometheus em segundos, e o destroy deixa de perder o bloco aberto | aceita |
| [0054](0054-trafego-sintetico-com-k6-no-fargate.md) | Tráfego sintético a 1 req/s, com taxa fixa, pelo mesmo caminho de um usuário: sem ele, o SLO não teria o que medir | aceita, exceto no Fargate, no script, no liga e desliga, na taxa e na proporção das chamadas |
| [0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md) | O gerador é um pod no cluster chamando a URL pública: passa pelas mesmas peças que a task do Fargate, sem um segundo orquestrador | aceita |
| [0059](0059-slis-e-slos-do-donation-service.md) | Os SLIs vêm do mesmo histograma HTTP do OTel, contados por requisição; um 502 gerado pelo ALB fica fora deles | aceita |
| [0060](0060-o-alerta-nasce-onde-o-dado-mora.md) | As duas pilhas com papéis separados: o Prometheus mede o acordo, o Datadog detecta e responde; o alerta nasce onde o dado mora | aceita |
| [0061](0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md) | A conta do SLI vive numa série gravada só; nenhuma janela de 1 dia ou mais roda no Prometheus, que só guarda o dia | aceita |
| [0062](0062-sete-alertas-do-slo-no-grafana.md) | Os alertas de SLO no Grafana, pelo Thanos Query, que já deduplica as réplicas e tem o mês; sem Alertmanager | aceita, exceto no tempo da sonda |
| [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md) | A sonda sai pelo NAT e volta pela URL pública; a rota dela fica fora da telemetria do SLI | aceita |
| [0065](0065-stage-datadog-e-monitor-de-queda-total.md) | O sinal de vida do cluster é a `otel.datadog_exporter.metrics.running`, que o exporter já manda: a ausência dela é a queda total | aceita, exceto em de onde o Terraform lê as keys e na ordem do apply |
| [0070](0070-stage-datadog-no-apply-e-no-observability.md) | Os monitores nascem com o ambiente; a conta do Datadog é trocada com ele desligado | aceita, exceto na checagem do cluster |
| [0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md) | O monitor de queda total avisa por `NO DATA`, de 10 a 11 min depois da queda, e fica quieto na subida | aceita |
| [0073](0073-golden-signals-no-datadog.md) | O Datadog passa a receber também as métricas dos pods, pelo Collector, e as do RDS e do SQS, pela integração com a AWS | aceita |
| [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md) | Os monitores usam o que os traces já trazem: requisições, envio à fila e processamento | aceita |
| [0066](0066-dashboard-sre-com-cinco-paineis-por-slo.md) | O dashboard lê só as séries gravadas, então mostra a mesma conta que os alertas usam | aceita |
| [0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md) | O k6 passa a cadastrar voluntários em 10% das chamadas, e o `volunteer-service` ganha tráfego para medir | aceita, exceto na divisão das chamadas |
| [0078](0078-limiares-dos-doze-monitores.md) | Os 12 monitores olham 5 minutos e têm dois degraus, aviso e crítico, com os mesmos valores nos 4 serviços | aceita, exceto na janela de dois serviços e nos limites da fila |
| [0079](0079-janela-maior-com-pouco-trafego-e-carencia-na-subida.md) | Os dois serviços com menos tráfego usam janela de 10 minutos, e um serviço que acabou de subir tem 5 minutos de carência | aceita |
| [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md) | No Datadog, o papel é o nível do monitor: crítico chama, aviso informa. No Grafana, é um rótulo em cada alerta | aceita, exceto no papel de 10 situações |
| [0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md) | Um nome de métrica errado aparece em cinza na latência, em vez de deixar tudo verde para sempre; os nomes foram testados na versão do Collector do cluster | aceita |
| [0085](0085-um-incidente-por-falha.md) | Um monitor composto do Datadog confere se o `ngo-service` deu erro antes de tocar pelas falhas na fila; entre Datadog e Grafana, cada alerta olha só o seu trecho | aceita |
| [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md) | O k6 passa a 5 requisições por segundo, e cada uma das 6 rotas fica acima do mínimo que o Watchdog acompanha | aceita |
| [0089](0089-ia-do-datadog-vigia-deploys-e-logs.md) | Dois monitores escutam o Watchdog, que em 24/12 achou sozinho uma falha real, e ninguém viu; o monitor de previsão foi testado com os dados daquele dia e descartado | aceita |
| [0090](0090-dashboard-de-negocio-no-grafana.md) | Quanto foi arrecadado, quantas doações e para qual causa, no Grafana, com a métrica que o `analytics-service` já emitia; nada de erro ou latência nele | aceita |
| [0093](0093-datadog-chega-ao-slack-por-webhook.md) | Datadog e Grafana mandam para o mesmo webhook do Slack; o gráfico vai como link de imagem | aceita |
| [0096](0096-dashboard-do-blackbox-com-um-row-por-endereco.md) | As sondas ganham uma tela: um seletor de endereço, um row para cada um, e o tempo separado em DNS, conexão, TLS, espera e transferência | aceita |
| [0097](0097-uma-sonda-de-health-por-microsservico.md) | Mais quatro sondas, no `/health` de cada serviço, por dentro do cluster; as da URL pública continuam as únicas com alerta | aceita |
| [0099](0099-perguntas-fixas-e-depois-a-ia-livre.md) | O que a IA lê: Prometheus, Thanos, Loki, cluster, GitHub e AWS; o Datadog é opcional, e é o único com os traces | aceita |
| [0100](0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md) | Os alertas graves ganham um segundo destino, sem mexer no Slack nem no PagerDuty; o Datadog passa a publicar na AWS | aceita, exceto em como o Datadog publica |
| [0104](0104-datadog-acorda-a-ia-por-um-workflow.md) | Os seis monitores graves chamam um workflow, que manda a mesma mensagem do Grafana | aceita |
| [0105](0105-a-ia-le-os-traces-pela-api-do-datadog.md) | O trace mostra a etapa que demorou ou falhou, inclusive na fila e no DynamoDB, que as métricas não cobrem | aceita, exceto em como a chave chega ao serviço |
| [0109](0109-dashboard-de-incidente-no-datadog.md) | Uma tela para acompanhar um incidente no `donation-service`: quebrou, desde quando, onde, por quê e se espalhou; SLO e budget continuam no Grafana | aceita |
| [0117](0117-dashboard-de-logs-dos-microsservicos.md) | Uma tela para os logs dos 4 microsserviços, com o motivo do erro à vista e um link para o trace; os logs do resto do cluster ficam de fora | aceita |
| [0118](0118-dashboards-do-grafana-em-pastas-por-sistema.md) | Uma pasta por sistema no Grafana: a `SolidaryTech` com os nossos dashboards e alertas, e a `Cluster` com os do chart | aceita |
| [0122](0122-observabilidade-no-mesmo-cluster.md) | Prometheus, Thanos, Loki e Grafana ficam no cluster da aplicação; quem percebe a queda dele é o Datadog, que está fora | aceita |

### Segurança

| # | Decisão | Status |
|---|---|---|
| [0007](0007-imagem-base-por-tag-e-digest.md) | O digest torna a base imutável: tag reapontada na origem não chega ao build | aceita |
| [0018](0018-defectdojo-no-eks-pelo-argo-cd.md) | O DefectDojo é o destino dos achados que não bloqueiam; o gate continua na esteira | superada por 0116 |
| [0019](0019-relatorios-no-s3-importados-pelo-keda.md) | Nada fica exposto: a esteira grava no S3, o cluster importa, e a interface só abre por port-forward | superada por 0116 |
| [0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md) | Cada serviço é um produto no DefectDojo; o achado mais grave é enviado antes de o gate reprovar | superada por 0116 |
| [0023](0023-testes-fora-do-bandit.md) | Os `assert` dos testes deixam de afogar o achado real do Bandit: de 17 e 19 achados para 1 | aceita |
| [0024](0024-bootstrap-em-bash.md) | Duas roles de IaC: só leitura no PR, admin só na `main`; `sub` exata, sem curinga | aceita, exceto no token do GitHub |
| [0025](0025-variables-pelo-terraform-segredos-na-aws.md) | O GitHub guarda só variables; os segredos ficam no SSM e a esteira os busca depois do OIDC | aceita, exceto nos segredos que uma pessoa digita |
| [0027](0027-esteira-de-iac-e-stage-foundation.md) | A role de CI só é assumida no push na `main`; nada entra na `main` do IaC sem o plan verde | aceita |
| [0028](0028-alpine-atualizado-a-cada-build.md) | As imagens Python levam as correções do Alpine publicadas até o build, sem esperar a imagem oficial | aceita |
| [0029](0029-stage-infra.md) | Uma role IRSA por serviço; o código dos módulos passa a ser escaneado; cada exceção com o motivo ao lado | aceita, exceto nos workflows de apply e destroy |
| [0031](0031-stage-addons.md) | A senha do Argo CD no SSM, nunca no repositório; acesso só por túnel; a role de plan lê o cluster, mas não escreve | aceita, exceto em quem grava a senha do Argo CD e no acesso só por túnel |
| [0034](0034-gitops-servicos-no-cluster.md) | Serviços só `ClusterIP`, sem exposição até haver autenticação e domínio; a `DATABASE_URL` só pelo External Secrets | aceita, exceto no acesso só por `ClusterIP` |
| [0035](0035-cd-automatico-com-deploy-key-no-ssm.md) | A credencial do CD escreve só no gitops, mora no SSM e é decifrada, pela role de CI, só naquele parâmetro | aceita, exceto no ruleset do gitops |
| [0036](0036-dois-rulesets-na-main-do-gitops.md) | A exceção de um ruleset vale para todas as regras dele: separar em dois impede a deploy key de dar force push | aceita |
| [0039](0039-environment-production-sem-aprovacao.md) | O `production` sem revisor: a trava que continua é a regra de branch, só a `main` declara o environment e assume a role de apply | aceita |
| [0040](0040-segredo-digitado-entra-pelo-github.md) | Segredo digitado entra pelo environment `production`, e não por script local; o GitHub guarda só esses, e os gerados ficam na AWS | aceita, exceto no workflow da conta do Datadog |
| [0042](0042-environment-production-e-o-que-muda-producao.md) | Os segredos digitados como secrets do environment, legíveis só por jobs da `main` | aceita |
| [0051](0051-exposicao-com-dominio-e-allowlist.md) | Nada exposto a quem não está na lista de IPs; liberar um IP é um workflow versionado, sem credencial da AWS | aceita, exceto na delegação do subdomínio, na lista de IPs e no cadastro de voluntários |
| [0053](0053-allowlist-em-prefix-list-liberada-por-script.md) | Os IPs liberados ficam só na AWS, nunca no Git nem em log público; liberar é um script com credencial da AWS, e o destroy limpa a lista | aceita |
| [0054](0054-trafego-sintetico-com-k6-no-fargate.md) | O gerador sai pelo NAT, e só o IP do NAT do dia entra na allowlist, gravado e removido pelo Terraform | aceita, exceto no Fargate, no script, no liga e desliga, na taxa e na proporção das chamadas |
| [0056](0056-thanos-sem-disco-antes-do-slo.md) | Um chart de terceiro sem assinatura e com um mantenedor só entra com versão fixa, imagem por digest, sha256 registrado e revisão do que ele cria | aceita, exceto no sidecar, na perda no destroy, no disco do Receive e no chart guardado |
| [0058](0058-chart-do-thanos-baixado-como-os-outros.md) | Riscos aceitos: uma versão regravada do chart do Thanos chegaria ao cluster; sobram a imagem por digest e a revisão do render | aceita |
| [0069](0069-terraform-do-datadog-le-as-keys-da-aws.md) | A Application key do Datadog segue a regra da 0040: digitada no GitHub, lida da AWS. O Collector não a recebe | aceita |
| [0093](0093-datadog-chega-ao-slack-por-webhook.md) | O endereço do webhook do Slack entra no state do Terraform, ao contrário das keys do Datadog: quem o tem só publica no canal | aceita |
| [0095](0095-datadog-abre-e-fecha-incidente-por-webhook.md) | O token que pode tudo na conta do PagerDuty não vai para o Datadog nem para o state: lá fica só a chave que abre e fecha incidentes | aceita |
| [0071](0071-plan-do-datadog-com-a-permissao-que-ja-existe.md) | Nenhuma permissão nova para a role de plan: ela só lê as keys do Datadog com o ambiente ligado | aceita |
| [0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md) | O cadastro de voluntários fica público para os IPs liberados; a lista, com nome e e-mail, continua fechada | aceita, exceto na divisão das chamadas |
| [0101](0101-openai-com-o-modelo-luna.md) | Os dados do incidente saem da AWS: senhas são mascaradas antes, e a chave fica no Secrets Manager | aceita, exceto na máscara |
| [0103](0103-os-guardrails-da-ia-ficam-no-codigo.md) | O que precisa valer sempre é garantido por permissão ou por código: a senha sai antes da IA, o e-mail sai antes do Slack, e a instrução não conta como trava | aceita |
| [0104](0104-datadog-acorda-a-ia-por-um-workflow.md) | O Datadog entra na nossa AWS por uma role, sem chave guardada nele, e só publica num tópico | aceita |
| [0105](0105-a-ia-le-os-traces-pela-api-do-datadog.md) | O serviço recebe uma chave do Datadog que só lê traces, e o nosso código tira o IP de quem chamou | aceita, exceto em como a chave chega ao serviço |
| [0107](0107-a-ia-le-a-aws-pela-role-do-pod.md) | Duas das três permissões alcançam a conta inteira, porque a AWS não deixa limitar: quem limita é o nosso código, e o IP público vira `[ip]` | aceita |
| [0111](0111-disco-e-senhas-do-defectdojo-fora-do-destroy.md) | A triagem e as datas de correção dos achados atravessam o destroy de toda noite | superada por 0116 |
| [0112](0112-servicos-e-gitops-no-defectdojo.md) | Os 199 achados de configuração do GitOps, que não reprovam e ninguém acompanha, ganham um lugar para triagem | superada por 0116 |
| [0113](0113-importador-do-defectdojo-em-shell.md) | O relatório só sai da fila depois de o DefectDojo aceitar; na quinta falha, vai para a DLQ | superada por 0116 |
| [0114](0114-defectdojo-pelo-dominio.md) | A lista de falhas do sistema abre só para IP liberado e com senha; o importador segue na rede interna | superada por 0116 |
| [0115](0115-reescanear-o-que-esta-em-producao.md) | A falha publicada depois do merge passa a ser encontrada: as imagens em produção são escaneadas a cada 4 horas | superada por 0116 |
| [0116](0116-defectdojo-aposentado.md) | A esteira continua barrando segredo vazado e falha crítica; a falha publicada depois do merge volta a não ter quem a encontre | aceita |

### Serviços

| # | Decisão | Status |
|---|---|---|
| [0005](0005-imagens-minimas-com-cache.md) | Go em distroless `static`, Python em Alpine, multi-stage e sem root | aceita |
| [0006](0006-go-1-27-python-3-13.md) | Go 1.27 e Python 3.13, com as dependências atualizadas junto | aceita |
| [0007](0007-imagem-base-por-tag-e-digest.md) | Toda imagem base no Dockerfile como `imagem:tag@sha256:…` | aceita |
| [0008](0008-ambiente-local-com-emuladores.md) | O sistema roda local em docker-compose, com DynamoDB Local e ElasticMQ, sem conta na AWS | aceita |
| [0009](0009-consumidor-da-fila-de-doacoes.md) | Um consumidor da fila confere a ONG e notifica, sem tocar o caminho crítico | aceita, exceto no que o consumidor faz |
| [0010](0010-consumidor-soma-arrecadacao-por-causa.md) | O consumidor soma a arrecadação por ONG, causa e dia, cada doação uma vez só | aceita |
| [0011](0011-consumidor-em-go-pelo-custo-de-execucao.md) | O consumidor em Go, distroless como o `donation-service` | aceita |
| [0012](0012-totais-do-consumidor-no-dynamodb.md) | Totais e marcadores numa tabela DynamoDB; uma transação soma cada doação uma vez só | aceita, exceto no modelo da causa e do marcador |
| [0013](0013-valor-gravado-no-evento-e-causas-conhecidas-na-metrica.md) | O evento e a resposta da API carregam o valor gravado, não o recebido | aceita |
| [0014](0014-ong-consultada-por-id-e-causa-desconhecida.md) | O `ngo-service` ganha `GET /ngos/<id>`; a doação para ONG inexistente soma como causa `desconhecida` | aceita |
| [0016](0016-ranking-le-so-o-dia-e-marcador-expira.md) | Total da causa com chave `DIA#` · `CAUSA#`; marcador da doação expira em 15 dias | aceita |
| [0017](0017-analytics-se-declara-doente-quando-o-laco-para.md) | Timeout de 3 s no `ngo-service` sem retentativa; lote processado uma mensagem por vez | aceita |
| [0034](0034-gitops-servicos-no-cluster.md) | As tabelas por um Job de migration a cada sync, com o SQL idempotente; o `donation-service` com duas réplicas | aceita, exceto no acesso só por `ClusterIP` |
| [0046](0046-instrumentacao-dos-servicos.md) | SDK no código Go, zero-code no Python; o envio à fila leva o contexto do trace, e o `ngo-service` deixa de esconder os spans do banco | aceita |
| [0048](0048-donation-service-banco-fila-e-desligamento.md) | O `donation-service` ganha desligamento gracioso, e o envio à fila continua assíncrono sem sair do trace | aceita |
| [0049](0049-analytics-service-sqs-metricas-e-causas.md) | Sem a lista de causas, o `analytics-service` não sobe: o erro aparece no deploy, e não numa métrica errada | aceita |
| [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md) | O `donation-service` ganha uma rota que testa o banco, só para a sonda; o `/health` raso continua na liveness, na readiness e no ALB | aceita |
| [0075](0075-lista-de-voluntarios-por-indice-e-com-todas-as-paginas.md) | A lista de voluntários de uma ONG vem completa: `Query` num índice, lendo todas as páginas | aceita |
| [0077](0077-get-donations-paginado-por-marcador.md) | O `GET /donations` devolve 50 doações por vez e aponta a próxima página no cabeçalho `Link`; marcador inválido responde 400 | aceita |
| [0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md) | Um microsserviço novo, em Python, que fica desligado até um alerta grave chegar | aceita |
| [0102](0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md) | Uma tabela no `foundation`, com prazo por linha: passos em 30 dias, conclusão em 1 ano, controle em 2 dias | aceita |

### SRE

| # | Decisão | Status |
|---|---|---|
| [0059](0059-slis-e-slos-do-donation-service.md) | Disponibilidade de 99,9% e 99% das requisições em até 100 ms, em 30 dias (~300 h de operação), com o GET sem paginação dentro de propósito | aceita |
| [0060](0060-o-alerta-nasce-onde-o-dado-mora.md) | SLO, budget e sonda alertam no Grafana; APM, Watchdog e queda total, no Datadog; o destino comum fica para a frente de ITSM | aceita |
| [0061](0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md) | 11 regras de gravação à mão, sem o Sloth; os 30 dias pela razão das somas, para os picos pesarem o que pesam | aceita |
| [0062](0062-sete-alertas-do-slo-no-grafana.md) | Burn rate rápido e lento pelo Workbook (com a ressalva das ~300 h), aviso com 50% do budget e sonda em 2 min | aceita, exceto no tempo da sonda |
| [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md) | Health check pelo Blackbox numa rota de dependências: distingue "serviço fora" de "banco fora", sem depender do tráfego | aceita |
| [0064](0064-sem-status-page.md) | Sem status page: ela comunica, não detecta, e as opções esbarram na allowlist ou trazem uma ferramenta a mais | aceita |
| [0065](0065-stage-datadog-e-monitor-de-queda-total.md) | A queda total do cluster é detectada por ausência, no Datadog, por um monitor que cai antes do ambiente no destroy | aceita, exceto em de onde o Terraform lê as keys e na ordem do apply |
| [0066](0066-dashboard-sre-com-cinco-paineis-por-slo.md) | Dashboard só com SLI, SLO e budget: SLI contra a meta, budget consumido, burn rate e o consumo ao longo do mês | aceita |
| [0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md) | A queda total vira aviso pela falta de dados, sem alarme falso quando o ambiente sobe | aceita |
| [0073](0073-golden-signals-no-datadog.md) | Latência, tráfego, erros e saturação viram monitores para os 4 serviços e a fila das doações, em três etapas | aceita |
| [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md) | Doze monitores: p95 e erro por serviço, mais 4 no caminho da fila, onde uma doação se perde com o SLO em 100% | aceita |
| [0078](0078-limiares-dos-doze-monitores.md) | Erro em 5% e 10%, p95 em 250 e 500 ms: o Datadog é para agir na hora, e o SLO, para analisar e melhorar | aceita, exceto na janela de dois serviços e nos limites da fila |
| [0079](0079-janela-maior-com-pouco-trafego-e-carencia-na-subida.md) | Um request sozinho nunca dispara um alerta: janela maior onde há pouco tráfego, em vez de 12 monitores a mais | aceita |
| [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md) | Só chamam o crítico do Datadog, a queda total e a sonda; o SLO vira notificação. Com o banco do `donation-service` fora, disparam 5 e chamam 2 | aceita, exceto no papel de 10 situações |
| [0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md) | Latência sem tráfego não finge que está tudo bem, e a conta da fila desconta o que falhou, para uma falha só não disparar dois monitores | aceita |
| [0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md) | Derrubar o `donation-service` por 8 min gastaria quase 5 vezes o budget do mês, e ainda não há quem chamar; três falhas sem custo de budget ficam prontas para depois | aceita |
| [0084](0084-severidade-por-impacto-e-urgencia.md) | O prazo do SEV1 sai do error budget: 18 min de queda total por mês, menos 3 até o alerta disparar | aceita, exceto em quando o E3 toca e em por onde o SEV3 avisa |
| [0085](0085-um-incidente-por-falha.md) | A sonda vira duas: a do caminho toca em 2 min, e a completa espera 15, como seguro para quando o Datadog não avisar | aceita |
| [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md) | Os dois alertas que contam doações ganham limites novos, tirados do teto de falhas do `analytics-service`, e não da proporção do tráfego | aceita |
| [0089](0089-ia-do-datadog-vigia-deploys-e-logs.md) | Quem antecipa o incidente é o alerta de budget: em 24/12, avisou com metade gasta, sem nenhum erro no `donation-service`. A prova da IA é uma versão com defeito que não gasta budget | aceita |
| [0091](0091-mttr-sai-do-registro-de-cada-incidente.md) | O MTTR é medido no serviço, e não no alerta, e mostra se o tempo foi gasto em detectar, assumir ou resolver; as horas com o ambiente desligado não contam em métrica nenhuma | aceita |
| [0077](0077-get-donations-paginado-por-marcador.md) | A degradação que o SLO mostrou é corrigida no código; o GET continua no SLI | aceita |
| [0068](0068-pod-espera-o-alb-antes-de-encerrar.md) | Um deploy deixa de derrubar doações: o pod antigo atende por mais 15 s enquanto o ALB para de usá-lo | aceita |
| [0097](0097-uma-sonda-de-health-por-microsservico.md) | As sondas de dentro e as de fora, juntas, separam a queda de um serviço, da entrada e do cluster | aceita |
| [0108](0108-falha-escondida-numa-funcionalidade-com-flag.md) | Uma trava de doação repetida com quatro defeitos, desligada por padrão: o erro sobe sozinho e passa pelo SEV2 antes do SEV1 | aceita |
| [0120](0120-blue-green-com-teste-antes-da-troca.md) | Uma versão nova do `donation-service` só recebe usuários depois de passar no k6, numa cópia que não conta no SLO; a antiga fica 10 min de pé | superada por 0121 |
| [0121](0121-blue-green-sai-do-projeto.md) | Uma versão nova do `donation-service` volta a receber usuários sem teste antes; o assunto fica para um lab separado, com Istio | aceita |

---

## Por fase

### Fase 5 — Hackathon

| # | Decisão | Data |
|---|---|---|
| [0001](0001-servicos-juntos-plataforma-separada.md) | Os três serviços num repositório; plataforma em repositórios próprios | 24/11 |
| [0002](0002-base-do-togglemaster-copiada-para-a-org.md) | Módulos e workflows do ToggleMaster copiados para a org | 24/11 |
| [0003](0003-dr-em-warm-standby-em-outra-regiao.md) | Disaster Recovery por warm standby em outra região | 24/11 |
| [0004](0004-documentos-de-entrega-no-relatorio.md) | Documentos de entrega no relatório da fase, não no Git | 25/11 |
| [0005](0005-imagens-minimas-com-cache.md) | Imagens multi-stage mínimas, sem root, com cache | 25/11 |
| [0006](0006-go-1-27-python-3-13.md) | Go 1.27 e Python 3.13, dependências atualizadas junto | 25/11 |
| [0007](0007-imagem-base-por-tag-e-digest.md) | Imagens base fixadas por tag e digest | 25/11 |
| [0008](0008-ambiente-local-com-emuladores.md) | Ambiente local em docker-compose, com emuladores da AWS | 25/11 |
| [0009](0009-consumidor-da-fila-de-doacoes.md) | Um consumidor da fila de doações, para o tracing atravessar microsserviços | 27/11 |
| [0010](0010-consumidor-soma-arrecadacao-por-causa.md) | O consumidor da fila soma a arrecadação por ONG, causa e dia | 28/11 |
| [0011](0011-consumidor-em-go-pelo-custo-de-execucao.md) | O consumidor da fila em Go, pelo custo de execução | 28/11 |
| [0012](0012-totais-do-consumidor-no-dynamodb.md) | Totais e marcadores do consumidor no DynamoDB, sob demanda | 28/11 |
| [0013](0013-valor-gravado-no-evento-e-causas-conhecidas-na-metrica.md) | O evento leva o valor gravado, e a métrica só as causas conhecidas | 28/11 |
| [0014](0014-ong-consultada-por-id-e-causa-desconhecida.md) | A ONG é consultada por id, e a doação de ONG inexistente soma como causa desconhecida | 28/11 |
| [0015](0015-processamento-filho-do-trace-da-doacao.md) | O processamento de cada mensagem é filho do trace da doação, com link | 28/11 |
| [0016](0016-ranking-le-so-o-dia-e-marcador-expira.md) | O ranking lê só o dia: chave da causa invertida e marcador com expiração | 28/11 |
| [0017](0017-analytics-se-declara-doente-quando-o-laco-para.md) | O analytics-service se declara doente quando o laço para, e a fila faz o retry | 28/11 |
| [0018](0018-defectdojo-no-eks-pelo-argo-cd.md) | DefectDojo no EKS, pelo Argo CD, como destino dos achados que não bloqueiam | 28/11 |
| [0019](0019-relatorios-no-s3-importados-pelo-keda.md) | Relatórios dos scanners no S3, importados no DefectDojo por um Job do KEDA | 28/11 |
| [0020](0020-keda-na-plataforma.md) | KEDA na plataforma, começando pelo importador do DefectDojo | 28/11 |
| [0021](0021-workflows-reutilizaveis-v1.md) | Os workflows reutilizáveis na v1.0.0: por subdiretório, com a versão do código e publicação opcional | 28/11 |
| [0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md) | Relatórios antes dos gates, e o produto no DefectDojo é o serviço | 28/11 |
| [0023](0023-testes-fora-do-bandit.md) | Os testes ficam fora do Bandit | 30/11 |
| [0024](0024-bootstrap-em-bash.md) | O bootstrap é um script bash local, só com o que vem antes do Terraform | 30/11 |
| [0025](0025-variables-pelo-terraform-segredos-na-aws.md) | Variables do GitHub pelo Terraform, segredos na AWS | 30/11 |
| [0026](0026-provider-aws-6-e-modulos-v1.md) | Provider AWS 6, Terraform 1.17 e a biblioteca de módulos na v1.0.0 | 30/11 |
| [0027](0027-esteira-de-iac-e-stage-foundation.md) | A esteira de IaC sem resumo por IA, e a stage `foundation` que nunca é destruída | 01/12 |
| [0028](0028-alpine-atualizado-a-cada-build.md) | As imagens Python atualizam os pacotes do Alpine a cada build | 01/12 |
| [0029](0029-stage-infra.md) | A stage `infra`: um ambiente que sobe e desce, com cada serviço só com o que usa | 01/12 |
| [0030](0030-esteira-de-iac-por-ciclo-de-vida.md) | A esteira de IaC no desenho do ToggleMaster: um workflow por ciclo de vida, e destroy toda noite | 02/12 |
| [0031](0031-stage-addons.md) | A stage `addons`: a base da plataforma por Terraform, o resto pelo Argo CD | 02/12 |
| [0032](0032-copiloto-de-troubleshooting-com-ia.md) | Um copiloto de troubleshooting com a IA da AWS (ideia em aberto) | 02/12 |
| [0033](0033-destroy-agendado-em-duas-tentativas.md) | O destroy agendado fora do minuto cheio, em duas tentativas | 03/12 |
| [0034](0034-gitops-servicos-no-cluster.md) | Os serviços no cluster pelo GitOps: um chart base, um values por serviço | 03/12 |
| [0035](0035-cd-automatico-com-deploy-key-no-ssm.md) | CD automático: a esteira grava a tag no GitOps com uma deploy key guardada no SSM | 03/12 |
| [0036](0036-dois-rulesets-na-main-do-gitops.md) | Dois rulesets na `main` do GitOps: a deploy key pula o PR, mas não reescreve o histórico | 03/12 |
| [0037](0037-ci-e-cd-no-mesmo-workflow-por-servico.md) | CI e CD no mesmo workflow, um arquivo por serviço com o nome do serviço | 03/12 |
| [0038](0038-observabilidade-collector-no-meio-pilha-no-gitops.md) | Observabilidade: Collector no meio, a pilha do ToggleMaster no GitOps e sem disco | 03/12 |
| [0039](0039-environment-production-sem-aprovacao.md) | O environment `production` sem aprovação: a trava é a branch e o `DESTROY` digitado | 04/12 |
| [0040](0040-segredo-digitado-entra-pelo-github.md) | Segredo que uma pessoa digita entra pelo GitHub, e a esteira grava na AWS | 04/12 |
| [0041](0041-workflow-proprio-para-a-observabilidade.md) | Um workflow próprio para as ferramentas de observabilidade | 04/12 |
| [0042](0042-environment-production-e-o-que-muda-producao.md) | O environment `production` é "o que muda produção" | 04/12 |
| [0043](0043-destroy-agendado-so-de-madrugada.md) | O destroy agendado só derruba de madrugada | 04/12 |
| [0044](0044-conta-do-datadog-trocavel.md) | A conta do Datadog trocável: um liga/desliga no Collector, o Reloader e nada feito à mão | 04/12 |
| [0045](0045-collector-envia-pelo-exporter-do-datadog.md) | O Collector envia ao Datadog pelo exporter e pelo connector do Datadog | 04/12 |
| [0046](0046-instrumentacao-dos-servicos.md) | Instrumentação: SDK no Go, zero-code no Python, logs por OTLP e a telemetria ligada pelo chart | 07/12 |
| [0047](0047-metricas-http-no-padrao-estavel.md) | Métricas HTTP no padrão estável do OpenTelemetry, nos quatro serviços | 07/12 |
| [0048](0048-donation-service-banco-fila-e-desligamento.md) | `donation-service`: `otelpgx` no banco, span de envio à fila e desligamento gracioso | 07/12 |
| [0049](0049-analytics-service-sqs-metricas-e-causas.md) | `analytics-service`: o SQS instrumentado só no `DeleteMessage`, as métricas em português e a lista de causas obrigatória | 07/12 |
| [0050](0050-prometheus-em-duas-zonas-com-thanos.md) | Observabilidade resiliente: Prometheus em duas zonas, com o histórico no S3 pelo Thanos | 14/12 |
| [0051](0051-exposicao-com-dominio-e-allowlist.md) | Exposição: `solidarytech.vitaolabs.com.br`, um ALB compartilhado e acesso só por IP liberado | 14/12 |
| [0052](0052-dns-do-dominio-na-cloudflare.md) | DNS do `vitaolabs.com.br` na Cloudflare, com `solidarytech` delegado ao Route 53 | 15/12 |
| [0053](0053-allowlist-em-prefix-list-liberada-por-script.md) | Allowlist numa prefix list da AWS, liberada por script e limpa no destroy | 15/12 |
| [0054](0054-trafego-sintetico-com-k6-no-fargate.md) | Tráfego sintético contínuo: k6 no Fargate, pela URL pública | 16/12 |
| [0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md) | Tráfego sintético: k6 num pod no cluster, pela URL pública | 16/12 |
| [0056](0056-thanos-sem-disco-antes-do-slo.md) | Thanos sem disco, antes do SLO, com os componentes do chart `stevehipwell/thanos` | 17/12 |
| [0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md) | Thanos Receive no lugar do sidecar, com disco EBS e desligamento antes do destroy | 17/12 |
| [0058](0058-chart-do-thanos-baixado-como-os-outros.md) | O chart do Thanos volta a ser baixado, como os outros charts | 17/12 |
| [0059](0059-slis-e-slos-do-donation-service.md) | SLIs e SLOs do `donation-service`: 99,9% de disponibilidade e 99% em até 100 ms, em 30 dias | 18/12 |
| [0060](0060-o-alerta-nasce-onde-o-dado-mora.md) | Prometheus e Datadog com papéis separados: o alerta nasce onde o dado mora | 18/12 |
| [0061](0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md) | Regras de gravação escritas à mão, e os 30 dias pela razão das somas | 18/12 |
| [0062](0062-sete-alertas-do-slo-no-grafana.md) | Sete alertas no Grafana: burn rate, consumo do budget e sonda | 18/12 |
| [0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md) | Health check pelo Blackbox, numa rota de dependências, saindo pelo NAT | 18/12 |
| [0064](0064-sem-status-page.md) | Sem status page | 18/12 |
| [0065](0065-stage-datadog-e-monitor-de-queda-total.md) | Stage `datadog` no IaC e o monitor de queda total do cluster | 18/12 |
| [0066](0066-dashboard-sre-com-cinco-paineis-por-slo.md) | Dashboard SRE com uma linha por SLO (quatro painéis cada, depois da revisão de 20/12) | 18/12 |
| [0067](0067-portal-de-finops-e-aiops-reutilizavel.md) | Um portal de FinOps e AIOps reutilizável em outros projetos (ideia em aberto) | 20/12 |
| [0068](0068-pod-espera-o-alb-antes-de-encerrar.md) | O pod continua atendendo por 15 s antes de encerrar, para o ALB parar de usá-lo | 20/12 |
| [0069](0069-terraform-do-datadog-le-as-keys-da-aws.md) | O Terraform do Datadog lê as keys do Secrets Manager | 24/12 |
| [0070](0070-stage-datadog-no-apply-e-no-observability.md) | O stage `datadog` é aplicado pelo `IaC — Apply` e pelo `IaC — Observability` | 24/12 |
| [0071](0071-plan-do-datadog-com-a-permissao-que-ja-existe.md) | O plan do `datadog` nos PRs usa a permissão que já existe | 24/12 |
| [0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md) | O monitor de queda total avisa pela falta de dados | 24/12 |
| [0073](0073-golden-signals-no-datadog.md) | Os quatro golden signals viram monitores no Datadog | 24/12 |
| [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md) | Doze monitores: os quatro serviços e o caminho da doação pela fila | 24/12 |
| [0075](0075-lista-de-voluntarios-por-indice-e-com-todas-as-paginas.md) | A lista de voluntários usa um índice por ONG e lê todas as páginas | 24/12 |
| [0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md) | Só o cadastro de voluntários é publicado, e o k6 passa a usá-lo | 24/12 |
| [0077](0077-get-donations-paginado-por-marcador.md) | O `GET /donations` devolve páginas de 50, por marcador | 25/12 |
| [0078](0078-limiares-dos-doze-monitores.md) | Os limiares dos doze monitores: agir na hora é com o Datadog, analisar é com o SLO | 25/12 |
| [0079](0079-janela-maior-com-pouco-trafego-e-carencia-na-subida.md) | Janela de 10 minutos onde há pouco tráfego, e carência de 5 minutos na subida | 25/12 |
| [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md) | Cada alerta tem um papel: chamar alguém na hora ou só informar | 25/12 |
| [0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md) | Sem dado, a contagem vale zero e a latência fica cinza | 25/12 |
| [0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md) | A falha provocada fica para depois do ciclo de ITSM | 25/12 |
| [0083](0083-pagerduty-chama-e-slack-recebe-tudo.md) | O PagerDuty chama e guarda o incidente, e o Slack recebe tudo | 25/12 |
| [0084](0084-severidade-por-impacto-e-urgencia.md) | Quatro níveis de severidade, pelo impacto e pela urgência | 25/12 |
| [0085](0085-um-incidente-por-falha.md) | Um incidente por falha: antes de tocar, o alerta filho confere o pai | 25/12 |
| [0086](0086-carencia-na-sonda-e-nao-existe-mais-curto-no-dns.md) | A subida não chama ninguém: carência na sonda e um "não existe" mais curto no DNS | 26/12 |
| [0087](0087-o-mesmo-aviso-uma-vez-por-subida.md) | O mesmo aviso chega uma vez por subida, e não a cada 4 horas | 26/12 |
| [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md) | O tráfego sintético sobe de 1 para 5 requisições por segundo | 26/12 |
| [0089](0089-ia-do-datadog-vigia-deploys-e-logs.md) | A IA do Datadog vigia deploys e logs, e avisa sem chamar | 26/12 |
| [0090](0090-dashboard-de-negocio-no-grafana.md) | Dashboard de negócio no Grafana, no lugar de um aviso à diretoria | 26/12 |
| [0091](0091-mttr-sai-do-registro-de-cada-incidente.md) | O MTTR sai do registro de cada incidente, e não do PagerDuty | 26/12 |
| [0092](0092-pagerduty-em-stage-propria-fora-do-destroy.md) | O PagerDuty mora numa stage própria, que nunca é destruída | 26/12 |
| [0093](0093-datadog-chega-ao-slack-por-webhook.md) | O Datadog chega ao Slack por webhook, e não pela integração nativa | 26/12 |
| [0094](0094-pagerduty-recebe-so-o-que-toca.md) | O PagerDuty recebe só o que toca, e toca a cada 5 minutos | 26/12 |
| [0095](0095-datadog-abre-e-fecha-incidente-por-webhook.md) | O Datadog abre e fecha o incidente no PagerDuty por webhook | 26/12 |
| [0096](0096-dashboard-do-blackbox-com-um-row-por-endereco.md) | Dashboard do Blackbox, com um row por endereço testado | 27/12 |
| [0097](0097-uma-sonda-de-health-por-microsservico.md) | Uma sonda de health por microsserviço, por dentro do cluster | 27/12 |
| [0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md) | Um auxiliar de diagnóstico com IA, só para SEV1 e SEV2 | 27/12 |
| [0099](0099-perguntas-fixas-e-depois-a-ia-livre.md) | A investigação tem perguntas fixas e, depois, a IA livre | 27/12 |
| [0100](0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md) | O alerta acorda a IA por SNS, SQS e KEDA | 27/12 |
| [0101](0101-openai-com-o-modelo-luna.md) | A IA é a da OpenAI, com o modelo Luna | 27/12 |
| [0102](0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md) | A IA grava cada passo no DynamoDB, e o portal vem depois | 27/12 |
| [0103](0103-os-guardrails-da-ia-ficam-no-codigo.md) | Os guardrails da IA ficam no código, e não só na instrução | 27/12 |
| [0104](0104-datadog-acorda-a-ia-por-um-workflow.md) | O Datadog acorda a IA por um workflow | 28/12 |
| [0105](0105-a-ia-le-os-traces-pela-api-do-datadog.md) | A IA lê os traces pela API do Datadog, com uma chave que só lê | 28/12 |
| [0106](0106-datadog-ao-lado-da-addons.md) | A stage `datadog` roda ao lado da `addons` | 28/12 |
| [0107](0107-a-ia-le-a-aws-pela-role-do-pod.md) | A IA lê a AWS pela role do pod, com três permissões de leitura | 28/12 |
| [0108](0108-falha-escondida-numa-funcionalidade-com-flag.md) | A falha provocada é um defeito escondido numa funcionalidade, com liga e desliga | 28/12 |
| [0109](0109-dashboard-de-incidente-no-datadog.md) | Um dashboard de incidente no Datadog, como JSON exportado | 28/12 |
| [0110](0110-destroy-so-pelo-botao.md) | O destroy só roda pelo botão | 29/12 |
| [0111](0111-disco-e-senhas-do-defectdojo-fora-do-destroy.md) | O disco e as senhas do DefectDojo ficam fora do destroy | 29/12 |
| [0112](0112-servicos-e-gitops-no-defectdojo.md) | Os serviços entram primeiro no DefectDojo, e o GitOps em seguida | 29/12 |
| [0113](0113-importador-do-defectdojo-em-shell.md) | O importador do DefectDojo é um script em shell | 29/12 |
| [0114](0114-defectdojo-pelo-dominio.md) | O DefectDojo abre pelo domínio, só para IP liberado | 29/12 |
| [0115](0115-reescanear-o-que-esta-em-producao.md) | A esteira barra o que entra, e o DefectDojo acompanha o que está em produção | 29/12 |
| [0116](0116-defectdojo-aposentado.md) | O DefectDojo sai da plataforma | 29/12 |
| [0117](0117-dashboard-de-logs-dos-microsservicos.md) | Dashboard de logs dos microsserviços, no Grafana | 30/12 |
| [0118](0118-dashboards-do-grafana-em-pastas-por-sistema.md) | Dashboards do Grafana em pastas, uma por sistema | 30/12 |
| [0119](0119-aviso-diario-do-credito-da-aws-no-slack.md) | O saldo do crédito da AWS no Slack, três vezes por dia (uma, às 8h, pela nota de 30/12) | 30/12 |
| [0120](0120-blue-green-com-teste-antes-da-troca.md) | Blue/green no `donation-service`, com o teste antes da troca | 31/12 |
| [0121](0121-blue-green-sai-do-projeto.md) | O blue/green sai do projeto | 31/12 |
| [0122](0122-observabilidade-no-mesmo-cluster.md) | A observabilidade fica no mesmo cluster da aplicação | 01/01 |

---

## Como acrescentar

1. Use o próximo número livre. Nunca reaproveite um número
2. Preencha a linha 3 do cabeçalho, com `Validação` se houver o que validar
3. Preencha as seis seções, **alternativas descartadas** incluída
4. Acrescente uma linha em cada tabela de domínio declarado, com a descrição do ponto de vista daquele domínio, e na tabela da fase
5. Se superar uma decisão existente, marque a antiga e escreva a nota no topo dela. Não apague
