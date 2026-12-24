# 0044 — A role já tinha a permissão, e o acesso continuou negado por 4 min 33 s

**Onde:** `solidarytech-iac` (`infra`) e `solidarytech-microservices` (`volunteer-service`) · **Data:** 24/12/2026 · **Fase:** 5

## Sintoma

O `GET /volunteers/<ngo_id>` respondeu 500 por 5 min, das 22:18:30 às 22:23:37 UTC. Foi logo depois do merge do iac #30, com o índice e a permissão, e do microservices #20, com o código que usa os dois. Entre um merge e outro passaram 1 min 33 s.

## Investigação

| Hora (UTC) | O que aconteceu |
|---|---|
| 22:10:27 | O Apply começa a criar o índice |
| 22:18:30 | O código novo está no ar, e a lista começa a dar 500 |
| 22:19:03 | O índice fica pronto, 8 min 37 s depois, com a tabela vazia |
| 22:19:04 | O Apply troca a role do serviço |
| 22:23:37 | A lista volta, sem nenhuma ação |

O log do serviço mostrava `AccessDeniedException` na `Query`, e continuou mostrando com a role já trocada. A política tinha a ação e o ARN certos, e o simulador do IAM, com a role real, respondia `allowed`.

## Causa

Foram duas esperas, uma depois da outra:

- **O Terraform só troca a role depois do índice,** porque a política usa o ARN que vem da tabela. O código chegou antes dos dois.
- **Uma mudança no IAM não vale na hora.** A AWS avisa que ela leva um tempo para ser vista em todos os pontos ([documentação](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot.html)). Aqui foram 4 min 33 s.

## Solução

Não havia o que corrigir, e ninguém usava a lista. Numa rota em uso, o caminho sem erro tem três passos:

1. o PR da infra **soma** a permissão nova, sem tirar a antiga;
2. o do código só entra com o Apply terminado e uns 5 min de folga;
3. outro PR tira a permissão antiga.

**Lição:** um `AccessDenied` logo depois de mudar a role não prova que a política está errada.

## Como verificar

O simulador separa os dois casos. Se ele responde `allowed` e o serviço continua negado, é só esperar:

```bash
aws iam simulate-principal-policy --policy-source-arn <arn da role> \
  --action-names dynamodb:Query --resource-arns <arn da tabela>/index/ngo_id-index \
  --query 'EvaluationResults[0].EvalDecision' --output text
```
