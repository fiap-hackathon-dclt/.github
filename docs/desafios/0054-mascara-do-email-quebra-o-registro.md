# 0054 — A máscara do e-mail quebrou o registro dos PRs que a IA leu

**Onde:** `aiops-service`, em `memoria.py` e `emails.py` (ADRs [0102](../decisoes/0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md) e [0103](../decisoes/0103-os-guardrails-da-ia-ficam-no-codigo.md)) · **Data:** 28/12/2026 · **Fase:** 5

## Sintoma

No alerta de teste das 17h36, a análise saiu certa no Slack. Na tabela, 15 dos 16 passos abriram normalmente. O dos PRs não abriu: `Invalid escape`. Dentro dele, 14 trechos sem nenhum e-mail tinham virado `[e-mail]`:

```
infra/aiops.tf\[e-mail]@ -82,6 +82,19 @@
```

## Investigação

O trecho original é o cabeçalho que o GitHub põe em cada bloco alterado de um PR: uma quebra de linha e `@@ -82,6 +82,19 @@`.

O texto que vai para a IA não passa por essa máscara. Ela só é usada na mensagem do Slack e na gravação da tabela. Por isso os pareceres saíram certos: o erro ficou só no registro.

## Causa

O código convertia a resposta para JSON e **depois** trocava os e-mails. No JSON, a quebra de linha vira dois caracteres, `\n`. O `n` colado no `@@` virou `n@`, que parece um e-mail cortado no meio, e a máscara aceita e-mail cortado de propósito. A troca levou o `n` e deixou a barra sozinha, o que não é JSON válido.

Um e-mail de verdade logo depois de uma quebra de linha causaria o mesmo erro. Só apareceu agora porque foi a primeira vez que as linhas de um PR entraram em toda análise.

## Solução

No ar desde 28/12, 18h36 ([microservices#32](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/32)):

1. Trocar os e-mails em cada texto **antes** de converter para JSON.
2. Exigir uma letra ou um número antes do `@`. Sem isso, um `+@pytest.fixture` num PR em Python também viraria `[e-mail]`.
3. Deixar passar versão de ferramenta, como `cd.yml@v3.0.0`. A máscara já a escondia antes, 35 vezes no código de dezembro. Se a causa fosse uma troca de versão, o Slack diria "voltar o `[e-mail]`".

Com a correção, o registro real que não abria volta a abrir, igual ao original.

**O que ficou como está:** uma resposta que já traz um JSON dentro do texto, como a consulta ao cluster, ainda pode perder um pedaço desse JSON de dentro. O registro abre, e hoje ninguém lê essa parte. Quem fizer o portal da [ADR 0102](../decisoes/0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md) precisa saber disso.

## Como verificar

Num alerta de teste, o passo `prs` da tabela abre como JSON e mostra os cabeçalhos `@@` inteiros.

No alerta de teste das 18h38, os 16 passos abriram. O dos PRs trouxe os 14 cabeçalhos `@@` inteiros, nenhuma troca errada e nenhum e-mail.
