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

Decidida em 29/12 e ainda não aplicada: o módulo `eks` ganha a opção `before_compute`, na v1.4.0, e o `vpc-cni` passa a nascer antes dos nós. Só vale para nós novos, então a prova sai na primeira subida com ela.

## Como verificar

```bash
kubectl get nodes -o custom-columns=NO:.metadata.name,PODS:.status.allocatable.pods
```

Os nós fixos mostram 110, e não 29.
