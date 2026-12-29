# 0112 — Os serviços entram primeiro no DefectDojo, e o GitOps em seguida

**Status:** superada por [0116](0116-defectdojo-aposentado.md) · **Domínio:** Segurança · CI/CD · **Data:** 29/12/2026 · **Fase:** 5 · **Validação:** não validada

> Restringe a [0018](0018-defectdojo-no-eks-pelo-argo-cd.md), que previa os relatórios de todos os repositórios.

> **29/12/2026 — superada em parte pela [0115](0115-reescanear-o-que-esta-em-producao.md).** Caiu: a ordem de entrada dos relatórios das esteiras. Só a do `aiops-service` chegou a ser ligada, e as outras quatro e o GitOps não entram. Os achados do GitOps continuam sem lugar de triagem.

> **29/12/2026, superada pela [0116](0116-defectdojo-aposentado.md).** Nenhum repositório envia relatórios.

## Contexto

Os achados abertos na última execução de cada esteira, em 29/12:

| Repositório | Achados | O que acontece com eles |
|---|---|---|
| Serviços (5) | 5 médios no código Python, nenhum segredo, nenhum no Go. Nas dependências e na imagem, nenhum crítico; os demais não aparecem no log | Só o crítico e o segredo reprovam |
| GitOps (14 charts) | 199: 4 críticos, 27 altos, 55 médios e 113 baixos | Nada reprova ([0056](0056-thanos-sem-disco-antes-do-slo.md)): ficam 30 dias num artefato |
| IaC (5 stages) | Nenhum alto ou crítico sem justificativa | Reprovam na esteira; a exceção fica no Git, com o motivo ao lado |

O volume está no GitOps, e não nos serviços. Os 4 críticos são a mesma regra: um componente da plataforma com acesso aos segredos do cluster. Alguns precisam dele, e hoje não há onde registrar quem aceitou e por quê.

## Decisão

1. **Primeiro os 5 serviços:** Gitleaks, Gosec ou Bandit, e Trivy nas dependências e na imagem. É o menor pedaço que prova o caminho inteiro, da esteira à tela
2. **Em seguida o GitOps:** o Trivy de configuração do Kubernetes, um produto por chart, no caminho que o `validate.yml` já usa

## Alternativas descartadas

**Só os serviços.** Menos trabalho, mas quase nada para triar.

**Os três de uma vez.** O IaC acrescenta pouco, porque a esteira dele já reprova alto e crítico, e pede mudança na esteira reutilizável, que hoje não gera relatório.

## Consequências

- O DefectDojo mostra código, dependência, imagem e Kubernetes num lugar só
- O GitOps vai precisar de uma permissão da AWS que hoje não tem, só para gravar no bucket e só a partir da `main`

## O que esta decisão não resolve

- **Os achados médios e baixos do IaC** continuam só no log. Ficam para o refinamento
- Quem faz a triagem, e em quanto tempo

## Onde aprofundar

A [0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md), sobre o caminho dos relatórios.
