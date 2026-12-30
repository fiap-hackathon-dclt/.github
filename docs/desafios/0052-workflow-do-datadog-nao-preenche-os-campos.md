# 0052 — O workflow do Datadog mandou os nomes dos campos no lugar dos valores

**Onde:** stage `datadog`, em `aiops.tf` ([ADR 0104](../decisoes/0104-datadog-acorda-a-ia-por-um-workflow.md)) · **Data:** 28/12/2026 · **Fase:** 5

## Sintoma

No primeiro teste do workflow, às 8h10, o caminho inteiro funcionou: o alerta saiu do Datadog, passou pela fila e a análise da IA chegou ao Slack. Mas o título veio assim:

```
Diagnóstico: {{ Source.monitor.name }} · {{ Trigger.severidade }} · desde 08h10
```

O horário estava certo. O nome do alerta, a severidade e o serviço, não. A própria IA percebeu: "o alerta chegou com nome, severidade e serviço como textos de template não renderizados".

O defeito é maior do que parece. O `aiops-service` usa o nome do alerta para não analisar o mesmo duas vezes em 1 h. Com todos chegando com o mesmo nome, o segundo alerta grave do Datadog dentro de uma hora seria ignorado.

## Investigação

A execução do workflow no Datadog guarda o que o passo recebeu e o que ele mandou:

| Campo | Como estava escrito | O que o workflow tinha | O que foi enviado |
|---|---|---|---|
| `alerta` | `{{ Trigger.alerta }}` | `erros/donation-service` | `{{ Trigger.alerta }}` |
| `severidade` | `{{ Trigger.severidade }}` | `SEV1` | `{{ Trigger.severidade }}` |
| `inicio` | `${ new Date().toISOString() }` | — | `2026-12-28T11:10:42.204Z` |

O monitor passou os valores certos. Quem não os preencheu foi o passo que monta a mensagem.

**O validador de workflows do Datadog não acusou nada.** Ele confere só a estrutura: aprovou até uma expressão quebrada de propósito.

## Causa

O Datadog tem duas formas de preencher um campo: `{{ }}`, para um valor, e `${ }`, para uma expressão em JavaScript. A mensagem usava as duas no mesmo texto, e só o `${ }` foi preenchido. A documentação descreve cada uma, mas não diz que elas não se misturam. A prova veio às 8h22 do mesmo dia: com a mensagem só em `${ }`, os seis campos chegaram preenchidos.

## Solução

Usar só o `${ }` na mensagem inteira ([PR #46](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/46)):

```hcl
alerta     = "$${ Trigger.alerta }"
severidade = "$${ Trigger.severidade }"
inicio     = "$${ new Date().toISOString() }"
```

> 30/12/2026 — o `inicio` mudou e agora leva a hora do aviso ([PR #60](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/60)). A regra de usar só `${ }` continua valendo.

O `$` dobrado é do Terraform: sem ele, o Terraform tentaria preencher o campo por conta própria.

## Como verificar

No Datadog, abra o monitor de taxa de erro do `donation-service`, clique em *Test Notifications* e mande um *Alert*. A análise no `#alertas` traz o nome do monitor e a severidade no título. O teste também abre um incidente no PagerDuty.
