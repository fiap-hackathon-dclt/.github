# 0046 — O nome da API já existia, e o cluster continuou ouvindo que não

**Onde:** `solidarytech-iac` (`foundation`) e `solidarytech-gitops` (`slo`) · **Data:** 25/12/2026 · **Fase:** 5

## Sintoma

Na subida do ambiente, a sonda do `donation-service` falha em dois momentos. O segundo vem depois de ela já ter funcionado, por 4 min a 8 min 30 s, conforme o dia. Horários de Brasília:

| Dia | Nome criado no Route 53 | Primeira queda | Segunda queda | Disparos do alerta |
|---|---|---|---|---|
| 24/12 | 08:29:23 | 08:28:30 a 08:31:30 | 08:36:30 a 08:41:00 | 2 |
| 25/12 | 09:37:53 | 09:36:00 a 09:39:30 | 09:48:30 a 09:49:30 | 1 |
| 26/12 | 08:31:15 | 08:29:30 a 08:33:00 | 08:37:30 a 08:42:30 | 2 |

Nos cinco disparos, o serviço não tinha nenhum defeito. Em 26/12, das 08:38 às 08:42, no meio da segunda queda, o `donation-service` atendeu 49 requests sem nenhum erro. Pela tabela da [ADR 0084](../decisoes/0084-severidade-por-impacto-e-urgencia.md), cada disparo seria um SEV1 e chamaria alguém à toa.

## Investigação

1. **Onde a sonda parou.** Nas 47 leituras com falha dos três dias, o nome não resolveu (`probe_ip_protocol` em 0), e ela nem tentou abrir a conexão. O ALB, o certificado e o serviço ficaram de fora
2. **Um engano no caminho.** No começo, o DNS foi descartado, porque o tempo da consulta vinha preenchido, de 3 a 38 ms. Essa métrica diz quanto a consulta demorou, e não se ela deu certo
3. **Quem perguntou primeiro.** Foi o tráfego sintético, que sobe antes de o nome existir. Em 25/12, o log dele traz `lookup api.solidarytech.vitaolabs.com.br: no such host` desde as 09:34:28
4. **Quanto tempo a resposta dura.** Somando 15 min à primeira pergunta, chega-se ao fim da segunda queda, nos três dias. Em 26/12, a conta foi feita antes de a queda acabar, e acertou:

| Dia | Primeira pergunta | Mais 15 min | Última falha | Primeiro acerto |
|---|---|---|---|---|
| 24/12 | 08:26:04, início do contêiner | 08:41:04 | 08:41:00 | 08:41:30 |
| 25/12 | 09:34:28, pelo log | 09:49:28 | 09:49:30 | 09:50:00 |
| 26/12 | 08:27:57, pelo log | 08:42:57 | 08:42:30 | 08:43:00 |

Em 20/12, a sonda foi instalada 2 h depois da subida, e as 906 leituras do dia deram certo.

## Causa

O destroy da noite apaga o nome da API, e a subida da manhã o cria de novo. O tráfego sintético começa a chamar uns 3 min antes disso, e o DNS responde "não existe".

**O DNS também guarda o "não existe", e criar o nome não apaga essa resposta.** No Route 53, ela dura [o menor dos dois tempos do registro SOA](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/SOA-NSrecords.html) da zona. A nossa usa o padrão: 900 s, ou 15 min. O CoreDNS do cluster guarda por até 30 s. Quem lembra por 15 min é o DNS da AWS, que ele consulta.

Falta provar por que a sonda funciona entre as duas quedas. A suspeita é que o DNS da AWS tenha vários servidores, cada um com a própria memória, e que a consulta caia ora num, ora noutro.

## Solução

Decidida em 26/12 na [ADR 0086](../decisoes/0086-carencia-na-sonda-e-nao-existe-mais-curto-no-dns.md), com uma medida para cada queda:

- **Primeira queda:** a sonda do caminho não toca nos 10 min depois de o endereço ser pedido, porque o ambiente ainda está subindo
- **Segunda queda:** o "não existe" passa a durar 1 min. É o TTL do registro SOA da zona, de 900 para 60 s

As duas entraram no ar em 26/12 ([gitops #32](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/32) e [iac #34](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/34)). Perguntando por um nome que não existe, o tempo de guarda caiu de 900 para 60 s.

Na subida de 27/12, a primeira com elas, o caminho falhou das 8h31 às 8h33 e não caiu de novo. Nenhum alerta disparou.

**Lição:** no DNS, perguntar cedo demais tem custo. O "não existe" pode continuar valendo por até 15 min depois que o nome já está no ar.

## Como verificar

Na subida seguinte à correção, a sonda do caminho não dispara, e o nome resolve de dentro do cluster logo depois de ser criado.
