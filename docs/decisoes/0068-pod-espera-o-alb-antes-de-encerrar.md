# 0068 — O pod continua atendendo por 15 s antes de encerrar, para o ALB parar de usá-lo

**Status:** aceita · **Domínio:** GitOps · SRE · **Data:** 20/12/2026 · **Fase:** 5 · **Validação:** validada em 20/12. Com o k6 a 1 req/s, a troca dos pods sem a espera perdeu 1 requisição no `donation-service` e 3 no `ngo-service`. A troca com a espera não perdeu nenhuma, e o ALB não registrou erro

## Contexto

Cada deploy do `donation-service` derruba requisições por alguns segundos ([desafio 0040](../desafios/0040-deploy-derruba-requisicoes.md)). Em 20/12, o k6 perdeu duas doações.

O Kubernetes avisa o pod e o ALB ao mesmo tempo. O pod fecha a porta na hora, e o ALB leva alguns segundos para parar de mandar tráfego. Três falhas começaram 1 ou 2 s depois do encerramento de um pod antigo. O ALB registrou 1 erro de conexão e 1 resposta 504, e teve sempre 2 alvos saudáveis.

O desligamento gracioso da [0048](0048-donation-service-banco-fila-e-desligamento.md) não cobre isso: ele termina as requisições em andamento, mas o processo deixa de aceitar novas assim que recebe o sinal.

## Decisão

No chart base, para os quatro serviços:

- **`preStop` com 15 s de espera**, pelo `sleep` nativo do Kubernetes. O pod segue atendendo enquanto o ALB para de usá-lo
- **`terminationGracePeriodSeconds` de 45 s.** A espera conta dentro desse prazo, então o serviço mantém os 30 s que já tinha para encerrar

## Alternativas descartadas

**Também o *readiness gate* do AWS Load Balancer Controller.** O pod novo só contaria como pronto depois de o ALB confirmar. É a recomendação da AWS para rolling updates. Exige um rótulo no namespace, que hoje quatro Applications criam, e protege o lado do pod novo, onde a medição não mostrou falha. Entra se um novo deploy ainda perder requisições.

**Também `minReadySeconds`.** O Kubernetes esperaria um tempo fixo antes de confiar no pod novo. Só o chart base mudaria, mas todo deploy ficaria mais lento, também por um problema não medido.

**Não corrigir.** São doações perdidas a cada deploy, no caminho crítico.

## Consequências

- O deploy não fica mais lento: o Kubernetes não espera o pod antigo sair para seguir
- Cada pod leva 15 s a mais para sair, inclusive no destroy e quando o Karpenter troca um nó
- Quinze segundos é um tempo fixo, e não uma confirmação do ALB. No deploy medido, o target group foi atualizado em ~1 s

## O que esta decisão não resolve

- **O SLI continua sem ver falhas geradas pelo ALB**, o ponto cego da [0059](0059-slis-e-slos-do-donation-service.md)
- **Uma falta de alvo saudável por poucos segundos**, que a métrica do ALB, por minuto, não mostraria

## Onde aprofundar

- [*Load balancing*](https://docs.aws.amazon.com/eks/latest/best-practices/load-balancing.html), das boas práticas do EKS: `preStop`, prazo de encerramento e readiness gate.
- [Pod readiness gate](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/pod_readiness_gate/) do AWS Load Balancer Controller.
- [Ganchos de ciclo de vida do container](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/), no Kubernetes.
