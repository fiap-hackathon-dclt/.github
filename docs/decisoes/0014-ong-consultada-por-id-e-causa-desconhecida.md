# 0014 — A ONG é consultada por id, e a doação de ONG inexistente soma como causa desconhecida

**Status:** aceita · **Domínio:** Serviços · Observabilidade · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

## Contexto

Pela [0010](0010-consumidor-soma-arrecadacao-por-causa.md), o consumidor precisa da causa da ONG de cada doação, e a causa só existe no `ngo-service`. Mas o `ngo-service` tem só duas rotas: `POST /ngos`, que cadastra, e `GET /ngos`, que lista todas.

O `donation-service` aceita qualquer `ngo_id`. Um payload `{}` grava uma doação com `ngo_id` 0, que nunca vai existir. Quando a 0010 retirou a "doação suspeita" da 0009, ficou em aberto o que fazer com esse caso.

## Decisão

O `ngo-service` ganha a rota `GET /ngos/<id>`, que responde 200 com a ONG ou 404 quando ela não existe.

O consumidor trata cada resposta assim:

| Resposta | O que o consumidor faz |
|---|---|
| 200 | Usa a causa da ONG |
| 404 | Soma a doação com a causa `desconhecida`, registra um aviso no log e incrementa a métrica de doações para ONG inexistente |
| 5xx ou timeout | Não apaga a mensagem, que volta para nova tentativa (0010) |

## Alternativas descartadas

**Baixar a lista inteira de ONGs a cada doação.** Não muda o `ngo-service`, mas a latência e o tráfego crescem com o cadastro, e a carga extra cai sobre o `ngo-service` justamente nos picos.

**Deixar fora dos totais a doação de ONG inexistente.** A soma dos totais deixaria de bater com a do `donation_db`.

**Mandar para a *dead-letter queue*.** Mistura um resultado de negócio com falha. A DLQ deve significar "algo quebrou", e o alerta dela ficaria barulhento.

## Consequências

- O `ngo-service` muda: rota nova, testes e PR próprio
- Depois que a fila esvazia, a soma de todos os totais bate com a soma do `donation_db`, porque o evento leva o valor gravado ([0013](0013-valor-gravado-no-evento-e-causas-conhecidas-na-metrica.md)). É uma conferência simples para o vídeo e o relatório
- A métrica de doações para ONG inexistente vira um sinal de qualidade de dado no dashboard
- A causa `desconhecida` entra na lista de causas da métrica da 0013, para não cair em `outras`
- Uma ONG cadastrada depois de uma doação já somada não corrige o passado: aquela doação continua como `desconhecida`

## O que esta decisão não resolve

- O timeout e o número de tentativas da chamada ao `ngo-service`

  > 28/11/2026 — respondido pela [0017](0017-analytics-se-declara-doente-quando-o-laco-para.md): 3 s, sem retentativa no código. A fila faz o retry.

- Um cache da consulta, para não buscar de novo a mesma ONG a cada doação
- Autenticação entre o consumidor e o `ngo-service`, que hoje não existe em nenhuma rota

## Onde aprofundar

As rotas atuais no `app.py` do `ngo-service`, no `solidarytech-microservices`.
