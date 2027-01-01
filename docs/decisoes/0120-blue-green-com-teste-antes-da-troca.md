# 0120 — Blue/green no `donation-service`, com o teste antes da troca

**Status:** superada por [0121](0121-blue-green-sai-do-projeto.md) · **Domínio:** GitOps · SRE · **Data:** 31/12/2026 · **Fase:** 5 · **Validação:** validada em 31/12, antes da retirada: a troca sem perder pedido, uma versão barrada no teste e uma volta sozinha à versão antiga. Os números estão na 0121

> **31/12/2026, superada pela [0121](0121-blue-green-sai-do-projeto.md).** O blue/green saiu por ser difícil de acompanhar na tela, e não por falhar: barrou uma versão antes dos usuários e desfez outra sozinho. Continua valendo, para o lab, a comparação com o canary e o cuidado de não usar a estratégia `blueGreen` direto com o ALB.

> **31/12/2026 — o primeiro deploy em blue/green** ([microservices#41](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/41)), que trocou a versão do Go:
>
> | Hora | O que aconteceu |
> |---|---|
> | 15h25min06 | A cópia de teste começa a subir |
> | 15h26min34 | O k6 aprova: 601 pedidos, 119 deles doações, nenhum erro e p95 de 8,6 ms |
> | 15h26min55 | Os 2 pods novos aparecem saudáveis no ALB, ainda com 0% dos usuários |
> | 15h27min47 | A troca: 100% dos usuários na versão nova, 2 min 41 s depois do começo |
> | 15h37min47 | Fim da espera. Os pods antigos são desligados 30 s depois |
>
> - **Nenhum pedido se perdeu.** Entre 15h20 e 15h49 passaram 8.917 pedidos pelo ALB, sem nenhum erro 5xx, e o tráfego sintético não registrou falha
> - **O ALB testa, sim, os pods de um grupo com 0% do tráfego.** Era a dúvida da nota abaixo
> - **O teste ficou fora do SLO.** Os 601 pedidos saíram com o nome `solidarytech-teste`, que as regras não contam

> **31/12/2026 — entra uma pausa de 1 min antes da troca** ([gitops#55](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/55)). A revisão do código mostrou que o Argo Rollouts vira a chave sem esperar o ALB aprovar os pods novos, e até uns 20 pedidos por deploy poderiam falhar. O passo 2 passa a ser "sobe inteira e espera 1 min", e o tempo até a troca vai de cerca de 2 para cerca de 3 min, por estimativa. Falta provar que o ALB testa os pods de um grupo com 0% do tráfego. O resto da decisão continua valendo.

## Contexto

Hoje os quatro microsserviços trocam de versão aos poucos, um pod por vez. A versão nova recebe usuários assim que responde ao `/health`, que não testa o banco nem uma doação. Uma versão que sobe bem e falha ao doar só é descoberta pelos usuários.

O `donation-service` é o caminho crítico. O que quem mantém o projeto pediu para ele:

- os usuários ficam na versão antiga enquanto o k6 testa a nova;
- a troca não pode derrubar o serviço;
- o teste não entra nas métricas de produção.

## Decisão

**O `donation-service` passa a usar blue/green, conduzido pelo Argo Rollouts. Quem vira a chave é o peso do ALB.**

| Passo | O que acontece | Quem atende os usuários |
|---|---|---|
| 1. Teste | Sobe uma cópia da versão nova, e o k6 a chama por 1 min, a 10 pedidos por segundo | A antiga |
| 2. Subida | A versão nova sobe inteira | A antiga |
| 3. Troca | O ALB passa 100% dos pedidos para a nova | A nova |
| 4. Espera | A antiga fica 10 min de pé, para receber todos de volta se alguém reverter o commit | A nova |

**O que barra a versão no passo 1:** 1% de erro ou mais, ou p95 de 100 ms ou mais, o mesmo limite de tempo do SLO ([0059](0059-slis-e-slos-do-donation-service.md)).

- **A cópia de teste fica fora da produção.** Tem rótulos e endereço próprios, e o SLO, os alertas e os dashboards não a contam
- **O Argo Rollouts só enxerga o namespace `solidarytech`.** A instalação padrão poderia ler os segredos do cluster inteiro
- **Começa por um serviço.** O `ngo-service` e o `volunteer-service` vêm depois

## Por que blue/green, e não canary

A diferença está em quem descobre o erro: no blue/green é o teste, no canary são os usuários. A escolha seguiu a recomendação feita ao comparar os dois, e o que pesou foi o **tráfego baixo**.

- **O canary precisa de usuários para medir.** O serviço recebe 86 pedidos por minuto. Com 10% deles na versão nova, seriam cerca de 43 em 5 minutos, pouco para uma métrica decidir
- **O blue/green não depende do tráfego.** Quem gera os pedidos é o k6
- **O que o teste pega não atinge nenhum usuário.** No canary, alguns sempre servem de teste
- **O preço:** o que o teste não pega atinge todos de uma vez, e não 1 em cada 10

**Com milhares de pedidos por minuto, a recomendação seria o canary.** Os dois usam a mesma peça do Argo Rollouts, e trocar de um para o outro é mudar a lista de passos.

## Alternativas descartadas

**Canary sozinho,** com 10%, 50% e 100% dos usuários. Pelos motivos acima.

**Os dois juntos:** o k6 testa antes, e a troca é aos poucos. Foi a primeira recomendação, porque limita o estrago do que o teste não pega. Sem uma métrica decidindo cada avanço, porém, a troca aos poucos é só um cronômetro, e o deploy demora mais.

**Istio,** para dividir o tráfego dentro do cluster. O custo-benefício não vale: o ALB já divide por peso.

**A estratégia `blueGreen` do próprio Argo Rollouts.** A documentação avisa que, com ALB, ela [pode derrubar o serviço](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/): o ALB pode ficar um instante sem nenhum pod saudável. Por isso, no código, a estratégia se chama `canary`, com um salto só, de 0 a 100%.

## Consequências

- **Versão barrada pede reversão no mesmo dia.** A primeira subida do ambiente não tem versão antiga para manter e pula o teste: sem a reversão, a versão barrada entra no ar na manhã seguinte
- **O deploy demora mais:** cerca de 2 min até a troca, por estimativa, e mais 10 min de espera
- **Cada deploy grava cerca de 120 doações de teste,** de 1 centavo. O valor chega ao dashboard de negócio pela fila: R$ 1,20 por deploy
- **Ligar ou desligar o blue/green pede o ambiente desligado.** Com ele ligado, o Argo CD apagaria o formato antigo antes de criar o novo
- **A IA aprendeu a ler o formato novo** ([microservices#40](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/40)). Sem isso, ela não veria os deploys do `donation-service`
- **Mais 2 pods no cluster,** de 15 MB de memória cada, medidos em 31/12

## O que esta decisão não resolve

- **A migration roda no banco de produção antes do teste,** e a cópia usa o mesmo banco e a mesma fila. Uma versão barrada ainda pode atrapalhar quem está na antiga
- **Depois da troca, ninguém volta sozinho.** Nos 10 min de espera, a volta depende de alguém reverter. Deixar o Prometheus decidir é a próxima etapa
- **Uma falha que só aparece com horas de uso ou com muito volume** passa no teste de 1 min
- **O motivo do bloqueio não chega a ninguém.** Ele aparece no Argo CD e no log do teste. A ideia é a IA explicar
- **O Argo Rollouts não tem alerta próprio**
- **O `analytics-service` e o `aiops-service` ficam de fora.** O primeiro lê a fila assim que sobe, então a versão nova já trabalharia antes do teste. O segundo não fica de pé: roda uma vez por alerta

## Onde aprofundar

- [*AWS Load Balancer Controller*](https://argo-rollouts.readthedocs.io/en/stable/features/traffic-management/alb/), no Argo Rollouts: o peso do ALB e o ping-pong, que evita a queda na troca.
- [*Experiment*](https://argo-rollouts.readthedocs.io/en/stable/features/experiment/): a cópia de teste que sobe e some.
- [*Target groups*](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html), na AWS: como o ALB divide os pedidos entre dois grupos.
- [linuxtips-curso-containers-aws](https://github.com/msfidelis/linuxtips-curso-containers-aws): a referência de onde a ideia partiu, com Istio e métricas do Prometheus.
