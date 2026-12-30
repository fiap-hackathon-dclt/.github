# 0098 — Um auxiliar de diagnóstico com IA, só para SEV1 e SEV2

**Status:** aceita · **Domínio:** AIOps · ITSM · Serviços · **Data:** 27/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. Na falha provocada, o diagnóstico chegou ao Slack 2 min 46 s depois do SEV2, com a causa certa, e o usuário reverteu o PR que ela apontou ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md#o-resultado-em-30122026)). Em 28/12, num alerta de teste, a primeira análise tinha levado 78 s

> Tira do papel o diagnóstico da [0032](0032-copiloto-de-troubleshooting-com-ia.md). O resto do desenho está em quatro ADRs: como investiga ([0099](0099-perguntas-fixas-e-depois-a-ia-livre.md)), como acorda ([0100](0100-o-alerta-acorda-a-ia-por-sns-sqs-e-keda.md)), qual modelo ([0101](0101-openai-com-o-modelo-luna.md)) e o que guarda ([0102](0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md)).

## Contexto

São 3h da manhã e o celular toca. Antes de corrigir, quem está de plantão precisa saber o que mudou, o que dizem os logs e quem mais foi afetado. São várias telas, e boa parte dessas perguntas é sempre a mesma.

O usuário quer um microsserviço com IA que faça essa primeira volta: junte os sinais, ligue o problema ao que mudou, como um deploy, e entregue isso pronto.

## Decisão

- **Um microsserviço próprio, em Python,** recebe o alerta, investiga e devolve uma hipótese no Slack
- **Ele é auxiliar.** O diagnóstico final é do analista
- **Só lê.** Não muda nada no cluster, na AWS nem no GitHub
- **Só SEV1 e SEV2 o acordam.** Tocou o celular ([0094](0094-pagerduty-recebe-so-o-que-toca.md)), a IA investiga
- **Não há teto de análises por dia**
- **A primeira versão só diagnostica.** Sugerir melhoria para alarme falso e fazer uma análise semanal do ambiente vêm depois, sobre a mesma base

## Por que assim

- **Só os graves, para economizar tokens.** Foi escolha do usuário, que trata o custo da IA como parte do FinOps. Com o modelo escolhido, a economia é de ~US$ 0,12 a cada 10 análises. Com um modelo 20 vezes mais caro, seria de US$ 2,50 (0101)
- **Sem teto, porque todo incidente grave precisa ser visto.** O exemplo do usuário foi um dia com 20 deles, que custaria ~US$ 0,25
- **Só leitura, porque deixar a IA resolver é arriscado agora.** Isso pode ser reavaliado depois de vê-la trabalhar
- **Python, porque a velocidade não pesa aqui.** O serviço passa quase todo o tempo esperando respostas, e fica desligado no resto. O argumento que levou o `analytics-service` para Go ([0011](0011-consumidor-em-go-pelo-custo-de-execucao.md)) era o custo de ficar sempre ligado. Dois serviços e uma esteira já são em Python

**Os oito alertas que acordam a IA** ([0084](0084-severidade-por-impacto-e-urgencia.md)):

| Onde nasce | Alertas |
|---|---|
| **Grafana** | As duas sondas da doação |
| **Datadog** | Erro e latência do `donation-service`, erro do `ngo-service`, envio e processamento da fila, queda total |

## Alternativas descartadas

**Qualquer alerta, com um teto por dia.** Foi a primeira escolha, trocada no mesmo dia. Uma manhã de alertas pequenos gastaria o teto, e uma queda à tarde ficaria sem análise.

**Uma prova com casos passados antes de ligar.** A IA investigaria duas falhas de 24/12, de causa conhecida. O usuário não quis: em produção não há gabarito, e ela só auxilia. Será avaliada nas falhas provocadas ([0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md)).

**Um produto pronto.** O AWS DevOps Agent cobra por segundo de investigação (0032). O [HolmesGPT](https://github.com/HolmesGPT/holmesgpt), aberto e só de leitura, já consulta a AWS e o Grafana. O usuário quer um serviço próprio, que um dia vire um produto open source.

## Consequências

- **Um SEV3 fica sem diagnóstico.** Os erros 500 do `volunteer-service` em 24/12 ([desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md)) não acordariam a IA
- **Das três falhas levantadas na 0082, só uma a acorda:** a do `donation-service` com a fila errada, que chega a SEV2. As outras duas são SEV3
- **Seis dos oito alertas dependem do Datadog.** Se o período de teste vencer sem outro no lugar, sobram as duas sondas
- **Abrir para o SEV3 é mudar quem publica na fila** (0100), sem mexer no código

## O que esta decisão não resolve

- **Se ela acerta.** Só as falhas provocadas vão dizer
- **Uma queda do cluster inteiro.** A IA cai junto, e o monitor de queda total avisa sem diagnóstico ([0072](0072-monitor-de-queda-total-avisa-pela-falta-de-dados.md))
- **O post-mortem,** que segue em aberto na 0032

## Onde aprofundar

- [*Effective Troubleshooting*](https://sre.google/sre-book/effective-troubleshooting/), no livro de SRE do Google: o método de levantar hipóteses e descartar uma a uma, que é o que se pede à IA.
