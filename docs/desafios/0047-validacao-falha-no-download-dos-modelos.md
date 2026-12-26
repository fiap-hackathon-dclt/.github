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

A esteira aumenta a chance disso: chama a ferramenta 14 vezes por execução, e cada chamada baixa os modelos de novo.

## Solução

Rodar de novo só a etapa que falhou.

O deploy não parou, porque o Argo CD não espera pela validação da `main`. O risco é num PR: ali ela é obrigatória, e a mesma falha seguraria um merge urgente.

**Em aberto:** guardar os modelos já baixados. O `kubeconform` tem a opção `-cache`, e a versão dos modelos já é fixa na esteira. Assim, ela só dependeria do site quando essa versão mudasse.

## Como verificar

`gh run view <id> --log-failed | grep "failed downloading schema"`. Se aparecer algo, o problema é o download, e não o arquivo, e basta `gh run rerun <id> --failed`.
