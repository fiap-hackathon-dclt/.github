# 0086 — A subida não chama ninguém: carência na sonda e um "não existe" mais curto no DNS

**Status:** aceita · **Domínio:** ITSM · SRE · Observabilidade · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** validada em 27/12, na primeira subida com as duas mudanças. O caminho falhou das 8h31 às 8h33, a carência segurou, e nenhum alerta disparou. A segunda queda não veio. Antes disso, a consulta da carência passou nos testes e, repetida sobre as leituras reais de 24, 25 e 26/12, tirou a primeira queda nos três dias. As duas mudanças entraram no ar em 26/12: um "não existe" passou a ser guardado por 60 s, e não 900, e os 8 alertas carregaram, com o da sonda em normal

> Responde o alarme falso da subida, em aberto na [0062](0062-sete-alertas-do-slo-no-grafana.md), na [0084](0084-severidade-por-impacto-e-urgencia.md) e na [0085](0085-um-incidente-por-falha.md).

## Contexto

Às 8h38 de 24/12, a sonda acusou que ninguém conseguia doar. O serviço estava bem, e uns 3 min depois o alerta sumiu sozinho. Com o PagerDuty ligado, o telefone teria tocado como SEV1. Quem é chamado à toa várias vezes para de confiar no alerta e ignora o verdadeiro.

A sonda falha duas vezes na subida, por motivos diferentes ([desafio 0046](../desafios/0046-dns-guarda-o-nao-existe.md)):

- **Na primeira, nada está errado.** O ambiente está subindo, e o nome da API ainda não foi criado
- **Na segunda, há um defeito.** O nome já existe, e o DNS repete por até 15 min o "não existe" que tinha guardado

Nas subidas de 24 e 25/12, foram 3 disparos sem nenhum problema no serviço.

## Decisão

| # | Decisão | Onde |
|---|---|---|
| **J1** | **A sonda do caminho não toca nos 10 min depois de o endereço ser pedido.** Quem dá a idade do endereço é o Ingress do `donation-service` | `solidarytech-gitops` (`slo`) |
| **J2** | **O "não existe" do DNS passa de 15 min para 1 min.** É o TTL do registro SOA da zona, de 900 para 60 s | `solidarytech-iac` (`foundation`) |

A sonda completa, que espera 15 min, continua sem carência.

## Por que assim

Cada opção foi simulada com as leituras reais dos dois dias. A simulação repetiu os 3 disparos medidos.

| Opção | Disparos falsos | Uma queda real toca em |
|---|---|---|
| Como estava | 3 | 2 a 3 min |
| Esperar 6 min de falha, em vez de 2 | 0 | 6 a 7 min |
| Só a carência, de 20 min | 0 | 2 a 3 min |
| Só o DNS | 1 ou 2 | 2 a 3 min |
| **DNS e carência de 10 min** | **0** | **2 a 3 min** |

- **Cada medida trata uma queda.** A carência é como uma janela de manutenção que abre e fecha sozinha. O DNS corrige o defeito
- **10 min têm folga.** Nos dois dias, a primeira queda acabou até 6 min depois de o endereço ser pedido. Nas 7 vezes em que o nome foi criado desde 15/12, ele saiu no máximo 4 min 8 s depois do ALB
- **60 s é o TTL do próprio nome da API.** O "não existe" passa a durar o mesmo que o "existe"
- **A idade do endereço, e não o horário.** A carência vale a qualquer hora e recomeça quando o Ingress é recriado, que é quando o nome também é

## Alternativas descartadas

**Esperar 6 min em vez de 2.** Seria só trocar um número. Mas toda queda real tocaria 4 min mais tarde, o dia inteiro, e o budget do mês é de 18 min.

**Só a carência, de 20 min.** Também zera os disparos, com uma mudança só. Mas o DNS continuaria errando, sem ninguém ver.

**Só o DNS.** A primeira queda continuaria tocando.

**Silenciar por horário.** O nome já foi criado das 7h05 às 15h49. Uma faixa dessas esconderia quase 9 h de falhas reais.

**Valer só depois do primeiro acerto do dia.** A sonda acerta entre as duas quedas, e a segunda tocaria.

**Fazer o tráfego sintético esperar o nome existir.** É ele quem pergunta primeiro. Mas bastaria outro pod perguntar cedo demais para o problema voltar.

## Consequências

- **Quem abrir o endereço cedo demais espera cerca de 1 min** depois de ele ser criado, e não até 15
- **Uma falha real do caminho na subida demora mais a tocar.** Se ele nunca subir, a sonda toca uns 12 min depois de o endereço ser pedido, e a completa continua como seguro
- **Sem a idade do endereço, não há carência.** Ela vem do kube-state-metrics. Se ele cair, o alerta continua valendo: o erro possível é tocar a mais, e não a menos
- **Apagar o bloco do SOA não desfaz a mudança.** A AWS não deixa apagar esse registro, e o provider ignora a recusa. Os 60 s continuariam valendo, fora do Terraform. Para voltar atrás, muda-se o número
- **O Route 53 recebe mais consultas,** porque cada resposta negativa é refeita a cada minuto

## O que esta decisão não resolve

- **O efeito do DNS foi só simulado.** A prova é a primeira subida com as duas mudanças no ar
- **Os outros dois alarmes falsos:** o alerta que fecha e reabre quando a regra muda ([0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md)) e o chamado que passa de vermelho a cinza ([0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md))

  > 26/12/2026 — o primeiro foi respondido pela [0087](0087-o-mesmo-aviso-uma-vez-por-subida.md).

## Onde aprofundar

- O [registro SOA no Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/SOA-NSrecords.html): o que define quanto dura uma resposta negativa.
- A [RFC 2308](https://www.rfc-editor.org/rfc/rfc2308), que descreve o cache de respostas negativas do DNS.
- [*Monitoring Distributed Systems*](https://sre.google/sre-book/monitoring-distributed-systems/), no livro de SRE do Google: por que todo chamado precisa pedir uma ação.
- As [métricas de Ingress do kube-state-metrics](https://github.com/kubernetes/kube-state-metrics/blob/main/docs/metrics/service/ingress-metrics.md): de onde vem a idade do endereço.
