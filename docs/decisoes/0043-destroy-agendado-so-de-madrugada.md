# 0043 — O destroy agendado só derruba de madrugada

**Status:** superada por [0110](0110-destroy-so-pelo-botao.md) · **Domínio:** CI/CD · FinOps · **Data:** 04/12/2026 · **Fase:** 5 · **Validação:** parcial em 07/12. Os 4 agendados de 05 e 06/12 chegaram às 10h e às 11h em Brasília, com cerca de 9 horas de atraso. Todos terminaram verdes, com o aviso "fora da madrugada: o ambiente fica de pé", e o job `cluster`, a `addons` e a `infra` foram pulados. Falta: um agendado chegando dentro da janela e seguindo para o destroy

> **29/12/2026, superada pela [0110](0110-destroy-so-pelo-botao.md).** A trava fez o papel dela: depois de 04/12, nenhum agendado atrasado derrubou o ambiente. Mas nenhum chegou dentro da janela, então o agendado também nunca protegeu o custo, e saiu.

## Contexto

O destroy agendado é a rede de segurança de custo do ambiente: às 01:23 e às 02:47 em Brasília, fora do minuto cheio e em duas tentativas ([0033](0033-destroy-agendado-em-duas-tentativas.md)).

Em 04/12, os dois agendados chegaram com 8 a 9 horas de atraso, às 10:54 e às 11:06 em Brasília, e o primeiro derrubou o ambiente no meio do dia de trabalho, com ele em uso ([desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md)). Os agendados de 03/12 nunca chegaram. O ToggleMaster também tem agendados com horas de atraso.

Uma rede de segurança que chega de dia deixa de proteger o custo e passa a destruir trabalho.

## Decisão

O job `guard` do destroy confere a hora quando o disparo é agendado:

- **Entre 00:00 e 06:59 em Brasília, segue**, sem confirmação, como antes
- **Fora disso, termina com sucesso e um aviso** ("o agendado chegou às Xh, fora da madrugada"), e nada é destruído: o job `cluster` é pulado, e a `addons` e a `infra` dependem dele
- **A hora vem do fuso nomeado** (`TZ=America/Sao_Paulo`), e não de 3 horas subtraídas à mão: continua certa se o horário de verão voltar. A imagem `ubuntu-latest` traz o `tzdata`
- O destroy manual não muda: exige `DESTROY`, a qualquer hora

## Alternativas descartadas

**Tirar o agendamento e contar só com o destroy manual.** Sem risco durante o dia, mas também sem rede de segurança quando alguém esquece.

**Deixar como estava.** O atraso de 04/12 pode se repetir em qualquer dia.

## Consequências

- Um agendado atrasado até cerca de 4 horas ainda derruba o ambiente, porque os horários são 01:23 e 02:47
- Um agendado que chega de dia aparece como execução verde com um aviso, sem derrubar nada
- **A rede de segurança continua furada:** se o GitHub não entrega o agendado, ou entrega fora da janela, o ambiente fica ligado. O destroy manual ao fim do dia continua necessário

## O que esta decisão não resolve

- A causa dos agendados atrasados ou perdidos neste repositório (desafio 0021)
- Uma rede de segurança que não dependa do agendador do GitHub

## Onde aprofundar

O [desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md) e a [0033](0033-destroy-agendado-em-duas-tentativas.md).
