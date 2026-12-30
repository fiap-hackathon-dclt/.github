# 0119 — O saldo do crédito da AWS no Slack, três vezes por dia

**Status:** aceita · **Domínio:** FinOps · IaC · **Data:** 30/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. Às 14h10, rodou à mão na AWS, e a mensagem chegou ao `#custo`. Às 15h, rodou sozinha, em 2,3 s e sem erro, e a mensagem chegou de novo. Falta ver o aviso com o ambiente destruído e o que chama o canal, abaixo de US$ 20

> **30/12/2026 — o aviso passa a sair uma vez por dia, às 8h de Brasília** ([iac#61](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/61)). A mudança espera o merge, e falta ver a primeira mensagem das 8h.
>
> **O que caiu:** os horários das 9h, 15h e 18h, por decisão do usuário. O dado de custo da AWS leva cerca de um dia para atualizar (a documentação promete [ao menos uma vez a cada 24 horas](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)), e três avisos no dia repetem o mesmo número. Em 30/12, as mensagens das 14h11, das 15h e das 18h trouxeram os mesmos valores. Às 18h11, com o ambiente ligado desde as 9h, a AWS ainda mostrava só US$ 0,06 de gasto no dia.
>
> **O que se perde:** o lembrete do fim do dia para rodar o Destroy, e o usuário aceitou ficar sem ele. Um ambiente esquecido às 18h só aparece às 8h do dia seguinte, depois de gastar cerca de US$ 7,50. Como a mensagem agora sai de manhã, a frase mudou de "Terminou por hoje?" para "Se ninguém está usando, rode o Destroy".
>
> **O que continua:** a Lambda, o canal, o conteúdo da mensagem e o limite de US$ 20. As consultas de gasto caem de cerca de US$ 0,90 para US$ 0,30 por mês, e o sinal de que algo quebrou passa a ser a mensagem das 8h não chegar.

## Contexto

O crédito da AWS paga o ambiente, e o que passa dele vai para o cartão do usuário. Ele percebeu que o saldo não baixava na tela e quis uma forma de acompanhar.

O saldo parecia parado porque a coluna da página de créditos [só muda no fim do ciclo de cobrança](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/credits-view-balance.html). O crédito estava sendo gasto o tempo todo, e a queda apareceria de uma vez, na virada do mês.

| Medida, de 24 a 29/12 | Valor |
|---|---|
| Dia com o ambiente ligado | US$ 6,59, em média |
| Dia com o ambiente destruído | ~US$ 0,10 |
| Dia inteiro esquecido ligado ([0110](0110-destroy-so-pelo-botao.md)) | ~US$ 13 |

O único aviso que existia era um orçamento da AWS que só dispara depois que o crédito acaba.

## Decisão

**Uma Lambda escreve no canal `#custo` do Slack às 9h, às 15h e às 18h,** no horário de Brasília. Os horários e o canal são escolha do usuário. A mensagem traz:

- o saldo real do crédito;
- o gasto de ontem, a média por dia ligado e quantos dias assim ainda cabem no saldo;
- se há cluster no ar, com o link do Destroy.

**Abaixo de US$ 20, a mensagem notifica o canal inteiro.** A folga é de propósito: o saldo não inclui o gasto do dia, e um dia esquecido custa US$ 13.

Ela fica na stage `foundation`, que nunca é destruída: avisa também com o ambiente desligado.

## Por que assim

- **O saldo vem da mesma conta que a AWS faz.** A consulta `GetAccountPlanState` já desconta o mês corrente. Conferido em 30/12: o uso desde junho (US$ 156,44) mais o saldo (US$ 43,56) fecha em US$ 200, sem sobra
- **Uma consulta que falha também vira mensagem.** Calada, ela pareceria que está tudo bem. Cada consulta desiste em poucos segundos e falha sozinha: o saldo sai mesmo quando o gasto não vem
- **O horário não depende do GitHub.** Dos 51 agendados que chegaram, nenhum veio na hora ([0110](0110-destroy-so-pelo-botao.md)). O EventBridge Scheduler promete precisão de 1 minuto

## Alternativas descartadas

**Um orçamento do AWS Budgets, com e-mail aos 50%, 75% e 90%.** Não tem código, mas só fala nas marcas, e [atualiza a cada 8 a 12 horas](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html). Não serve para acompanhar.

**Um passo nas esteiras de apply e destroy.** Fica calado quando alguém esquece o ambiente ligado, que é o pior caso.

**Desligar o ambiente quando o crédito está no fim.** Contraria a [0110](0110-destroy-so-pelo-botao.md): nada derruba o ambiente sozinho.

## Consequências

- **Custa cerca de US$ 0,90 por mês.** Cada consulta de gasto custa [US$ 0,01](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/), três vezes por dia
- **As três mensagens do dia trazem quase o mesmo saldo.** A AWS leva até um dia para somar o gasto. O que muda é se há cluster no ar
- **Depois das 18h, ninguém avisa até as 9h.** Um ambiente esquecido nesse intervalo custa ~US$ 8
- **Um segredo a mais para digitar:** no Slack, cada endereço de envio serve a um canal só. Entra pelo GitHub, como os outros ([0040](0040-segredo-digitado-entra-pelo-github.md))
- **O Checkov ganha 8 exceções, só nestes recursos,** com o motivo ao lado de cada uma

## O que esta decisão não resolve

- **Não impede a cobrança.** Acabado o crédito, a AWS cobra do cartão, e só o Destroy segura o gasto
- **Se o Slack recusar a mensagem ou o endereço for apagado, ninguém é avisado.** O sinal é a mensagem das 9h não chegar
- **"Nenhum cluster no ar" não quer dizer custo zero.** Só o cluster é consultado, e um destroy pela metade pode deixar o banco e a rede de pé
- **A validade do crédito** não aparece na mensagem. Ela está na página de créditos do console
- **O código não tem teste na esteira,** que neste repositório só valida Terraform

## Onde aprofundar

- [*GetAccountPlanState*](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_freetier_GetAccountPlanState.html): a consulta do saldo e os outros campos que ela traz.
- [*Schedule types on EventBridge Scheduler*](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html): o formato do `cron` e o fuso horário.
- [*Defining Lambda function permissions with an execution role*](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html): como a Lambda recebe só as permissões de que precisa.
