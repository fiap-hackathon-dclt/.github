# 0055 — Os nós fixos aceitam 29 pods, mesmo com a delegação de prefixos ligada

**Onde:** `terraform-aws-modules/eks` e `solidarytech-iac/infra/cluster.tf` · **Data:** 29/12/2026 · **Fase:** 5

## Sintoma

Ao conferir se o DefectDojo caberia no cluster, os dois nós fixos estavam quase sem vaga de pod, com CPU e memória sobrando:

| Nó | Pods | Limite | CPU em uso | Memória em uso |
|---|---|---|---|---|
| us-east-1a | 27 | 29 | 24% | 55% |
| us-east-1b | 23 | 29 | 22% | 50% |

O `cluster.tf` liga a delegação de prefixos do VPC CNI, com o comentário "mais pods por nó sem trocar o tipo de instância". Com ela, a AWS recomenda 110 pods por nó desse tamanho.

## Investigação

- **A delegação está ligada e funcionando:** `ENABLE_PREFIX_DELEGATION=true` no `aws-node`, e os dois nós têm dois prefixos cada um nas interfaces de rede.
- **Mas o limite do kubelet é 29.** O número vem do menor tipo da lista do node group: um `m5.large` tem 3 interfaces de 10 IPs, o que dá 29. Os nós são `t3.large`, que chegariam a 35.
- **O limite é calculado quando o node group nasce.** A [documentação da AWS](https://docs.aws.amazon.com/eks/latest/userguide/cni-increase-ip-addresses.html) diz que ele só muda nos nós criados depois da mudança.
- **O node group nasce antes da configuração.** Na subida de 29/12, o node group foi criado às 9h46 e o add-on `vpc-cni`, às 9h48. No módulo `eks`, os add-ons esperam os nós: `depends_on = [aws_eks_node_group.managed]`.

## Causa

A ordem no módulo. Quando a AWS calcula o limite dos nós, a delegação de prefixos ainda não foi ligada, e ela usa a conta antiga. Como o ambiente é recriado todo dia, isso se repete a cada subida.

## Solução

O módulo `eks` ganhou a opção `before_compute`, na v1.4.0 ([PR #5](https://github.com/fiap-hackathon-dclt/terraform-aws-modules/pull/5)), e o `cluster.tf` a liga no `vpc-cni` ([PR #54](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/54)). O add-on passa a nascer antes dos nós. Só vale para nós novos, então o PR foi mergeado com o ambiente derrubado, e a prova saiu na subida seguinte:

| 29/12/2026 | Subida da manhã | Subida da tarde, com a correção |
|---|---|---|
| Node group criado | 9h46min29 | 14h11min41 |
| Add-on `vpc-cni` criado | 9h48min21, depois dos nós | 14h11min06, antes dos nós |
| Limite de pods por nó | 29 | **110** |
| Memória livre para pods, por nó | 7.249.736 Ki | 7.249.736 Ki |

A memória reservada pelo sistema não mudou. Agora o que limita cada nó é a memória e a CPU, e não a quantidade de pods.

**O que ainda não foi provado:** o destroy com a ordem nova.

## Como verificar

```bash
kubectl get nodes -o custom-columns=NO:.metadata.name,PODS:.status.allocatable.pods
```

Os nós fixos mostram 110, e não 29.
