# 0006 — A `trivy-action` herda a configuração de uma chamada para a outra no mesmo job

**Onde:** `reusable-workflows`, `go-ci` e `python-ci` · **Data:** 28/11/2026 · **Fase:** 5

## Sintoma

A esteira precisava rodar o Trivy duas vezes no mesmo job: uma para gerar o relatório JSON ([ADR 0022](../decisoes/0022-relatorios-antes-dos-gates-e-produto-por-servico.md)) e outra para o gate, com tabela no log. Com a `aquasecurity/trivy-action@v0.36.0` nas duas chamadas, a configuração da primeira vazaria para a segunda.

## Investigação

O `action.yaml` da `v0.36.0` não passa os inputs direto para o Trivy. Ele os grava num arquivo:

```bash
set_env_var_if_provided() {
  ...
  if [ -n "$input_value" ] && [ "$input_value" != "$default_value" ]; then
    printf 'export %s=%q\n' "$var_name" "$input_value" >> trivy_envs.txt
  fi
}
```

Dois detalhes se somam:

- **O arquivo `trivy_envs.txt` fica no diretório de trabalho** e é acrescentado (`>>`) a cada chamada
- **Um input igual ao padrão não é gravado.** O gate usa `format: table`, que é o padrão, então não grava nada que desfaça o `TRIVY_FORMAT=json` e o `TRIVY_OUTPUT` da chamada do relatório

Resultado: o gate rodaria com o formato e a saída do relatório. A tabela sumiria do log e iria para o arquivo JSON.

## Causa

A action trata a configuração como estado acumulado em arquivo, e o "não gravar o padrão" impede uma chamada de sobrescrever a anterior quando volta ao padrão.

## Solução

O Trivy passou a ser instalado pela `aquasecurity/setup-trivy@v0.3.1`, que só instala o binário, e chamado pela linha de comando, com cada execução declarando tudo o que usa:

```yaml
- run: trivy fs --format json --output "$REPORTS_DIR/trivy-fs.json" --exit-code 0 "$DIR"
- run: trivy fs --severity CRITICAL --exit-code 1 "$DIR"
```

A versão ficou fixa em `v0.76.2` ([ADR 0021](../decisoes/0021-workflows-reutilizaveis-v1.md)).

## Como verificar

No log de qualquer CI de serviço, o passo `Gate - Trivy fs CRITICAL` mostra a tabela de vulnerabilidades (ou a ausência delas) no próprio log, e não um JSON.
