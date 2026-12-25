# 0070 — O stage `datadog` é aplicado pelo `IaC — Apply` e pelo `IaC — Observability`

**Status:** aceita, exceto na checagem do cluster, superada pela [0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md) · **Domínio:** CI/CD · IaC · Observabilidade · **Data:** 24/12/2026 · **Fase:** 5 · **Validação:** parcial em 24/12. O merge do [PR #29](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/29) disparou as duas esteiras: o `IaC — Observability` criou o monitor, e o `IaC — Apply` chegou ao stage 45 s depois e terminou com `No changes`. O [destroy de 24/12](https://github.com/fiap-hackathon-dclt/solidarytech-iac/actions/runs/51695065977) derrubou o `datadog` primeiro, em 27 s, antes do `addons` e do `infra`. Falta: as duas disputando a fila e uma troca de conta com o ambiente desligado

> Concilia a O6d da [0044](0044-conta-do-datadog-trocavel.md) com a D1 da [0065](0065-stage-datadog-e-monitor-de-queda-total.md), que diziam coisas diferentes.

> **24/12/2026, superada em parte pela [0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md).**
> - **O que caiu:** o cuidado 2. O `IaC — Observability` aplica o stage sem checar se o cluster existe, porque um monitor que nunca recebeu dados não avisa.
> - **O que continua valendo:** as duas esteiras, a fila comum e a troca da conta com o ambiente desligado.

## Contexto

O stage `datadog` precisa ser aplicado em três situações: quando o ambiente sobe, quando um monitor muda no código e quando a conta do Datadog troca.

A 0044 mandava tudo para o `IaC — Observability`. A 0065 pôs um job no `IaC — Apply` e mais "uma esteira própria", sem dizer qual.

O ToggleMaster aplica o stage por duas esteiras, o `iac-apply.yml` e o `datadog-apply.yml`. As execuções de lá, de 15/10 a 16/11, mostram:

- **27 de 30** execuções do job `datadog` no `iac-apply.yml` com sucesso, e **9 de 11** no `datadog-apply.yml`;
- um apply só do `datadog` leva 16 s (mediana); a cadeia inteira, sem mudança na infra, leva cerca de 90 s;
- em 16/10, as duas esteiras rodaram juntas e uma falhou no lock do state;
- em 29/10, um apply com a conta recém-trocada deu erro 500, porque o state ainda apontava para a conta velha.

## Decisão

| Esteira | Quando aplica o `datadog` |
|---|---|
| `IaC — Apply` | Toda vez que o ambiente sobe, num job depois do `addons` |
| `IaC — Observability` | Mudança em `datadog/**` ou botão, num job depois do `secrets` |

Com três cuidados:

1. **Uma fila comum.** O job `datadog` usa o mesmo grupo de `concurrency` nas duas esteiras
2. **O `IaC — Observability` só aplica se o cluster existir,** com a checagem que o `IaC — Destroy` já faz. Sem cluster, ele grava as keys, e o próximo Apply cria os monitores
3. **A conta é trocada com o ambiente desligado,** quando o destroy já esvaziou o state do `datadog`

## Alternativas descartadas

**Só no `IaC — Apply`.** É a mais simples e não tem risco de colisão. Mas mudar um alerta rodaria a cadeia toda, e, com o ambiente desligado, subiria o cluster. No ToggleMaster isso não chegou a pesar: as 9 mudanças só de Datadog foram feitas com o ambiente ligado.

**Só numa esteira separada, como na 0044.** Pede um segundo botão a cada subida. Esquecê-lo deixa o ambiente sem o alerta de queda total.

**O Apply e uma esteira nova, como no ToggleMaster.** Funciona, mas é mais um workflow, e trocar a conta pediria dois botões: um para gravar as keys e outro para criar os monitores.

## Consequências

- **Nenhum workflow novo.** A chamada do job `datadog` se repete nas duas esteiras
- **Mudar um monitor também roda o job `secrets`,** que regrava os segredos com o mesmo valor. As duas execuções dele até hoje levaram 18 s
- **Uma key inválida para o `IaC — Observability` antes dos monitores,** porque o job `secrets` testa as duas
- **A checagem do cluster é nossa.** No ToggleMaster ela não fazia falta: os monitores ignoravam a falta de dados. O de queda total alarma justamente por ela

## O que esta decisão não resolve

- **Uma falha do `datadog` no destroy não pode segurar a AWS.** Em 08/11, no ToggleMaster, o `pagerduty` falhou e o `infra` foi pulado, mesmo com o `addons` concluído. O encaixe no nosso `iac-destroy.yml` precisa de condição explícita em cada job
- **Um destroy com a key já vencida** não esvazia o state do `datadog`. Aí o arquivo do state precisa ser limpo à mão, como o ToggleMaster [documentou](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/observabilidade/README.md)

## Onde aprofundar

- As ADRs [0024](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0024-encaixe-do-stage-datadog-na-esteira.md) e [0027](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0027-ciclo-de-vida-do-stage-datadog.md) do ToggleMaster.
- O [PR #31](https://github.com/fiap-tech-challenge-devops/togglemaster-iac/pull/31) do `togglemaster-iac`, que pôs as duas esteiras na mesma fila.
