# 0032 — Um copiloto de troubleshooting com a IA da AWS (ideia em aberto)

**Status:** proposta · **Domínio:** Observabilidade · AIOps · **Data:** 02/12/2026 · **Fase:** 5

> Registro de uma ideia para discutir no fim do projeto. **Nada aqui está decidido**, nem a estrutura do serviço. A ideia fica guardada com o que já se sabe e com as perguntas que faltam responder.

## Contexto

O enunciado pede AIOps no Datadog: a detecção de anomalias pela IA do APM (Watchdog) e o ciclo de vida do incidente documentado. A vontade é explorar AIOps além disso, com um microsserviço próprio integrado à IA da AWS, como ferramenta de aprendizado.

Em AIOps há três degraus:
- **detectar**, perceber que algo saiu do normal: é o que o Watchdog já faz;
- **explicar**, juntar os sinais e propor por que aconteceu e o que checar;
- **agir**, corrigir sozinho.

A ideia mira o segundo: um **copiloto que ajude no troubleshooting**, lendo o que a observabilidade viu e escrevendo um primeiro diagnóstico para quem está de plantão.

## A ideia

Um microsserviço que, diante de um alerta, junte o contexto do incidente, peça a um modelo de IA da AWS (Amazon Bedrock) hipóteses de causa e o que verificar primeiro, e devolva isso a quem vai investigar.

**Restrição dada desde o início:** o custo tem de sair dos créditos da conta AWS.

## O que já foi levantado (02/12/2026)

| Tema | O que se sabe |
|---|---|
| Modelos | Os modelos Claude estão disponíveis no Bedrock da conta, em us-east-1 (Haiku 5.5, Sonnet 5.5 e Opus 5.5, entre outros), conferido com `aws bedrock list-foundation-models` |
| Custo por análise | Ordem de grandeza, pelos preços da Anthropic, para cerca de 20 mil tokens de contexto e 1.500 de resposta: Haiku 5.5 ~US$ 0,003, Sonnet 5.5 ~US$ 0,06, Opus 5.5 ~US$ 0,11. O Bedrock tem tabela própria |
| Créditos | **Não confirmado.** A AWS diz que os créditos Activate valem para modelos de terceiros no Bedrock, mas há relatos de uso do Claude cobrado pelo AWS Marketplace e não abatido dos créditos. Os créditos desta conta são educacionais |
| Integração sem endpoint público | O Datadog envia alertas ao Amazon EventBridge por integração nativa (`@awseventbridge-<bus>`), o que respeitaria a regra de nada exposto sem domínio. É um caminho possível, não escolhido |
| Produto pronto | O AWS DevOps Agent (disponível desde março de 2026) faz esse degrau e se integra ao Datadog pelo Datadog MCP Server. Cobra US$ 0,0083 por segundo de investigação, com 2 meses de teste grátis |

## Alternativas em avaliação

- **Construir o copiloto:** mais aprendizado, custo de centavos por incidente, um microsserviço a mais para manter.
- **Usar o AWS DevOps Agent:** pronto, mas uma caixa-preta, cobrado por segundo.
- **Ficar só no Watchdog do Datadog:** cumpre o enunciado, sem o degrau 2.

## Riscos já identificados

- **A IA pode propor uma causa errada.** O diagnóstico precisaria vir como hipótese, sempre com as evidências.
- **Os logs podem ter dados pessoais de doadores.** Mascarar antes de enviar ao modelo seria obrigação (LGPD).
- **Agir sozinho**, o terceiro degrau, seria um passo posterior, depois de medir o quanto ele acerta.

## Perguntas em aberto

- Construir, usar o produto pronto ou nenhum dos dois?
- O que dispara a análise, o que entra no contexto e para onde vai o diagnóstico?
- Qual modelo, qual linguagem e onde o serviço roda?
- Qual o escopo de uma primeira versão (um tipo de alerta? um serviço?)
- Os créditos cobrem o uso? O teste proposto é uma chamada de centavos, conferindo no Billing no dia seguinte.

## Onde aprofundar

- [Datadog: integração com o Amazon EventBridge](https://docs.datadoghq.com/integrations/amazon_event_bridge/)
- [AWS: créditos Activate para modelos de terceiros no Bedrock](https://aws.amazon.com/aws-startups/learn/aws-activate-credits-now-accepted-for-third-party-models-on-amazon-bedrock/)
- [AWS DevOps Agent: preços](https://aws.amazon.com/devops-agent/pricing)
