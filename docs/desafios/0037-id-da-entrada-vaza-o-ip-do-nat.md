# 0037 — O `sensitive()` esconde o `cidr` no plan, mas o ID da entrada leva o IP do NAT ao log público

**Onde:** `solidarytech-iac` (`infra/allowlist.tf`) · **Data:** 16/12/2026 · **Fase:** 5

## Sintoma

O PR #21 grava o IP do NAT na allowlist com `cidr = sensitive(...)`. A ideia era manter o IP liberado fora do log público da esteira ([ADR 0053](../decisoes/0053-allowlist-em-prefix-list-liberada-por-script.md)). O plan do PR saiu limpo, com `cidr = (sensitive value)` e nenhum IPv4 público no log.

No apply depois do merge, uma busca no log achou um IPv4 público:

```
aws_ec2_managed_prefix_list_entry.nat: Creation complete after 2s [id=pl-0291706d105e28caa,<IP>/32]
```

A comparação, feita sem imprimir o valor, mostrou que era o IP do NAT.

## Investigação

- O `sensitive()` marca o valor do atributo. O Terraform o esconde no diff do plan e nos outputs.
- O ID do recurso `aws_ec2_managed_prefix_list_entry` é `prefix_list_id,cidr`. O ID não é marcado, e o Terraform o imprime nas linhas de progresso: `Creation complete`, `Refreshing state...` e `Destroying...`.
- O plan do PR saiu limpo porque a entrada ainda não existia e não houve refresh dela. Agora que o recurso existe, todo plan do `infra` com o ambiente ligado imprime o ID no refresh, e o destroy também.
- É o IP do NAT, e não o IP que uma pessoa liberou pelo script. A comparação com este último deu diferente.
- O IP do NAT já saía no log de todo destroy antes de a entrada existir. No destroy manual de 16/12, às 21:16 UTC, ele aparece também no `public_ip` da EIP e do NAT gateway, no plan de destruição. A entrada da allowlist não abriu uma exposição nova.

## Causa

A proteção cobriu o atributo, mas o ID repete o atributo. A descrição do PR #21 afirmou que o `sensitive()` tirava o IP do log público sem que o formato do ID do recurso tivesse sido conferido.

## Solução

A exceção foi aceita pelo usuário em 16/12/2026 e registrada na [0053](../decisoes/0053-allowlist-em-prefix-list-liberada-por-script.md). O IP do NAT pode aparecer no log da esteira, porque é da infraestrutura, muda a cada apply, só serve para tráfego que sai da VPC e já aparece para todo serviço externo que o cluster chama.

A alternativa era tirar a entrada do Terraform e gravá-la por um job na esteira, com `::add-mask::` antes de qualquer impressão, como faz a limpeza do destroy. Ela foi descartada: seriam um job a mais e uma entrada fora do state para proteger um IP sem risco. O `sensitive()` continua, porque mantém o IP fora do diff do plan.

**Lição:** para esconder um valor, é preciso saber todos os lugares onde ele aparece. Um ID composto repete os atributos que o formam.

## Como verificar

Buscar IPv4 públicos no log de um plan ou apply do `infra` com o ambiente ligado e comparar cada um com o IP do NAT, sem imprimir os valores. O esperado é aparecer só o IP do NAT, e nunca um IP liberado pelo script.
