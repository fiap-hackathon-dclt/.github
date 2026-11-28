# 0010 — O consumidor da fila soma a arrecadação por ONG, causa e dia

**Status:** aceita · **Domínio:** Serviços · Observabilidade · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

## Contexto

A [0009](0009-consumidor-da-fila-de-doacoes.md) criou um consumidor da fila de doações para o tracing atravessar microsserviços. Para cada evento, ele notificaria a ONG (de forma simulada) ou marcaria a doação como suspeita.

Revisto antes da implementação, esse comportamento perdeu sustentação. A "suspeita" não está no enunciado e não é detecção de fraude: é uma inconsistência de dados descoberta depois do fato, e exigiria armazenamento e regras só para existir. A notificação simulada é uma linha de log, sem nada para demonstrar.

A mesma 0009 descartou um consumidor que totalizasse a arrecadação por ONG, por dois motivos: exigiria armazenamento novo e não exercitaria a chamada ao `ngo-service`.

Hoje nenhuma parte da aplicação responde quanto uma causa arrecadou. O `donation_db` tem os valores, mas não a causa; o `ngo_db` tem a causa, mas não os valores.

No ToggleMaster, o `analytics-service` gravava cada evento cru no DynamoDB, com um id aleatório, e ligava o processamento ao produtor por span link.

## Decisão

Para cada evento da fila, o consumidor:

1. consulta a ONG do `ngo_id` no `ngo-service`, para obter a causa;
2. soma o valor e a contagem nos totais por ONG, por causa e por dia;
3. soma cada doação uma vez só: um marcador com o `id` da doação é gravado na mesma operação atômica das somas, e uma entrega duplicada não soma de novo.

Os totais ficam disponíveis numa rota de leitura do próprio consumidor. Ele também emite uma métrica do valor arrecadado com um único rótulo, a causa.

Continua valendo da 0009: o contexto do trace viaja nos atributos da mensagem, e o caminho crítico da doação não muda.

## Alternativas descartadas

**Manter a notificação e a suspeita da 0009.** Pelos motivos do contexto.

**Só notificar, sem suspeita.** Atende o tracing sem banco, mas não entrega nada além dele.

**Log de eventos, como no ToggleMaster.** Seria uma cópia do `donation_db` sem uso. Não consulta o `ngo-service`, e um id aleatório transforma cada entrega duplicada em registro duplicado.

**Só métricas, sem banco.** A métrica é aproximada: zera quando o processo reinicia e conta a duplicata duas vezes. E, sem a causa, o próprio `donation-service` poderia emiti-la sozinho.

**Validar no consumidor o valor menor ou igual a zero.** É o lugar errado: valor inválido é erro de entrada, e quem deve recusar é o `donation-service`, com 400.

## Consequências

- O motivo da 0009 para descartar a totalização cai pela metade: a causa só existe no `ngo-service`, então a consulta tem razão de negócio. O armazenamento novo continua sendo um custo, e é aceito
- O `ngo-service` não tem busca por id: hoje só cadastra e lista todas as ONGs
- Falha do `ngo-service` não é ONG inexistente. Num erro 5xx ou timeout, a mensagem não é apagada e volta para nova tentativa
- O rótulo da métrica fica só na causa: cada valor de rótulo é uma série a mais, e no APM a métrica customizada é cobrada por série
- A arrecadação por causa vira um número de negócio para o pitch

## O que esta decisão não resolve

- Onde ficam os totais e os marcadores

  > 28/11/2026 — respondido pela [0012](0012-totais-do-consumidor-no-dynamodb.md): DynamoDB, sob demanda.

- Linguagem, nome e localização no repositório do consumidor

  > 28/11/2026 — a linguagem foi respondida pela [0011](0011-consumidor-em-go-pelo-custo-de-execucao.md): Go. Nome e localização continuam em aberto.

  > 28/11/2026 — nome e localização: `analytics-service`, em `solidarytech-microservices/analytics-service/`, ao lado dos outros três serviços.

- Como consultar a ONG: rota nova de busca por id no `ngo-service`, ou a lista inteira

  > 28/11/2026 — respondido pela [0014](0014-ong-consultada-por-id-e-causa-desconhecida.md): rota nova `GET /ngos/<id>`.

- O que fazer com a doação de uma ONG inexistente

  > 28/11/2026 — respondido pela [0014](0014-ong-consultada-por-id-e-causa-desconhecida.md): soma com a causa `desconhecida`, com aviso no log e métrica.

- Em que fuso o "dia" dos totais começa e termina: o `created_at` não carrega essa decisão

  > 28/11/2026 — horário de Brasília (`America/Sao_Paulo`), porque os totais são relatório de negócio. Logs, métricas e traces continuam em UTC.

- Se o trace do consumidor é filho do trace da doação ou um trace separado, ligado por span link, como fez o ToggleMaster. Isso decide se a 0009 pode dizer "num trace só"

  > 28/11/2026 — respondido pela [0015](0015-processamento-filho-do-trace-da-doacao.md): filho do trace da doação, com link. O "num trace só" se sustenta.

- Os demais itens em aberto da 0009: evento perdido na origem, contrato do evento, KEDA e *dead-letter queue*

## Onde aprofundar

O [`analytics-service` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/analytics-service) e o desafio `05-instrumentacao-otel.md` dele, sobre os atributos da mensagem e o span link.
