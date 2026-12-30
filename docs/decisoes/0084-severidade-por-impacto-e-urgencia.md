# 0084 — Quatro níveis de severidade, pelo impacto e pela urgência

**Status:** aceita, exceto em quando o E3 toca, superada pela [0085](0085-um-incidente-por-falha.md), e em por onde o SEV3 avisa, superada pela [0094](0094-pagerduty-recebe-so-o-que-toca.md) · **Domínio:** ITSM · SRE · **Data:** 25/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 30/12, na falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)), o erro do `donation-service` abriu como SEV2 ao passar de 5% e virou SEV1 ao passar de 10%. Os outros níveis ainda não apareceram numa falha

> Responde a severidade, em aberto desde a [0060](0060-o-alerta-nasce-onde-o-dado-mora.md). Muda em parte a [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md): nem todo crítico toca de madrugada, e nem todo aviso só informa.

> **25/12/2026, superada em parte pela [0085](0085-um-incidente-por-falha.md).**
> - **O que caiu:** as falhas no processamento (E3) tocarem sempre que ficam críticas. Elas só tocam se o `ngo-service` não deu erro, por um monitor que herda o SEV2.
> - **O que continua valendo:** a matriz, os prazos e o nível de cada alerta. A sonda vira duas, as duas SEV1, e as situações passam de 32 a 33.

> **26/12/2026, superada em parte também pela [0094](0094-pagerduty-recebe-so-o-que-toca.md).**
> - **O que caiu:** o SEV3 passar pelo PagerDuty (G2 e G4). Ele avisa uma vez, só no Slack.
> - **O que continua valendo:** o nível de cada alerta, os prazos, e SEV1 e SEV2 tocarem até alguém assumir.

## Contexto

São 3h da manhã, e o cadastro de voluntários começa a dar erro. Em outra noite, são as doações. Pela 0080, os dois tocam igual, porque os dois são críticos. Só que uma doação recusada não volta, e o cadastro pode esperar a manhã.

O nível de um alerta decide três coisas: quem acorda, em quanto tempo o serviço precisa voltar e se haverá post-mortem. O usuário pediu uma tabela por alerta, num bom padrão de mercado.

São 20 alertas e 32 situações, porque 12 deles têm aviso e crítico.

## Decisão

| # | Decisão |
|---|---|
| **G1** | **Cada situação ganha um nível, de SEV1 a SEV4,** pela matriz de impacto e urgência do ITIL |
| **G2** | **SEV1 e SEV2 tocam até alguém assumir. SEV3 avisa uma vez e espera a manhã. SEV4 é só uma mensagem no Slack** |
| **G3** | **Na dúvida, vale o nível mais grave** |
| **G4** | **A 0080 muda em dois pontos:** 7 críticos deixam de tocar de madrugada, e 2 avisos passam a ir para o PagerDuty |

### As duas perguntas

- **Impacto: quem sente?**
  - Alto: 10% ou mais das doações falham, ou estamos sem enxergar
  - Médio: menos de 10% falham, doar fica lento, ou outra parte do site falha ou atrasa
  - Baixo: quase ninguém percebe
- **Urgência: esperar piora?**
  - Alta: o estrago cresce e não se desfaz sozinho
  - Média: acaba junto com a falha
  - Baixa: ninguém precisa agir agora

| | Urgência alta | Média | Baixa |
|---|---|---|---|
| **Impacto alto** | SEV1 | SEV2 | SEV3 |
| **Impacto médio** | SEV2 | SEV3 | SEV4 |
| **Impacto baixo** | SEV3 | SEV4 | SEV4 |

### O que cada nível exige

| Nível | De madrugada | Assumir em | Serviço de volta em | Depois |
|---|---|---|---|---|
| **SEV1** | Toca até alguém assumir | 5 min | 15 min | Post-mortem em 3 dias |
| **SEV2** | Toca até alguém assumir | 15 min | 1 h | Post-mortem em 5 dias úteis |
| **SEV3** | Avisa uma vez | manhã seguinte | 2 dias | Registro do problema |
| **SEV4** | Só mensagem no Slack | não se aplica | não se aplica | Revisão semanal |

### O nível de cada alerta

As siglas são as da [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md).

| Nível | Situação | Impacto × urgência | Por quê |
|---|---|---|---|
| **SEV1** | Sonda: não dá para doar | alto × alta | A doação falha do lado de fora |
| **SEV1** | Queda total | alto × alta | Ou caiu tudo, ou estamos sem enxergar |
| **SEV1** | E1, erro no `donation-service`, crítico | alto × alta | Com 10% de erro, o budget do mês acaba em 3 h |
| **SEV2** | E1, erro no `donation-service`, **aviso** | médio × alta | São doações recusadas, que não voltam |
| **SEV2** | L1, latência no `donation-service`, crítico | médio × alta | As consultas ao banco não têm tempo limite: os pedidos se acumulam e podem virar queda |
| **SEV2** | E1, erro no `ngo-service`, crítico | médio × alta | A lista de ONGs falha, e doações da fila podem ir para a DLQ |
| **SEV2** | E2, falha no envio à fila, crítico | médio × alta | A doação é salva, mas nunca entra nos totais |
| **SEV2** | E3, falha no processamento, crítico | médio × alta | Após 5 tentativas, a doação vai para a DLQ e só volta à mão |
| **SEV3** | E2, falha no envio à fila, **aviso** | baixo × alta | O mesmo estrago, em poucas doações |
| **SEV3** | T1, doações não processadas, crítico | médio × média | Os totais atrasam, mas a fila guarda por 4 dias |
| **SEV3** | L2, latência do processamento, crítico | médio × média | Os totais atrasam. Se virar falha, o E3 dispara, e é SEV2 |
| **SEV3** | E1, erro no `volunteer-service` ou no `analytics-service`, crítico | médio × média | A pessoa pode tentar de novo depois |
| **SEV3** | L1, latência no `ngo-service`, no `volunteer-service` ou no `analytics-service`, crítico | médio × média | Funciona, devagar |
| **SEV4** | Os outros 10 avisos | baixo × média ou baixa | Ainda não pedem ação |
| **SEV4** | Os 6 alertas de SLO | não se aplica | Medem o acumulado do mês |

## De onde vêm os prazos

- **15 min no SEV1:** a meta de 99,9% em ~300 h por mês permite 18 min de queda total. O alerta leva cerca de 3 para disparar, e sobram 15
- **1 h no SEV2:** com tudo lento, uma hora gasta um terço do budget de latência do mês. Com o envio à fila quebrado, são ~530 doações fora dos totais, no tráfego de 25/12
- **2 dias no SEV3:** metade do tempo que a fila guarda uma doação
- **Post-mortem:** os prazos são do [guia do PagerDuty](https://response.pagerduty.com/after/post_mortem_process/). O Google pede um quando o incidente gasta [mais de 20% do budget](https://sre.google/workbook/error-budget-policy/). Aqui, isso dá 3 min 36 s de queda total, quase o tempo de o alerta disparar
- **5 e 15 min para assumir:** um ponto de partida, sem fonte

## Alternativas descartadas

**Os 14 críticos tocam na hora, e o nível só define prazo e post-mortem.** É a 0080 como estava. Acordaria alguém porque a lista de voluntários ficou lenta.

**Os 2 avisos continuam só no Slack.** Tocaria menos. Mas uma noite de 8 h com 5% de erro recusaria ~210 doações e gastaria 1,3 vez o budget do mês, sem acordar ninguém.

**Dois níveis, pelo serviço.** Foi a primeira proposta: o `donation-service`, a sonda e a queda total num nível, e o resto no outro. É mais simples, mas trata igual uma doação que vai para a DLQ e um cadastro lento.

**Cinco níveis, como no guia do PagerDuty.** O quinto é o defeito que não atrapalha o uso, e nenhum dos 20 alertas cairia nele. Um nível só se justifica se mudar o que a pessoa faz.

**Severidade e prioridade separadas.** O ITIL chama o resultado da matriz de prioridade, e o mundo SRE usa severidade. Com uma pessoa de plantão, as duas diriam a mesma coisa.

## Consequências

- **O teste com três casos de 24/12 acertou dois.** A lista de voluntários deu erro por 5 min, com pico de 92% ([desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md)): seria SEV3, e ela voltou sozinha. O `GET /donations` ficou lento ao longo do dia ([desafio 0032](../desafios/0032-get-donations-sem-paginacao.md)): seria SEV4, e a correção era no código, com calma. O terceiro é o alarme falso da sonda, mais abaixo
- **Alerta novo já nasce com nível.** Bastam as duas perguntas
- **Abaixo de 5% de erro, continua valendo a 0080:** um erro pequeno e constante só aparece para quem lê o Slack

## O que esta decisão não resolve

- **O alarme falso da sonda na subida do ambiente** ([0062](0062-sete-alertas-do-slo-no-grafana.md)). Com esta tabela, ele seria um SEV1. Precisa ser tratado antes de ligar as notificações

  > 26/12/2026 — respondido pela [0086](0086-carencia-na-sonda-e-nao-existe-mais-curto-no-dns.md): 10 min de carência na sonda do caminho, e o "não existe" do DNS em 1 min.

- **Um serviço sem nenhum pod fica verde.** Sem pod não há traces, e o E1 conta zero. O `volunteer-service` morto não dispara nada, e o `ngo-service` morto só dispara o E3. Os monitores de pods, etapa 2 da [0073](0073-golden-signals-no-datadog.md), cobririam isso
- **A queda do cluster inteiro.** Só a detecção leva 10 min, e os 15 do SEV1 não cabem no budget
- **O SEV3 no nosso ambiente.** O destroy da noite apaga o banco e a fila, então aqui ele se resolve no mesmo dia. A tabela vale para uma operação 24 horas
- **Como o nível chega ao PagerDuty.** O monitor do Datadog tem um campo de prioridade, e uma regra do PagerDuty pode ler esse campo. Pela documentação, cabe no plano gratuito, e falta testar. Esse plano tem uma política de escalonamento só, então a ferramenta não separa os 5 dos 15 min

  > 26/12/2026 — respondido pela [0094](0094-pagerduty-recebe-so-o-que-toca.md): o nível vai escrito na mensagem, sem regra no PagerDuty. Só SEV1 e SEV2 abrem incidente, e os dois tocam a cada 5 min.

- **Quem é comunicado em cada nível, e o formato do post-mortem:** frente de ITSM

  > 26/12/2026 — a diretoria não recebe aviso: quem fala com ela é o Incident Manager ([0090](0090-dashboard-de-negocio-no-grafana.md)). O formato do post-mortem fica para depois do AIOps ([0032](0032-copiloto-de-troubleshooting-com-ia.md)).

## Onde aprofundar

- Os [níveis de severidade](https://response.pagerduty.com/before/severity_levels/) no guia do PagerDuty: cinco níveis, com a resposta esperada em cada um.
- A [matriz de impacto e urgência](https://www.pagerduty.com/resources/incident-management-response/learn/incident-priority-matrix/) do ITIL.
- Como a [severidade do alerta decide a urgência](https://support.pagerduty.com/main/docs/dynamic-notifications) no PagerDuty, e a [prioridade do monitor](https://docs.datadoghq.com/monitors/notify/) no Datadog, que pode ser diferente no crítico e no aviso.
