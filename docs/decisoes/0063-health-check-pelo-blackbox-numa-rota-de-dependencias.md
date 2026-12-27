# 0063 — Health check pelo Blackbox, numa rota de dependências, saindo pelo NAT

**Status:** aceita · **Domínio:** SRE · Observabilidade · Serviços · GitOps · **Data:** 18/12/2026 · **Fase:** 5 · **Validação:** validada em 24/12. Em 20/12, a sonda chamou `/donations/health` pela URL pública e registrou `probe_success = 1` nas duas réplicas do Prometheus, sem entrar no SLI. Com um PostgreSQL congelado e depois desligado, no Docker, a rota respondeu 503 em 2,2 s. Em 24/12, o alerta disparou no cluster enquanto o nome da API não resolvia, e parou sozinho quando ela voltou a responder

> **25/12/2026 — completada pela [0085](0085-um-incidente-por-falha.md).** Uma segunda sonda chama a mesma rota e aceita o 503 da aplicação: testa só o caminho até ela. A sonda desta decisão continua testando também o banco.

## Contexto

O usuário descartou o alerta de "sem tráfego", que deduziria a queda a partir do k6, e pediu um health check que chame os endpoints.

A API fica atrás da allowlist ([0053](0053-allowlist-em-prefix-list-liberada-por-script.md)), uma prefix list de até 20 entradas. O NAT do cluster já está nela ([0054](0054-trafego-sintetico-com-k6-no-fargate.md)).

Do `donation-service`, só o `/donations` é público. O `/health` dele:
- devolve 200 fixo;
- serve à liveness, à readiness e ao health check do ALB;
- fica fora da telemetria. O filtro do `otelhttp` v0.73.0 pula a instrumentação inteira, span e métrica.

O artigo da AWS sobre health checks separa a verificação **rasa** (o processo está vivo?) da verificação **de dependências** (consigo falar com o banco?). A de dependências deve servir só ao monitoramento externo, nunca ao roteamento nem ao reinício. Se o banco cai e todos os servidores falham no health check, o load balancer tira todos de serviço, e a falha se espalha em cascata.

## Decisão

| # | Decisão |
|---|---|
| **H1** | **O Blackbox exporter** (chart da `prometheus-community`), com Application própria e um objeto `Probe`. O nosso Prometheus já seleciona `Probe` de qualquer release (`probeSelectorNilUsesHelmValues: false`) |
| **H2** | **A sonda sai de dentro do cluster pelo NAT e volta pela URL pública.** Testa DNS, ALB, allowlist, TLS e pod, a cada 30 s, o intervalo padrão de coleta |
| **H3** | **Uma rota nova de dependências no `donation-service`, usada só pela sonda.** Testa o banco com tempo limite e responde 200 ou 503. É publicada no ingress e fica fora do SLI. O `/health` raso continua com a liveness, a readiness e o ALB. O nome da rota e a inclusão da fila SQS ficam para o código |
| **H4** | **O alerta da sonda nasce no Grafana** ([0062](0062-sete-alertas-do-slo-no-grafana.md)). Com a allowlist fechada, a queda total do cluster só pode ser detectada por ausência, e isso é responsabilidade do Datadog ([0065](0065-stage-datadog-e-monitor-de-queda-total.md)) |

## Alternativas descartadas

**Synthetics do Datadog, de uma localidade gerenciada.** Seria preciso liberar na allowlist os IPs da localidade: 1 entrada (/29) em `gcp:us-east4` e 4 em `aws:us-east-1`. Esses IPs são compartilhados por todos os clientes do Datadog e mudam com o tempo (a lista oficial é de 12/08/2026). O usuário não quis liberá-los.

**Localidade privada do Datadog,** um worker no cluster. É um chart e uma credencial a mais, e pede no mínimo 150m de CPU e 150 MiB. Detectaria a queda total do mesmo jeito, por ausência.

**Receiver `httpcheck` do Collector.** É a mesma sonda, embutida no Collector, mas está em estabilidade alpha no contrib 0.166.0. O Blackbox é o padrão do ecossistema Prometheus e é maduro.

**Testar a partir do GitHub Actions (Upptime).** O GitHub não recomenda liberar os IPs dos runners numa allowlist: são faixas enormes, compartilhadas e trocadas toda semana.

**Sondar o `GET /donations`.** A lista não tem paginação. A 30 s, seriam 120 chamadas por hora, contra ~177 medidas: +68% de tráfego nesse endpoint, e tudo entraria no SLI.

**Publicar o `/health` raso.** Testaria só se o processo responde, sem o banco.

**Tornar o `/health` profundo.** A liveness reiniciaria os pods toda vez que o banco caísse.

**O alerta de "sem tráfego".** Deduz a queda a partir do k6, que pode parar por outros motivos.

## Consequências

- O código Go do serviço oficial muda (handler, teste e filtro), e o build segue o CI e o CD que já existem
- A sonda distingue "serviço fora" de "banco fora" e não depende do tráfego
- Se o NAT cair, a sonda falha mesmo que um usuário de fora não perceba nada. É um falso positivo aceito
- São ~120 consultas por hora ao banco, uma carga desprezível

## O que esta decisão não resolve

- A sonda dos outros serviços

  > 27/12/2026 — respondido pela [0097](0097-uma-sonda-de-health-por-microsservico.md): uma sonda no `/health` de cada um dos quatro, por dentro do cluster, sem alerta.

- O que a rota testa além do banco, como a fila SQS

  > 20/12/2026 — respondido na etapa do código. A rota é **`/donations/health`** e testa **só o banco**, com limite de 2 s.
  >
  > **A fila fica de fora** porque, com ela fora do ar, a doação é salva e a resposta é 201: o que se perde é o evento para o `analytics-service`. Uma sonda que a incluísse acusaria "doações fora do ar" com as doações funcionando. Também pediria uma permissão nova na AWS, porque a role do serviço só envia mensagens. A falha de envio já marca erro no trace e combina com um monitor do Datadog, na frente de ITSM.
  >
  > **O ingress não muda.** O ALB já manda `/donations/*` para o `donation-service`, então a publicação prevista na H3 não foi necessária. O nome sob `/donations` também deixa cada serviço ter a sua rota no mesmo host

## Onde aprofundar

- [*Implementing health checks*](https://aws.amazon.com/builders-library/implementing-health-checks/), da AWS Builders' Library.
- Os [endpoints `/livez` e `/readyz` do Kubernetes](https://kubernetes.io/docs/reference/using-api/health-checks/). O `/healthz` está depreciado desde a v1.16.
- O [rascunho da IETF `application/health+json`](https://datatracker.ietf.org/doc/draft-inadarei-api-health-check/), que expirou e nunca virou RFC.
- O [Blackbox exporter](https://github.com/prometheus/blackbox_exporter).
- Os [IPs dos testes sintéticos do Datadog](https://ip-ranges.datadoghq.com/synthetics.json) e a [localidade privada](https://docs.datadoghq.com/synthetics/platform/private_locations/).
- Os [IPs dos runners do GitHub](https://docs.github.com/en/actions/reference/runners/github-hosted-runners).
- O [filtro no `otelhttp`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/instrumentation/net/http/otelhttp/v0.73.0/instrumentation/net/http/otelhttp/handler.go).
