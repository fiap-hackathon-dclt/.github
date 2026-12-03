# 0037 — CI e CD no mesmo workflow, um arquivo por serviço com o nome do serviço

**Status:** aceita · **Domínio:** CI/CD · **Data:** 03/12/2026 · **Fase:** 5 · **Validação:** validada em 03/12. No PR #14 dos microsserviços, o Git registrou as 4 renomeações no commit separado, e os 4 jobs `cd` apareceram como *skipped* dentro da execução de cada serviço. No merge (`dd819a1`), cada serviço teve uma execução só, com `ci` e `cd`, sem nenhuma execução extra

## Contexto

A C3 da [0035](0035-cd-automatico-com-deploy-key-no-ssm.md) pôs o CD como um job `cd` no mesmo workflow do CI, e descartou o modelo do ToggleMaster em uma linha. Esta ADR registra a comparação feita depois, com as execuções reais do `flag-service`, e a mudança no nome dos arquivos.

No ToggleMaster, cada serviço tinha dois workflows: o `ci.yml` e o `cd.yml`. O `cd.yml` era disparado por `workflow_run` quando o CI terminava, conferia três condições no `if` (sucesso, push e `main`) e lia o SHA da imagem no evento (`workflow_run.head_sha`). Cada serviço tinha repositório próprio. Aqui, os quatro dividem um repositório ([0001](0001-servicos-juntos-plataforma-separada.md)).

## Decisão

- **Um workflow por serviço, com dois jobs:** `ci`, que chama o `go-ci` ou o `python-ci`, e `cd`, que chama o `cd.yml` com `needs: ci`, só no push na `main`
- **O arquivo e o `name:` levam só o nome do serviço:** `donation-service.yml`, com `name: donation-service`. O filtro de caminho de cada workflow aponta para o nome novo
- **A renomeação vai num commit separado do job `cd`.** Com as duas mudanças juntas, a semelhança fica abaixo de 50%, o Git não reconhece a renomeação, e o `git log --follow` perde o histórico do arquivo

## Alternativas descartadas

**Dois arquivos por serviço, com `workflow_run`, como no ToggleMaster.** Conferido nas execuções do `flag-service` de 10/10/2026:

- **Todo CI dispara um CD, inclusive em PR.** O CI de PR das 14:33 gerou um CD *skipped* às 14:35. Aqui seriam 8 arquivos numa pasta só, e um PR que mexe nos 4 serviços deixaria 4 execuções mortas na lista
- **A execução do CD fica associada ao último commit da `main`, e não ao promovido.** Aquele CD, disparado pelo PR do commit `e3f95e8`, aparece como `c1446d1`. Com dois merges próximos, o CD de um commit aparece com o SHA de outro
- **O vínculo com a imagem testada é um SHA lido do evento,** e a única barreira contra um CI de PR virar deploy são as três condições do `if`
- **O `cd.yml` não tinha grupo de concorrência**

**Manter o sufixo `-ci` no nome.** O arquivo passou a fazer CI e CD.

## Consequências

- Um commit da `main` mostra, numa tela só, se foi testado e implantado: o grafo `ci → cd` da mesma execução
- O CD promove o `github.sha` da execução que construiu a imagem, e não há como promover outra
- Dois merges seguidos no mesmo serviço: o mais novo cancela a execução anterior inteira, CD incluído. O `cancel-in-progress: true` foi mantido, porque o push no gitops é atômico e o merge mais novo é o que deve chegar ao cluster
- Desligar só o CD de um serviço exige um commit: desativar o workflow na interface desliga o CI junto. No ToggleMaster, bastava desativar o `cd.yml`
- Cada workflow ganha cerca de 13 linhas
- Com o arquivo renomeado, o GitHub trata o workflow como novo: as execuções anteriores ficam sob o nome antigo, `<serviço> CI`

## O que esta decisão não resolve

- Os callers de exemplo do `reusable-workflows` (`go-ci`, `python-ci` e `cd`) ainda usam o nome `<serviço>-ci.yml`

  > **03/12/2026:** corrigido no [PR #6 do `reusable-workflows`](https://github.com/fiap-hackathon-dclt/reusable-workflows/pull/6). Os três exemplos usam `<serviço>.yml`, e o do `go-ci` passou a ler a role em `vars.AWS_ROLE_ARN`.

## Onde aprofundar

A C3 da [0035](0035-cd-automatico-com-deploy-key-no-ssm.md); o `.github/workflows/cd.yml` do `flag-service` no ToggleMaster; o [`docs/cd/`](https://github.com/fiap-hackathon-dclt/reusable-workflows/tree/main/docs/cd) do `reusable-workflows`.
