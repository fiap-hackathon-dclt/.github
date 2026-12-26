# 0088 — O tráfego sintético sobe de 1 para 5 requisições por segundo

**Status:** aceita · **Domínio:** Observabilidade · SRE · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 26/12, das 11h01 às 11h11 (Brasília), o Datadog contou 1,48 e 1,43 requisição por segundo nas duas rotas do `ngo-service`, e de 0,68 a 0,72 nas outras quatro. Nenhum 5xx, p95 de até 20 ms e os 15 monitores em OK. Falta ver os limites novos do E3 e do T1 numa falha provocada ([0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md))

> Supera em parte a [0054](0054-trafego-sintetico-com-k6-no-fargate.md) (na T4, a taxa), a [0076](0076-so-o-cadastro-de-voluntarios-e-publicado.md) (na P3, a divisão das chamadas) e a [0078](0078-limiares-dos-doze-monitores.md) (os limites do E3 e do T1).

## Contexto

A próxima decisão de ITSM é a IA do Datadog. O Watchdog só acompanha uma rota a partir de [0,5 requisição por segundo](https://docs.datadoghq.com/watchdog/alerts/), e com o k6 a 1 por segundo nenhuma das 6 chegava lá.

A [0079](0079-janela-maior-com-pouco-trafego-e-carencia-na-subida.md) tinha descartado aumentar o k6, para não mexer na base das medições. O que mudou foi a IA, que precisa do volume. E é melhor mudar antes de ligá-la, porque ela aprende o normal com o passado.

## Decisão

| # | Decisão | Onde |
|---|---|---|
| **W1** | **Taxa fixa de 5 requisições por segundo,** pelo mesmo pod e pela mesma URL pública | `platform/trafego-sintetico`, no gitops |
| **W2** | **`GET /ngos` com 30% das chamadas, e as outras cinco rotas com 14% cada** | O mesmo script |
| **W3** | **Limites novos nos dois monitores que contam doações.** Falhas no processamento (E3): aviso em 25 e crítico em 80. Doações pendentes (T1): aviso em 50 e crítico em 150 | `datadog/locals.tf`, no `iac` |
| **W4** | **60 usuários virtuais criados na partida,** em vez de 2 com teto de 10. Os recursos do pod não mudam | O mesmo script |

| Rota | Antes, medido em 26/12 | Depois, esperado |
|---|---|---|
| `GET /ngos` | 0,40/s | 1,5/s |
| `GET /ngos/{id}` | 0,37/s | 1,4/s |
| `POST /donations` | 0,16/s | 0,7/s |
| `POST /volunteers` | 0,10/s | 0,7/s |
| `GET /totais/causas` | 0,10/s | 0,7/s |
| `GET /donations` | 0,05/s | 0,7/s |

O `GET /ngos/{id}` soma as chamadas do `analytics-service`, uma por doação.

## Por que estes números

- **0,7 por rota** deixa 40% de folga sobre o mínimo. As rotas são sorteadas, e uma no limite entraria e sairia da análise
- **E3 em 80, e não em 100.** O `analytics-service` processa uma doação por vez e espera o `ngo-service` por até 3 s. Com ele travado, cabem 20 falhas por minuto, ou 100 em 5 min. Um crítico de 100, na proporção do tráfego, ficaria bem no teto, e o alerta poderia nunca disparar. Com 80, sai em ~4 min. Com o `ngo-service` fora, sai em ~1 min 10 s, como antes, e a ordem entre pai e filho da [0085](0085-um-incidente-por-falha.md) não muda
- **T1 em 150, e não em 100.** Nessa mesma falha, chegam 42 doações por minuto e saem 20, e a conta para em ~110 pendentes. Com 100, seriam dois incidentes para uma falha só. O preço: com o `analytics-service` parado, o crítico sai em ~3 min 40 s, e não em 2 min 20 s. É um SEV3, que espera a manhã ([0084](0084-severidade-por-impacto-e-urgencia.md))
- **O E2 não muda.** Cada falha no envio é uma doação fora dos totais, com qualquer tráfego
- **60 usuários virtuais.** Com a API travada, cada chamada espera 10 s: são 50 ocupados, mais 20% de folga. Num teste local de 45 s, criá-los só na hora perdeu 39 chamadas, e criá-los na partida, nenhuma. A memória foi de 29 para 45 MiB, e o limite é 128

Os tempos dos alertas são contas, sem o atraso do Datadog.

## Alternativas descartadas

**Ficar em 1 por segundo.** Nada mudaria nas medições, mas o Watchdog não acompanharia nenhuma rota.

**3 por segundo, com a divisão de antes.** Custaria metade, mas só 2 das 6 rotas passariam de 0,5.

**Subir os dois limites na proporção do tráfego.** É a conta mais simples, 100 para os dois. Não serve para nenhum deles, pelos motivos acima.

## Consequências

- **O budget de latência vai parecer recuperado.** Os 70% consumidos caem para menos de 50% em cerca de 2 h, sem o serviço ter melhorado: são as mesmas 167 requisições lentas, divididas por um total maior. A melhora que vale é a do p95 ([0077](0077-get-donations-paginado-por-marcador.md))
- **A prova do `GET /donations` sai mais rápido.** São 2.520 doações por hora, e não 540. As 6.156 do pior momento de 24/12 chegam em 2 h e meia, e não em 11
- **O custo sobe de US$ 4 a 8 por mês,** com 13 h por dia no ar: gravação no DynamoDB, fila e NAT
- **Os dois PRs entram em sequência,** com poucos minutos entre eles. Com o tráfego novo e o limite antigo, um reinício rápido do `analytics-service` acumularia ~20 doações, o crítico de antes
- **As contagens de antes de 26/12 não se comparam com as novas.** Foram feitas a 1 por segundo

## O que esta decisão não resolve

- **O histórico do Watchdog.** Para latência e erro, ele pede 2 semanas, e a conta do Datadog é um trial de 14 dias ([0044](0044-conta-do-datadog-trocavel.md)). Para logs, bastam 24 h. Fica para a próxima decisão

  > 26/12/2026 — respondido pela [0089](0089-ia-do-datadog-vigia-deploys-e-logs.md): entram os deploys com defeito e os erros nos logs. A latência e o erro fora do normal não cabem num trial.

- **A janela de 10 min da 0079.** Com 42 requisições por minuto, os dois serviços menores já poderiam voltar a 5
- **Quanto o ambiente aguenta.** A taxa é fixa. Achar o limite pede um teste de carga, na frente de rightsizing
- **O consumo do k6 no cluster.** Os 45 MiB são da máquina local, e falta medir depois do deploy

  > 26/12/2026 — medido 12 min depois de subir: 11m de CPU e 33 MiB, com limite de 250m e 128Mi. A reserva de memória, de 32Mi, ficou justa, e será revista com o pico de um dia inteiro.

## Onde aprofundar

- [*Low-Traffic Services and Error Budget Alerting*](https://sre.google/workbook/alerting-on-slos/), no SRE Workbook: as saídas para um serviço com pouco tráfego. A primeira é gerar tráfego artificial.
- [*Arrival-rate VU allocation*](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/arrival-rate-vu-allocation/), no k6: por que criar os usuários virtuais antes de começar.
- [Watchdog Alerts](https://docs.datadoghq.com/watchdog/alerts/), no Datadog: o que ele observa, a partir de quanto tráfego e com quanto histórico.
