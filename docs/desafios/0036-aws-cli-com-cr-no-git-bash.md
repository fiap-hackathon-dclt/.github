# 0036 — No Git Bash do Windows, o AWS CLI devolve `\r` e quebra a conta do script

**Onde:** `solidarytech-iac` (`scripts/liberar-ip.sh`) · **Data:** 15/12/2026 · **Fase:** 5

## Sintoma

Na primeira execução real do script da allowlist ([ADR 0053](../decisoes/0053-allowlist-em-prefix-list-liberada-por-script.md)), no Windows, a entrada foi gravada, mas a saída trouxe no meio:

```
scripts/liberar-ip.sh: line 88: ((: 20: syntax error: invalid arithmetic operator (error token is "")
```

A linha 88 é a checagem de lista cheia, `(( total >= maximo ))`.

## Investigação

- Os bytes da saída do AWS CLI, vistos com `od -c`, foram `2 \t 2 0 \r \n`: no Git Bash, o `--output text` termina as linhas com `\r\n`.
- O `read` e o `$(...)` tiram o `\n`, mas não o `\r`. O `maximo` virou `20\r`, que não é um número.
- Dentro de um `if`, o erro da conta vale como "falso", e o `set -e` não para o script. No Windows, a checagem de lista cheia nunca disparava.
- Os testes antes do PR não pegaram o problema. A execução real parou no passo 3, antes da conta, porque a lista ainda não existia, e o `shellcheck` não enxerga o conteúdo das variáveis.
- Para confirmar, o script antigo foi rodado contra um AWS CLI falso, que responde com `\r\n`, com a lista cheia (2 de 2). Ele passou direto pela checagem e tentou gravar.
- No Linux, onde roda o job de limpeza do destroy, o problema não existe.

## Causa

O AWS CLI para Windows termina as linhas da saída em texto com `\r\n`, e o Bash só remove o `\n`.

## Solução

A função `aws_texto` roda o CLI com `--output text` e remove o `\r`. Ela é usada nas quatro leituras do script. Com o mesmo AWS CLI falso, a gravação normal passa pelas quatro etapas, e a lista cheia mostra a mensagem certa e sai com código 1.

**Lição:** um "funcionou" com um erro impresso no meio não é sucesso. E um teste que para antes da parte delicada não testa a parte delicada.

## Como verificar

Rodar o script no Git Bash do Windows: a saída não traz `syntax error`. Com a lista cheia, aparece "A lista está cheia".
