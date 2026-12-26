# 0047 — A validação do gitops falhou sem nada errado nos arquivos

**Onde:** `solidarytech-gitops` (`validate.yml`) · **Data:** 26/12/2026 · **Fase:** 5

## Sintoma

Logo depois do merge do [PR #33](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/33), a validação da `main` ficou vermelha. O mesmo conteúdo tinha passado no PR, 33 minutos antes. O erro apareceu no `donation-service`, que o PR nem tocava.

## Investigação

- O log não aponta campo errado. A mensagem é `failed downloading schema … giving up after 3 attempt(s)`, em 7 recursos.
- O `analytics-service`, conferido segundos antes na mesma execução, passou.
- Em 79 execuções da validação, foi a primeira falha.
- Rodar de novo, sem mudar nada, passou.

## Causa

O `kubeconform` compara cada recurso com um modelo do Kubernetes, baixado do `raw.githubusercontent.com`. O download falhou, e a ferramenta desistiu depois de 3 tentativas. O log não diz se o site recusou ou se estava fora.

A esteira aumentava a chance disso: chamava a ferramenta 14 vezes por execução, e cada chamada baixava os modelos de novo.

## Solução

**Na hora:** rodar de novo só a etapa que falhou.

O deploy não parou, porque o Argo CD não espera pela validação da `main`. O risco era num PR: ali ela é obrigatória, e a mesma falha seguraria um merge urgente.

**Para não se repetir** ([PR #34](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/34), em 26/12): os modelos ficam guardados entre as execuções, com a opção `-cache` do `kubeconform` e o `actions/cache`.

Ligar a opção não bastava. Com o cache cheio e a rede bloqueada:

| Onde a ferramenta procura os modelos | Recursos validados |
|---|---|
| Em dois endereços, como era | 121 de 177 |
| Num endereço só, escolhido pelo grupo do recurso | 177 de 177 |

Com dois, ela procurava um `Application` do Argo CD primeiro no endereço do Kubernetes e recebia "não existe". Essa resposta não vai para o cache, então toda execução continuava dependendo do site.

**O preço:** um chart com um grupo novo de CRD precisa entrar na lista `SCHEMAS` do `validate.yml`. Se faltar, a validação reprova com `could not find schema`.

## Como verificar

`gh run view <id> --log-failed | grep "failed downloading schema"`. Se aparecer algo, o problema é o download, e não o arquivo, e basta `gh run rerun <id> --failed`.

No passo **Cache schemas**, `Cache restored` quer dizer que a execução usou os modelos guardados. `Cache not found` só deve aparecer quando o `validate.yml` muda, ou depois de [7 dias sem uso](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching), quando o GitHub apaga o cache. A primeira validação da `main` encheu o cache em 26/12, e a seguinte, a do [PR #35](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/35), já usou os modelos guardados.
