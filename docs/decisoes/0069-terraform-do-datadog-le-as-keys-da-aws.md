# 0069 — O Terraform do Datadog lê as keys do Secrets Manager

**Status:** aceita · **Domínio:** Segurança · IaC · CI/CD · **Data:** 24/12/2026 · **Fase:** 5 · **Validação:** validada em 24/12. No merge do [PR #28](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/28), o job `secrets` testou as duas keys na conta real e gravou o segredo, e o `ExternalSecret` do Collector continuou pedindo só a API key e o site. No [PR #29](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/29), o Terraform leu as duas no plan e no apply, e nenhuma aparece no plan nem no state

> Supera a D3 da [0065](0065-stage-datadog-e-monitor-de-queda-total.md) em um ponto: de onde o Terraform lê as keys.

## Contexto

O provider do Datadog exige duas keys: a API key, que o Collector já usa, e a Application key. As duas são digitadas no environment `production`, mas o `IaC — Observability` só copia a primeira para a AWS.

A D3 da 0065 dizia que a esteira leria as duas direto do environment. Isso contradiz a [0040](0040-segredo-digitado-entra-pelo-github.md): segredo digitado entra pelo environment, um job grava na AWS, e quem consome lê da AWS. A 0040 já citava a Application key do Datadog como um desses casos.

O `terraform-apply.yml` da `reusable-workflows` também não declara essas keys. Usá-las direto do GitHub exigiria mudar a biblioteca e publicar uma versão.

## Decisão

- **O job `secrets` do `IaC — Observability` grava também a Application key,** no segredo que já existe, `solidarytech/datadog/account`, no campo `DD_APP_KEY`. Antes de gravar, ele testa as duas no Datadog: se uma não passa, o segredo fica como está
- **O stage `datadog` lê os três campos de lá,** com o recurso `ephemeral` do Terraform, e configura o provider com eles
- **O Collector não muda.** O `ExternalSecret` dele pede só `DD_API_KEY` e `DD_SITE`, então a Application key não chega ao pod

## Alternativas descartadas

**As keys por `tf-vars`, direto do GitHub, como no ToggleMaster.** Exige uma versão nova da `reusable-workflows` e foge da regra da 0040.

**Um job próprio com as keys em variáveis de ambiente, sem o workflow reutilizável.** Repete os passos do Terraform no apply e no destroy, e cada cópia precisa de manutenção.

**Um `data source` comum no lugar do `ephemeral`.** O valor das keys ficaria gravado no state.

> 26/12/2026 — para as keys, nada muda. O endereço do webhook do Slack entra no state, porque o recurso dele não aceita `ephemeral` ([0093](0093-datadog-chega-ao-slack-por-webhook.md)). A chave da integração do PagerDuty entra pelo mesmo motivo ([0095](0095-datadog-abre-e-fecha-incidente-por-webhook.md)).

## Consequências

- **Trocar de trial continua com os mesmos passos:** atualizar os secrets no GitHub e rodar o `IaC — Observability`. São duas keys em vez de uma
- **As duas keys são trocadas juntas.** Se faltar uma no GitHub, nada é gravado
- **A Application key passa a existir em dois lugares:** no environment e no Secrets Manager
- **O apply do ambiente não depende do GitHub para ter as keys.** O segredo fica fora do Terraform e sobrevive ao destroy

## O que esta decisão não resolve

- Onde o apply do stage `datadog` roda: a [0044](0044-conta-do-datadog-trocavel.md) e a 0065 dizem coisas diferentes

  > **24/12/2026, respondido pela [0070](0070-stage-datadog-no-apply-e-no-observability.md):** no `IaC — Apply` e no `IaC — Observability`.

- Se a role de plan pode ler este segredo, para o plan rodar nos PRs

  > **24/12/2026, respondido pela [0071](0071-plan-do-datadog-com-a-permissao-que-ja-existe.md):** já pode, com o ambiente ligado, e isso basta.

- Duas keys válidas, cada uma de uma conta: não foi testado se o Datadog recusa o par. Se não recusar, o Collector envia, mas o Terraform não cria o monitor

## Onde aprofundar

- [Recursos `ephemeral`](https://developer.hashicorp.com/terraform/language/block/ephemeral) no Terraform.
- A [0021 do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0021-api-key-do-datadog-por-tf-vars.md), que passou a key por `tf-vars`.
