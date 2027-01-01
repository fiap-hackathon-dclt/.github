# 0121 — O blue/green sai do projeto

**Status:** aceita · **Domínio:** GitOps · SRE · **Data:** 31/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 31/12, às 22h21, o primeiro Destroy com o `Rollout` no ar terminou sem deixar balanceador nem target group na AWS. Às 22h48, o ambiente subiu do zero com a esteira verde, já sem o Argo Rollouts no Git, e foi desligado minutos depois. Falta conferir no cluster o `donation-service` como `Deployment`, com os 2 pods prontos

> Supera por inteiro a [0120](0120-blue-green-com-teste-antes-da-troca.md).

## Contexto

O blue/green do `donation-service` ficou no ar por um dia. Nesse tempo, conduziu cinco deploys com teste do k6, dois deles com falhas colocadas de propósito. Os que mais ensinaram:

| Teste | O que aconteceu | Usuários afetados |
|---|---|---|
| Versão boa ([microservices#41](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/41)) | Chegou a 100% dos usuários em 2 min 41 s. Passaram 8.917 pedidos entre 15h20 e 15h49 | Nenhum |
| Recusa indevida de doações ([gitops#57](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/57)) | Passou no k6, e o Prometheus desfez a troca sozinho, 4 min 28 s depois dela | 20 doações recusadas |
| Coluna que o banco não tem ([microservices#42](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/42)) | O k6 barrou em 1 min 10 s: 117 de 117 pedidos com erro | Nenhum |

O mecanismo funcionou. Acompanhar a troca é que foi difícil:

- **O teste ficava fora da aba do painel.** Ela só mostra o que pertence direto ao `Rollout`, e o k6 rodava numa cópia à parte. Levá-lo para os pods da versão nova ([gitops#60](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/60)) resolveu isso, mas misturou o teste às métricas de produção
- **O painel chama a troca de "Canary",** porque é o modo que usa o peso do ALB
- **As versões antigas continuam na árvore.** Uma falha já revertida parece atual

O enunciado pede deploy via Argo CD. Não pede uma estratégia de deploy.

## Decisão

**O blue/green sai, com tudo o que só existe por causa dele, e o `donation-service` volta a ser um `Deployment`.** O motivo, de quem mantém o projeto: a tela ficou poluída, e a aula que serviu de referência é bem mais didática. O assunto fica para um lab separado, com Istio.

- **A volta é por PR de reversão:** [microservices#44](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/44), [gitops#61](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/61) e [iac#63](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/63). O histórico da `main` não é reescrito
- **O Go 1.27.5 do `donation-service` fica.** Ele fechou 6 falhas conhecidas e não depende do blue/green
- **O `gitops` muda com o ambiente desligado.** Ligado, o Argo CD apagaria o `Rollout` antes de criar o `Deployment`, e o serviço ficaria sem nenhum pod

## Alternativas descartadas

**Manter e parar de mexer na tela.** Foi a recomendação: o mais caro já estava feito, e o caminho crítico ficava protegido. A tela, porém, continuaria como está.

**Limpar a tela,** com nomes mais claros para os passos e menos versões guardadas. Ajudaria em parte: o "Canary" e o desenho são do Argo Rollouts e não mudam.

**Trazer o Istio para cá.** No exemplo da aula, ele fica entre o balanceador e os pods, e isso permite usar a estratégia `blueGreen`, sem a lista de passos. A 0120 já tinha descartado o Istio pelo custo-benefício, e isso não mudou.

## Consequências

- **Uma versão nova volta a receber usuários assim que responde ao `/health`,** que não testa o banco. Das duas falhas da tabela, nenhuma seria barrada antes dos usuários
- **A volta à versão anterior depende de uma pessoa,** que reverte o commit `chore: promote` no `solidarytech-gitops`
- O deploy fica mais simples: um pod troca por vez, igual aos outros três serviços
- A IA volta a ler só `Deployment`
- O `ngo-service` e o `volunteer-service`, que seriam os próximos, ficam como estão

## O que esta decisão não resolve

- **Nada testa uma versão nova com o banco e a fila de verdade antes dos usuários.** A esteira roda os testes do código, mas não uma doação completa
- **A forma de voltar uma versão com problema** continua sem uma decisão própria

## Onde aprofundar

Para o lab:

- [`chip-rollouts.yml`](https://github.com/msfidelis/linuxtips-curso-containers-aws-eks-vanilla/blob/aula/argo_rollouts/chip-rollouts.yml): o exemplo da aula, com `blueGreen`, k6 e Prometheus sobre Istio.
- [*BlueGreen Deployment Strategy*](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/), no Argo Rollouts: o aviso sobre usar essa estratégia direto com o ALB.
- **Um k6 que não faz nenhum pedido aprova a versão.** O limite `http_reqs: ['count>500']` resolve.
- O código que funcionou está no [gitops#60](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/60), com o roteiro do k6 e as conferências do Prometheus.
