# 0058 — O chart do Thanos volta a ser baixado, como os outros charts

**Status:** aceita · **Domínio:** GitOps · Segurança · **Data:** 17/12/2026 · **Fase:** 5 · **Validação:** validada em 17/12. O Argo CD instalou o Thanos com o chart baixado do repositório clássico, que redireciona para `steve.hipwell.xyz`. O pacote tem o mesmo sha256 do analisado na 0056, e a renderização é idêntica à do chart guardado

## Contexto

A [0056](0056-thanos-sem-disco-antes-do-slo.md) decidiu guardar no Git só o chart `stevehipwell/thanos`, pelo risco: um mantenedor só, nota 0 em revisão de código no OpenSSF Scorecard e nenhuma versão assinada. Guardado, o que foi revisado seria o que roda, e uma versão regravada pelo autor não chegaria ao cluster.

Na implementação, no PR #16 do gitops, a pasta guardada somou 69 arquivos. Eram 60 templates, dos quais só os do Receive e do Secret do bucket estavam em uso. Ela também exigiu exceções que nenhum outro chart tem: a regra do `.gitignore`, a dependência declarada sem `repository` e um ajuste no CI ([desafio 0038](../desafios/0038-chart-guardado-validado-como-outro-chart.md)).

O usuário considerou que isso polui o projeto e o tira do padrão dos outros charts embrulho, e decidiu assumir os riscos.

## Decisão

| # | Decisão |
|---|---|
| **G1** | **O embrulho declara o `stevehipwell/thanos` 1.24.3 com o repositório clássico** (`https://stevehipwell.github.io/helm-charts/`) e o `Chart.lock`, como os outros. O `.gitignore` volta a ignorar `charts/`. Supera a resposta da 0056 sobre guardar o pacote no Git |
| **G2** | **Os riscos ficam aceitos:** uma versão regravada chegaria ao cluster; o cluster recriado todo dia baixa o chart toda manhã; se o repositório do autor sair do ar, o Thanos não instala até trocar o endereço; e uma atualização mostra só o número da versão |
| **G3** | **Continuam:** a versão fixa, a imagem por digest, a varredura do Trivy no que o embrulho renderiza e a comparação do `helm template` das duas versões numa atualização. O `find` do CI segue ignorando `charts/` |

## Alternativas descartadas

**Manter o chart guardado.** É o que a 0056 decidiu, com 69 arquivos e exceções fora do padrão.

**Conferir o sha256 do pacote no CI.** Só detectaria uma regravação depois do fato. O Argo CD baixa o chart sozinho, sem passar pelo CI.

**O endereço OCI (`oci://ghcr.io/…`).** O CI cadastra os repositórios com `helm repo add`, que não aceita OCI.

**Um registry espelho.** Continua como evolução, para quando houver vários clusters.

## Consequências

- O embrulho tem 4 arquivos, como os outros. O pacote baixado tem o mesmo sha256 (`a772c804…`) que tinha o guardado, e a renderização é idêntica
- O endereço clássico já redireciona para `steve.hipwell.xyz`. O `helm repo add` e o `helm dependency build` seguem o redirecionamento
- O controle mais forte que sobra é a imagem fixada por digest. Ele não cobre um template novo que traga outra imagem

## O que esta decisão não resolve

- A proteção contra uma versão regravada, que só um registry espelho ou versões assinadas dariam

## Onde aprofundar

A [0056](0056-thanos-sem-disco-antes-do-slo.md), com a análise de confiança do chart, e o [desafio 0038](../desafios/0038-chart-guardado-validado-como-outro-chart.md).
