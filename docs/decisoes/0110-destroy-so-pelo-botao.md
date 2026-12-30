# 0110 — O destroy só roda pelo botão

**Status:** aceita · **Domínio:** CI/CD · FinOps · **Data:** 29/12/2026 · **Fase:** 5 · **Validação:** validada em 29/12. O destroy pelo botão rodou das 12h42 às 13h05 (23 min), com todos os jobs verdes, e nenhum cluster sobrou

> Supera a [0033](0033-destroy-agendado-em-duas-tentativas.md) e a [0043](0043-destroy-agendado-so-de-madrugada.md) por inteiro, e a [0030](0030-esteira-de-iac-por-ciclo-de-vida.md) na parte do destroy agendado.

## Contexto

O destroy agendado era a rede de segurança de custo: às 01:23 e às 02:47, todo dia, para o caso de alguém esquecer o ambiente ligado. Como o GitHub entrega o agendado com horas de atraso ([desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md)), a 0043 pôs uma trava: fora do intervalo de 00:00 a 06:59, ele não derruba nada.

O histórico completo, de 04/12 até a manhã de 29/12, mostra o resultado:

| Medida | Valor |
|---|---|
| Agendados que chegaram | 51 |
| Chegaram entre 00:00 e 06:59 | **0** |
| Menor atraso | 5 h 14 min |
| Maior atraso | 20 h 05 min |
| Derrubou algo | 1, o primeiro de 04/12: antes da trava, com o ambiente em uso |

Ou seja, a rede nunca funcionou. Quem derrubou o ambiente à noite foi sempre o botão. E o agendado ainda atrapalhava: em 29/12, ele chegou às 9h42, no meio da subida da manhã, e entrou na fila atrás dela.

## Decisão

O `iac-destroy.yml` fica só com o disparo manual, digitando `DESTROY`. Saem os dois horários e a trava da madrugada. A ordem do destroy e a limpeza do fim não mudam.

## Alternativas descartadas

**Manter o agendado com a trava.** Não derruba nada na prática, e o README e o resumo da esteira continuariam prometendo uma proteção que não existe.

**Um agendador fora do GitHub**, como o EventBridge Scheduler. Chegaria na hora, mas o ambiente continuaria caindo sozinho, e a decisão foi não ter destroy automático.

## Consequências

- **Um ambiente esquecido fica ligado até alguém derrubar.** Custa cerca de US$ 0,54 por hora, ou US$ 13 por dia. A conta é do Cost Explorer: US$ 32,31 em 59,8 horas ligadas, de 24 a 28/12, sem os US$ 0,10 por dia que a conta gasta mesmo desligada. Os US$ 8,40 por dia da 0030 somavam só EKS, NAT, nós e bancos ([0029](0029-stage-infra.md))
- **Nada derruba o ambiente em uso sem uma pessoa pedir**
- Cada destroy na aba *Deployments* tem quem o disparou
- O histórico do Actions deixa de ter duas execuções vazias por dia

## O que esta decisão não resolve

- **Ninguém avisa que o ambiente ficou ligado.** A [0119](0119-aviso-diario-do-credito-da-aws-no-slack.md) passou a cobrir isso: o aviso do crédito diz, às 9h, 15h e 18h, se há cluster no ar, sem derrubar nada

  > 30/12/2026 — o aviso passa a sair só às 8h (nota na [0119](0119-aviso-diario-do-credito-da-aws-no-slack.md)). Um ambiente esquecido à noite só aparece na manhã seguinte. Desligar no fim do dia volta a depender só de quem está usando.

## Onde aprofundar

O [desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md) e a seção "Esteira" do [README do `solidarytech-iac`](https://github.com/fiap-hackathon-dclt/solidarytech-iac#esteira).
