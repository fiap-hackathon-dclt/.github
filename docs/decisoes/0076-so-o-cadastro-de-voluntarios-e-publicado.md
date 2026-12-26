# 0076 — Só o cadastro de voluntários é publicado, e o k6 passa a usá-lo

**Status:** aceita, exceto na divisão das chamadas (P3), superada pela [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md) · **Domínio:** Segurança · GitOps · Observabilidade · **Data:** 24/12/2026 · **Fase:** 5 · **Validação:** validada em 24/12. O ALB ganhou só a regra `/volunteers`, exata. Pela URL pública, o cadastro responde 201, e a lista, 404, inclusive com o caminho disfarçado (`%2F`, `..` e `//`). O k6 fez 61 cadastros em 10 min, sem falha, e o `donation-service` seguiu com 20% das chamadas. A trava do CI rodou no PR

> Supera em parte a [0051](0051-exposicao-com-dominio-e-allowlist.md) (na E6, o `volunteer-service` todo interno) e a [0054](0054-trafego-sintetico-com-k6-no-fargate.md) (na T4, a proporção das chamadas do k6).

> **26/12/2026 — superada em parte pela [0088](0088-trafego-sintetico-sobe-para-5-por-segundo.md).** Caiu: a divisão da P3. O cadastro passa de 10% para 14% das chamadas, e o `GET /ngos`, de 40% para 30%. Continua valendo: só `/volunteers` é publicado, exato, com a trava no CI.

## Contexto

A 0051 deixou o `volunteer-service` interno, por guardar nome e e-mail. Como o k6 só chama a URL pública, o serviço nunca recebeu uma requisição, e os dois monitores dele na [0074](0074-doze-monitores-por-servico-e-pelo-caminho-da-doacao.md) ficariam sem dado.

As duas rotas do serviço têm públicos diferentes:

| Rota | Quem usa | O que a resposta mostra |
|---|---|---|
| `POST /volunteers` | Quem quer ajudar | Só o que a própria pessoa enviou |
| `GET /volunteers/<ngo_id>` | A ONG | Nome e e-mail de todos os inscritos |

Só a segunda é um problema, porque a API não tem login.

## Decisão

| # | Decisão |
|---|---|
| **P1** | **Só `/volunteers` é publicado, com `pathType: Exact`,** em `api.solidarytech.vitaolabs.com.br`. A lista continua só dentro do cluster ou por port-forward |
| **P2** | **O `pathType` vira um valor do chart base,** com `Prefix` como padrão. Os outros três serviços não mudam |
| **P3** | **10% das chamadas do k6 viram cadastro,** com dados fictícios, tirados do `GET /ngos` (de 50% para 40%) |
| **P4** | **O CI do gitops reprova se o `volunteer-service` publicar qualquer coisa além de `/volunteers`, exato.** Um erro de digitação no values voltaria ao `Prefix`, e a lista ficaria pública sem aviso |

## Alternativas descartadas

**k6 pelo endereço interno.** Não mexe na exposição, mas é artificial: nenhum usuário chega por ali, e o tráfego não passa pelo DNS, pelo TLS nem pelo ALB.

**Publicar o serviço inteiro.** Qualquer IP liberado leria nome e e-mail de todos os inscritos, sem login.

**Integrar com os outros serviços, como somar voluntários por causa.** Daria um trace entre serviços, mas muda o código oficial, e o enunciado não pede.

**5% das chamadas, e não 10%.** Seriam uns 15 cadastros a cada 5 min, e um único erro já daria quase 7% de taxa de erro no monitor.

**Tirar o padrão do chart e exigir o `pathType` em cada serviço.** Pegaria a linha apagada e o erro de digitação, mas não um segundo caminho publicado, e mexeria nos values dos outros três.

## Consequências

- **O SLO não muda:** o `donation-service` continua com 20% das chamadas
- São cerca de 360 cadastros fictícios por hora, numa tabela que recomeça vazia a cada apply
- O `GET /volunteers`, sem o id, também chega ao serviço, que responde 405: a regra do ALB olha só o caminho

## O que esta decisão não resolve

- O login, que permitiria à ONG ver a lista dela pela internet
- Um limite de cadastros: quem tem o IP liberado pode se inscrever quantas vezes quiser

## Onde aprofundar

- Os [tipos de caminho do Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types), na documentação do Kubernetes.
