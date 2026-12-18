# 0064 — Sem status page

**Status:** aceita · **Domínio:** SRE · **Data:** 18/12/2026 · **Fase:** 5

## Contexto

A status page entrou em discussão antes da decisão do health check ([0063](0063-health-check-pelo-blackbox-numa-rota-de-dependencias.md)), como um caminho possível para ele.

O enunciado não pede status page. Ela ajudaria a mostrar o SLA e a etapa de **comunicação** do ciclo de incidente.

Uma status page não detecta nada. Ela é a camada de comunicação, depois da detecção e do incidente. As ferramentas se dividem em dois tipos:
- **de comunicação:** uma pessoa ou o incidente publica o aviso;
- **monitores de uptime com página:** a ferramenta testa a URL de fora, e para isso esbarra na allowlist.

## Decisão

**Não fazer status page.** A comunicação do incidente fica no relatório e nas notificações, que são assunto da frente de ITSM.

## Alternativas descartadas

**Datadog Status Pages.** Faz parte da suíte de resposta a incidentes do Datadog. Tem página pública, interna ou privada, domínio próprio, inscritos (e-mail, Slack, Teams) e avisos publicados a partir do Incident Management. A documentação cita Terraform. Não confirmei se está disponível no trial, nem se um monitor atualiza o status sozinho.

**Atlassian Statuspage, plano gratuito.** 25 componentes, 100 inscritos, 2 membros e API, sem domínio próprio. Seria uma terceira ferramenta.

**Upptime.** O GitHub Actions testa a URL a cada 5 min e publica no GitHub Pages. O GitHub não recomenda liberar os IPs dos runners numa allowlist.

**Uptime Kuma.** É self-hosted. Se rodasse no cluster, cairia junto com ele e ficaria atrás da allowlist. A configuração é pela interface.

## Consequências

- A etapa de comunicação do ciclo de incidente é mostrada pelas notificações e pelo relatório
- Nenhuma ferramenta nova

## O que esta decisão não resolve

- A comunicação com ONGs e doadores durante um incidente. Se a frente de ITSM precisar dela, a comparação acima é o ponto de partida

## Onde aprofundar

- As [Status Pages do Datadog](https://docs.datadoghq.com/incident_response/status_pages/).
- Os [planos do Statuspage](https://www.atlassian.com/software/statuspage/pricing).
- O [Upptime](https://upptime.js.org/).
- Os [IPs dos runners do GitHub](https://docs.github.com/en/actions/reference/runners/github-hosted-runners).
