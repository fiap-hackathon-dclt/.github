# 0005 — O Gosec da action aprova código Go 1.27 sem analisar nada

**Onde:** `reusable-workflows`, `go-ci` · **Data:** 28/11/2026 · **Fase:** 5

## Sintoma

Rodando a mesma imagem que a action `securego/gosec@v2.29.0` usa, contra o `analytics-service` e o `donation-service`:

```
Summary:
  Gosec  : dev
  Files  : 0
  Lines  : 0
  Nosec  : 0
  Issues : 0
```

O código de saída é 0. No CI, isso apareceria como SAST aprovado.

## Investigação

**A action não usa a versão do nome.** O `action.yml` da tag `v2.29.0` aponta para uma imagem fixada por digest, comentada como `# 2.28.0`.

**A imagem tem Go 1.26.5.** O erro só aparece filtrando a saída:

```
Golang errors in file: [.]:
  > [line 0 : column 0] - loading files from package ".": err: exit status 1:
    stderr: go: go.mod requires go >= 1.27 (running go 1.26.5; GOTOOLCHAIN=local)
```

**Instalar o Gosec v2.29.0 com o Go do projeto resolve só em parte.** Ele passa a ler 5 arquivos e 575 linhas, mas o relatório traz `could not import context (... cannot decode ...)`. A biblioteca que ele usa para ler os tipos é anterior ao formato do Go 1.27, e as regras que dependem de tipo ficam cegas.

**A v2.30.0, de 23/10/2026, resolve.** Nenhum erro de carregamento, e no `donation-service` ela encontra 6 achados reais, como o servidor HTTP sem timeout (G114).

## Causa

O Gosec analisa o código carregando-o com o compilador Go. Uma ferramenta construída com um Go mais antigo que o declarado no `go.mod` não consegue carregar o módulo. E o Gosec trata a falha de carregamento como "nada a reportar", não como erro.

## Solução

No `go-ci`, o Gosec deixa de vir pela action e passa a ser instalado com o Go do próprio serviço:

```yaml
- run: go install github.com/securego/gosec/v2/cmd/gosec@v2.30.0
```

A versão continua fixa. Como o Go vem do `go.mod`, a ferramenta sempre usa a mesma versão de Go que o código. A [ADR 0021](../decisoes/0021-workflows-reutilizaveis-v1.md) registra a mudança junto com o resto da adaptação dos workflows.

## Como verificar

O relatório precisa contar arquivos e não pode trazer erro de carregamento:

```bash
docker run --rm -v "$PWD/donation-service":/src -w /src golang:1.27.4-alpine3.24 sh -c \
  'go install github.com/securego/gosec/v2/cmd/gosec@v2.30.0 && gosec -no-fail -fmt json -out /tmp/g.json ./... ; grep -c "\"error\":" /tmp/g.json'
```

Saída esperada: `Files` maior que zero no resumo e `0` na contagem de erros.
