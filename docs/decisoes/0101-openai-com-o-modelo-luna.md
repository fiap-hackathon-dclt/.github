# 0101 — A IA é a da OpenAI, com o modelo Luna

**Status:** aceita, exceto na máscara dos dados pessoais, superada pela [0103](0103-os-guardrails-da-ia-ficam-no-codigo.md) · **Domínio:** AIOps · FinOps · Segurança · **Data:** 27/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 28/12, a primeira análise com o Luna gastou 17.917 tokens e US$ 0,0023. Em 30/12, na primeira falha real, acertou a causa e o revert com 26.227 tokens e US$ 0,0027 ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)). É um caso só, e o log ajudava

> **27/12/2026, superada em parte pela [0103](0103-os-guardrails-da-ia-ficam-no-codigo.md).** Caiu: mascarar os dados pessoais antes de saírem da AWS. O usuário observou que a IA pode precisar deles para analisar, e o e-mail passa a ser tirado só na saída, da mensagem e da tabela. Continua valendo: senha, token e chave nunca saem da AWS, e todo o resto.

## Contexto

A [0032](0032-copiloto-de-troubleshooting-com-ia.md) previa os modelos do Amazon Bedrock, com o custo saindo dos créditos da AWS. Nunca se confirmou que esses créditos valem para modelos de terceiros.

O usuário perguntou se dava para usar o plano do Claude que já tem. Não dá: um serviço precisa de chave de API, e a assinatura atual não traz créditos para ela. Ele tem **US$ 5 de crédito na OpenAI**, e propôs começar por aí e colocar mais se for preciso.

## Decisão

- **A API da OpenAI, com o modelo Luna** (`gpt-6-luna`), o mais barato da linha
- **O modelo é uma configuração.** Trocar não muda o código
- **O serviço avisa no Slack quando o gasto chegar a US$ 4.** Cada análise grava quanto custou ([0102](0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md)), e o aviso sai dessa soma
- **A recarga automática fica desligada** na conta da OpenAI
- **Senhas e dados pessoais são mascarados antes de sair da AWS**
- **A chave da API fica no Secrets Manager,** digitada pelo caminho da [0040](0040-segredo-digitado-entra-pelo-github.md). Nunca no Git

## Por que assim

A conta, com os [preços](https://developers.openai.com/api/docs/pricing) de 27/12, supõe 100 mil tokens de leitura e 5 mil de resposta por análise:

| Modelo | Por análise | US$ 5 rendem |
|---|---|---|
| **Luna** | ~US$ 0,01 | ~400 análises |
| Terra | ~US$ 0,13 | ~40 |
| Sol | ~US$ 0,25 | ~20 |
| Astra | ~US$ 1 | ~5 |

- **Com o Luna, o crédito deve cobrir o projeto até a entrega,** mesmo sem teto por dia ([0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md))
- **O aviso evita um silêncio.** Sem ele, o crédito acabaria e os incidentes graves ficariam sem análise, sem ninguém saber

## Alternativas descartadas

**O Amazon Bedrock.** Os dados ficariam na AWS, sem chave nova para guardar. Mas não se sabe se os créditos cobrem, e a OpenAI já tem saldo.

**A API do Claude.** Também pede crédito próprio, e hoje não há nenhum.

**O Sol desde o início.** A OpenAI o [recomenda](https://developers.openai.com/api/docs/models) para equilibrar inteligência e custo, mas ele custa 20 vezes mais. Fica como o próximo a tentar, se o Luna não ajudar nas falhas provocadas.

## Consequências

- **Os dados do incidente saem da AWS.** A OpenAI [não treina](https://developers.openai.com/api/docs/guides/your-data) com o que chega pela API, por padrão, mas pode guardar registros por até 30 dias. Por isso a máscara é obrigatória
- **O custo real pode ser maior que o da tabela.** O raciocínio do modelo é cobrado como resposta. O número certo sai do gasto gravado
- **O crédito precisa ter sido comprado.** O Luna [não atende](https://developers.openai.com/api/docs/models/gpt-6-luna) o nível gratuito da conta
- **O crédito comprado [vence em um ano](https://help.openai.com/en/articles/8264778-what-is-prepaid-billing)**

## O que esta decisão não resolve

- **Se o Luna basta para investigar.** A OpenAI o indica para volume alto com custo baixo, e uma investigação pode pedir mais raciocínio
- **Como a máscara é feita,** e como provar que ela não deixa passar nada
- **Trocar de provedor.** Mudar o modelo é configuração. Ir para o Claude ou para o Bedrock pede código

## Onde aprofundar

- [*Rate limits*](https://developers.openai.com/api/docs/guides/rate-limits), na OpenAI: os níveis da conta e o que cada um libera.
- [*Your data*](https://developers.openai.com/api/docs/guides/your-data), na OpenAI: o que é guardado, por quanto tempo e como reduzir.
