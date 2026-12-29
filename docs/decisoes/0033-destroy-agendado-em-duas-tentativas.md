# 0033 — O destroy agendado fora do minuto cheio, em duas tentativas

**Status:** superada por [0110](0110-destroy-so-pelo-botao.md) · **Domínio:** CI/CD · FinOps · **Data:** 03/12/2026 · **Fase:** 5 · **Validação:** falhou em 04/12: nenhuma das duas tentativas disparou, e a causa provável do minuto cheio foi desmentida ([desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md))

> **29/12/2026, superada pela [0110](0110-destroy-so-pelo-botao.md).** O destroy agendado saiu: dos 51 disparos que chegaram, nenhum veio na hora marcada. O menor atraso foi de 5 h 14 min.

## Contexto

A [0030](0030-esteira-de-iac-por-ciclo-de-vida.md) agendou o destroy para as 04:00 UTC (01:00 em Brasília), com a previsão "um esquecimento custa no máximo até a 01:00". Na primeira madrugada, a de 03/12, o agendamento não disparou: não apareceu execução nenhuma, nem como falha ([desafio 0018](../desafios/0018-destroy-agendado-nao-rodou.md)). O status do GitHub não registra incidente nesse horário.

A previsão falhou porque supunha que o `schedule` do GitHub sempre dispara. A documentação diz que não: o início de cada hora é o pico de carga, e nele uma execução agendada pode atrasar ou ser descartada. O `0 4` caía exatamente no minuto cheio.

Não houve custo, porque o ambiente já tinha sido derrubado à mão.

## Decisão

| | Antes ([0030](0030-esteira-de-iac-por-ciclo-de-vida.md)) | Agora |
|---|---|---|
| Agendamento | `0 4 * * *` (01:00) | `23 4 * * *` (01:23) e `47 5 * * *` (02:47) |

- **Fora do minuto cheio**, como a documentação recomenda.
- **Uma segunda tentativa**, 1 h 24 min depois. O último destroy levou 13 min e 35 s, e o grupo de concorrência `iac-infra`, sem cancelamento, faz a segunda esperar se a primeira ainda estiver rodando.
- **Com o ambiente já derrubado, a segunda tentativa não faz nada:** o job do cluster confirma que ele não existe, a `addons` é pulada e a `infra` não tem o que destruir. O repositório é público, e os minutos do Actions não são cobrados.

## Alternativas descartadas

**Só o minuto quebrado.** Diminui a chance de descarte, mas não a zera, e um descarte deixa o ambiente ligado o dia seguinte inteiro.

**Um alarme fora do GitHub** (AWS Budgets, ou EventBridge Scheduler com uma Lambda). Não depende do GitHub, mas é uma peça nova para manter. Fica para depois, se as duas tentativas falharem.

**Manter o horário e conferir toda manhã.** A rede de segurança passaria a depender de alguém lembrar.

## Consequências

- **Um esquecimento custa até a 01:23**, ou até as 02:47 se a primeira tentativa for descartada
- **Quem subir o ambiente entre as duas tentativas o vê cair de novo** às 02:47
- **O histórico do Actions mostra duas execuções por noite**, e a segunda quase sempre sem nada a fazer

## O que esta decisão não resolve

- **As duas tentativas podem ser descartadas na mesma noite**, e o GitHub não avisa quando um agendado não dispara
- **O GitHub desliga workflows agendados** em repositórios públicos depois de 60 dias sem atividade, como já registrado na 0030

## Onde aprofundar

O [desafio 0018](../desafios/0018-destroy-agendado-nao-rodou.md) e a [documentação do evento `schedule`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).
