# 0011 — O Trivy do `terraform-plan` pula as regras mais novas sem reprovar

**Onde:** `reusable-workflows`, `terraform-plan` · **Data:** 01/12/2026 · **Fase:** 5

## Sintoma

No primeiro plan do `solidarytech-iac` ([PR #2](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/2)), o job `Security` passou pelo Trivy sem achados. No meio do log, porém:

```
WARN [rego] Module will be skipped as current version of Trivy is older than minimum trivy version required - please update Trivy to use this module
     file_path=".../policies/cloud/policies/aws/cloudfront/enable_logging.rego" minimum_trivy_version="0.72.0"
- Version 0.77.0 of Trivy is now available, current version is 0.70.0
```

## Investigação

O `terraform-plan` chama a `aquasecurity/trivy-action@v0.36.0` sem o input `version`. O padrão desse input, no `action.yaml` da tag, é `v0.70.0`.

O Trivy baixa o pacote de regras mais recente a cada execução. As regras que exigem um Trivy mais novo que o instalado são puladas com um `WARN`, e o scan termina com código 0.

Neste run, foi **uma regra pulada**: logging da CloudFront, que exige a 0.72.0. Nenhum recurso do repositório usa CloudFront, então o resultado não mudaria.

No `go-ci` e no `python-ci`, o Trivy já está fixo na `v0.76.2`, instalado pela `setup-trivy` ([desafio 0006](0006-trivy-action-herda-configuracao.md)). O `terraform-plan` veio do ToggleMaster e não passou por essa troca.

## Causa

A versão do binário é a da action, e a das regras é a mais nova. Quanto mais as duas se afastam, mais regras o scan pula sem reprovar. É o mesmo tipo de falso negativo silencioso do [desafio 0005](0005-gosec-aprova-sem-analisar.md).

## Solução

O `terraform-plan` passou a instalar o Trivy pela `aquasecurity/setup-trivy@v0.3.1` e a chamá-lo pela linha de comando, como o `go-ci` e o `python-ci`, com a versão na variável `TRIVY_VERSION`:

```yaml
- uses: aquasecurity/setup-trivy@v0.3.1
  with:
    version: ${{ env.TRIVY_VERSION }}   # v0.76.2
- run: trivy config --config "$TRIVY_CONFIG" --exit-code 1 .
```

Fixar a versão no input `version` da action também resolveria. A linha de comando ganhou por dois motivos:
- **um jeito só de atualizar o Trivy** em todas as esteiras;
- **uma segunda chamada no mesmo job**, para um relatório de IaC, não cai na armadilha do [desafio 0006](0006-trivy-action-herda-configuracao.md).

Medido no mesmo commit do `solidarytech-iac`: com a 0.70.0, 1 regra pulada e 0 achados; com a 0.76.2, 0 regras puladas e 0 achados.

## Como verificar

No log do job `Security`, o número de linhas `Module will be skipped` deve ser zero, e a versão impressa pelo Trivy deve ser a fixada na esteira.
