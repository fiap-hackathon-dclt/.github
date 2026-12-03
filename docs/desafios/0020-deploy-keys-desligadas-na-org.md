# 0020 — O GitHub recusa a deploy key do CD: organizações novas nascem com deploy keys desligadas

**Onde:** `solidarytech-iac`, `bootstrap/bootstrap.sh` · **Data:** 03/12/2026 · **Fase:** 5

## Sintoma

Na primeira execução do bootstrap com a seção da deploy key do CD ([0035](../decisoes/0035-cd-automatico-com-deploy-key-no-ssm.md)), o registro da chave pública no `solidarytech-gitops` falhou:

```
==> Deploy key do solidarytech-gitops, usada pelo CD
HTTP 422: Validation Failed (https://api.github.com/repos/fiap-hackathon-dclt/solidarytech-gitops/keys)
Deploy keys are disabled for this repository
```

## Investigação

- **O que ficou pela metade:** a chave privada foi gravada no SSM (`/solidarytech/github/gitops-deploy-key`, 11:37), a pública não chegou ao GitHub, e o diretório temporário foi apagado pelo `trap`. É o caso previsto pela ordem do script: a execução seguinte vê que falta a pública e gera um par novo.
- **O repositório não tem configuração de deploy key.** A listagem (`GET /repos/.../keys`) funciona e devolve `[]`; só a criação é recusada.
- **A organização tem:**

  ```
  $ gh api orgs/fiap-hackathon-dclt --jq .deploy_keys_enabled_for_repositories
  false
  ```

- **A documentação do GitHub** diz que organizações novas são criadas com a criação de deploy keys desligada. A configuração fica em *Settings → Member privileges → Deploy keys*, e só um owner a muda. Pela API, é o campo `deploy_keys_enabled_for_repositories` do `PATCH /orgs/{org}`, que pede o escopo `admin:org`. O `gh` usado no bootstrap tem só `gist`, `read:org`, `repo` e `workflow`.
- **No ToggleMaster, o problema não apareceu** porque o CD usava um token pessoal (`GITOPS_TOKEN`), e não deploy key.

## Causa

A política da organização `fiap-hackathon-dclt` proíbe deploy keys em todos os repositórios. É o padrão do GitHub para organizações novas, e a 0035 foi decidida sem conferir essa configuração.

## Solução

A configuração foi ligada na organização por um owner, pela interface (*Settings → Member privileges → Deploy keys → Enabled*). É a única granularidade que existe: ligada ou desligada para a org inteira. Não há opção por repositório nem só de leitura.

- **Por que pela interface, e não pelo script:** mudar pela API pede o escopo `admin:org`, que dá poder sobre a organização inteira, e o `gh` do bootstrap não o tem.
- **O bootstrap passou a conferir a configuração no começo.** Se ela estiver desligada, ele para antes de gravar qualquer coisa no SSM e diz onde ligar.
- **Não é possível ligar só para criar a chave e desligar depois.** Desligar desativa todas as deploy keys existentes, e o CD pararia.
- **Descartadas:**
  - **voltar ao token pessoal:** expira e fica preso a uma conta;
  - **GitHub App:** fora do prazo, como na [0025](../decisoes/0025-variables-pelo-terraform-segredos-na-aws.md).
- **Avaliado e não adotado agora:** exigir 2FA na organização. Os dois membros, ambos owners, já usam 2FA, mas a org não o exige.

> **03/12/2026, conferido depois de ligar:** o bootstrap terminou com `gerada e registrada`. O parâmetro no SSM foi para a versão 2 às 14:54:22 UTC, sobrescrevendo a chave órfã da primeira tentativa, e a chave pública foi registrada às 14:54:24. Os 6 repositórios da org têm uma deploy key no total: a `solidarytech-cd`, com escrita, no `solidarytech-gitops`. Uma terceira execução respondeu `já existia`, com a mesma chave e o parâmetro ainda na versão 2.

## Como verificar

`gh api orgs/fiap-hackathon-dclt --jq .deploy_keys_enabled_for_repositories` devolve `true`, o bootstrap termina com `1c. [OK] Deploy key do GitOps (gerada e registrada)`, e `gh repo deploy-key list --repo fiap-hackathon-dclt/solidarytech-gitops` mostra a `solidarytech-cd` com escrita.
