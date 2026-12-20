# 0039 — O CI do gitops aprova uma regra com PromQL quebrado

**Onde:** `solidarytech-gitops` (`.github/workflows/validate.yml`) · **Data:** 20/12/2026 · **Fase:** 5

## Sintoma

Ao preparar as regras de gravação do SLO ([ADR 0061](../decisoes/0061-regras-de-gravacao-a-mao-e-30-dias-pela-razao-das-somas.md)), troquei `rate` por `rat` de propósito, para ver se a validação pegava. O kubeconform, com os mesmos schemas do CI, aprovou:

```
Summary: 1 resource found in 1 file - Valid: 1, Invalid: 0, Errors: 0, Skipped: 0
```

## Investigação

O `promtool` 3.16.0, a ferramenta oficial do Prometheus, reprovou o mesmo arquivo:

```
group "slo-donation-service", rule 1, "donation:requisicoes:taxa_5m":
could not parse expression: 1:5: parse error: unknown function with name "rat"
```

## Causa

Para o schema do CRD, o campo `expr` é só um texto. O kubeconform confere a forma do objeto, e não o PromQL dentro dele. Uma regra quebrada passaria pelo PR, e o dashboard e os alertas ficariam sem dado.

## Solução

O `validate.yml` ganhou o passo **Test Prometheus rules** ([PR #20](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/20)). O `promtool test rules` executa as regras geradas pelo Helm sobre um dia simulado e compara com o resultado esperado, em `platform/observability/slo/tests/regras_test.yaml`. A versão do `promtool` sai do próprio chart, então é a mesma do Prometheus do cluster.

Testar a conta, e não só a sintaxe, pega também o PromQL válido e errado, como `4..` no lugar de `5..`.

**Lição:** o teste também precisa ser testado. A primeira versão usava tráfego constante e deixou passar uma janela de 6 h calculada com 5 min, porque as duas davam o mesmo número. Só ao injetar esse erro o furo apareceu, e o cenário com pico entrou por isso.

> **20/12/2026:** os alertas do Grafana ([ADR 0062](../decisoes/0062-sete-alertas-do-slo-no-grafana.md)) tinham o mesmo furo, porque vão num ConfigMap e são só texto para o kubeconform. Dois testes entraram: o `promtool` confere se cada alerta toca nos dias simulados certos, e um Grafana vazio confere se o arquivo carrega inteiro. O segundo importa porque o ambiente renasce todo dia: um arquivo inválido deixaria o Grafana sem alertas na manhã seguinte, sem aviso. Continua passando um tipo de comparação errado no molde, que o Grafana só acusa ao avaliar.

## Como verificar

No log do check `Validate manifests`, o passo `Test Prometheus rules` termina em `SUCCESS`. Trocando `rate(` por `rat(` ou `5..` por `4..` no template das regras, o `promtool test rules` sai com erro. As duas trocas, e mais oito, foram conferidas na máquina local com o `promtool` 3.16.0.
