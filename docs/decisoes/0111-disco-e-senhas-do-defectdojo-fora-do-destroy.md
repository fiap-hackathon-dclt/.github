# 0111 — O disco e as senhas do DefectDojo ficam fora do destroy

**Status:** superada por [0116](0116-defectdojo-aposentado.md) · **Domínio:** Segurança · IaC · FinOps · **Data:** 29/12/2026 · **Fase:** 5 · **Validação:** não validada

> Supera em parte a [0018](0018-defectdojo-no-eks-pelo-argo-cd.md): a triagem deixa de se perder com o cluster.

> **29/12/2026, superada pela [0116](0116-defectdojo-aposentado.md).** O disco e as senhas saem junto com o DefectDojo. A travessia de um destroy não chegou a ser provada.

## Contexto

A 0018 aceitava que o DefectDojo morresse com o cluster, porque "o estado atual se reconstrói: cada pipeline reenvia o resultado". A prática desmentiu isso:

- **O ambiente é destruído toda noite,** e o bucket dos relatórios vai junto ([0019](0019-relatorios-no-s3-importados-pelo-keda.md)).
- **A esteira de um serviço só roda quando ele muda.** A do `analytics-service` rodou pela última vez em 07/12, 22 dias antes desta decisão.

O DefectDojo nasceria vazio toda manhã e mostraria só os serviços com merge no dia. A triagem e as datas de correção, que servem ao relatório, nunca durariam mais de um dia.

## Decisão

- **O banco do DefectDojo roda num pod,** com o Postgres do próprio chart
- **O disco dele é um EBS criado na stage `foundation`,** que nunca é destruída. À noite o pod para e o disco fica; de manhã, o banco novo sobe em cima dele
- **As senhas e as chaves do DefectDojo também ficam na `foundation`.** A senha do banco está gravada dentro do disco: se o Terraform gerasse outra a cada subida, o DefectDojo não entraria no próprio banco

## Alternativas descartadas

**Deixar nascer vazio,** como na 0018. Sem trabalho nenhum, e quase sem uso.

**Guardar só os relatórios e reimportar na subida.** Traz os achados de volta, mas perde o que foi marcado na tela, como "falso positivo".

**Copiar o banco para o S3 e restaurar na subida.** Preserva tudo, com duas peças a mais para manter: a cópia e a restauração.

**Um RDS só para ele, sempre ligado.** Cerca de US$ 14 por mês (US$ 0,016 por hora mais 20 GB de disco), e precisaria de uma rede própria, porque a VPC também é destruída à noite.

## Consequências

- Custa cerca de US$ 0,80 por mês, com 10 GB a US$ 0,08 por GB
  > 29/12/2026: faltavam os dois segredos com as senhas, a US$ 0,40 por mês cada. O total é de cerca de US$ 1,60.
- A triagem, o histórico e as datas de correção atravessam os destroys
  > 29/12/2026: os arquivos anexados pela tela não atravessam. Eles ficam no disco temporário do pod, que some sempre que ele é recriado, e não no do banco. A justificativa de um achado vai em texto.
- **O disco fica preso a uma zona da AWS.** O banco só sobe num nó dela. Com um nó fixo em cada uma das duas zonas, funciona; sem o nó daquela zona, o DefectDojo espera outro subir lá
- A limpeza de discos órfãos do destroy não alcança esse disco: ela só olha os que o driver EBS CSI criou ([0057](0057-thanos-receive-com-disco-e-desligamento-antes-do-destroy.md))

## O que esta decisão não resolve

- **Não há cópia do disco.** Se ele estragar, o histórico se perde. Um snapshot diário fica para o refinamento
- Um relatório gerado com o ambiente desligado continua se perdendo, porque o bucket e a fila seguem na stage `infra`

## Onde aprofundar

A [0018](0018-defectdojo-no-eks-pelo-argo-cd.md), sobre o papel do DefectDojo, e a [documentação do Kubernetes sobre volumes persistentes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).
