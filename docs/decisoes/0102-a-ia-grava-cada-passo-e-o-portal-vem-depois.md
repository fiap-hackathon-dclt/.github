# 0102 — A IA grava cada passo no DynamoDB, e o portal vem depois

**Status:** aceita · **Domínio:** AIOps · Serviços · **Data:** 27/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 28/12, os 17 passos, a conclusão e o gasto da primeira análise com a IA foram lidos da tabela. O portal ainda não existe

## Contexto

O diagnóstico vai direto para o Slack. O serviço desliga depois de cada análise ([0100](0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md)) e, quando desliga, esquece tudo.

O usuário também imaginou um portal: acompanhar a IA investigando, tirar análises mensais de SLI e SLO e ver custos, numa aplicação open source ligada à AWS, ao cluster e à IA. É a ideia da [0067](0067-portal-de-finops-e-aiops-reutilizavel.md), maior.

## Decisão

**Uma tabela no DynamoDB é a memória do serviço.** Ela fica no `foundation`, que nunca é destruído, e serve para três coisas:

- **Não repetir:** saber se aquele alerta já foi analisado na última hora
- **Somar o gasto,** para o aviso de US$ 4 ([0101](0101-openai-com-o-modelo-luna.md))
- **Guardar os passos:** o que a IA consultou, o que achou, a conclusão e quanto custou

**Cada linha tem prazo, e o DynamoDB apaga sozinho:**

| O que | Prazo | Por quê |
|---|---|---|
| Passos | 30 dias | Têm trechos de log, os dados mais sensíveis. É o mesmo prazo do Thanos |
| Conclusão, com serviço, duração e custo | 1 ano | É pequena, e permite comparar um mês com outro |
| Controle de repetição | 2 dias | Depois disso não serve para nada |

**O portal vem em fatias:**

1. **Agora:** só gravar os passos
2. **Se sobrar tempo antes da entrega:** uma página de leitura, com a lista de investigações e o passo a passo de cada uma
3. **Depois da entrega:** o relatório mensal de SLO, os custos e a versão open source

## Por que assim

- **O Slack não serve como memória.** O webhook só envia: o serviço não lê o que já mandou
- **Uma gravação do tipo "só cria se não existir" evita a análise em dobro,** se o mesmo alerta chegar duas vezes ao mesmo tempo
- **Gravar agora não custa quase nada, e o portal nasce com histórico.** Ele vira uma tela sobre dados que já existem
- **O portal é outra peça.** Ele fica ligado para as pessoas acessarem, e a IA só acorda com um alerta

## Alternativas descartadas

**Começar sem banco.** O diagnóstico chegaria igual, mas o mesmo alerta seria analisado de novo, o gasto ficaria sem conta e os passos se perderiam.

**Um arquivo por investigação, no S3.** Não tem limite de tamanho. Mas listar por data ou serviço pediria um índice, e evitar a repetição pediria outro controle.

**O PostgreSQL que já temos.** Ele fica no `infra` e é apagado toda noite.

**O portal completo agora.** Faltam cerca de 28 dias para a entrega, e a falha provocada, o DR e parte do FinOps são obrigatórios. O portal não é, e pediria login, porque mostraria custos e recursos da conta.

## Consequências

- **O que fica gravado é só o trecho que serviu de evidência,** já mascarado, e não o log inteiro
- **Depois de 30 dias, sobra a conclusão sem o caminho.** Uma investigação que valha a pena guardar vira um desafio na documentação
- **A exclusão não é na hora.** A AWS diz que [costuma levar alguns dias](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html), e o serviço precisa ignorar o que já venceu
- **O módulo da nossa biblioteca já tem o prazo por linha.** Não precisa de versão nova

## O que esta decisão não resolve

- **Onde guardar os post-mortems,** em aberto na [0032](0032-copiloto-de-troubleshooting-com-ia.md)
- **O desenho das chaves da tabela**
- **O login, a tela e o lugar do portal**

## Onde aprofundar

- [*Condition expressions*](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html), no DynamoDB: a gravação que só acontece se a linha ainda não existir.
- [*Time to Live*](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html), no DynamoDB: como a exclusão automática funciona.
