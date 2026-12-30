# 0118 — Dashboards do Grafana em pastas, uma por sistema

**Status:** aceita · **Domínio:** Observabilidade · GitOps · **Data:** 30/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. No ar às 11h59, pelo [gitops#51](https://github.com/fiap-hackathon-dclt/solidarytech-gitops/pull/51). No Grafana do cluster, o sidecar pôs 4 dashboards na `SolidaryTech` e 24 na `Cluster`. O Grafana conta 2 pastas e 28 dashboards, sem pasta repetida, e os 8 alertas estão carregados

## Contexto

O Grafana mostrava 28 dashboards soltos na raiz. Só 4 são do projeto: SLO, negócio, logs e sondas. Os outros 24 vêm prontos com o chart `kube-prometheus-stack`.

O usuário pediu uma pasta para os dashboards do projeto, com a ideia de que, num ambiente produtivo, cada sistema tivesse a sua.

## Decisão

**Uma pasta por sistema, com o nome escrito no próprio dashboard.**

| Pasta | O que tem |
|---|---|
| `SolidaryTech` | Os 4 dashboards do projeto e os 8 alertas do Grafana, que ficavam na pasta `SLO` |
| `Cluster` | Os 24 dashboards do chart: Kubernetes, nós, Prometheus e Grafana |

O nome sai da anotação `grafana_folder` do ConfigMap. Um sistema novo cria a pasta dele escrevendo o nome ali, sem mexer no Grafana.

## Por que assim

- **Fica no Git, junto do dashboard.** Uma pasta criada na tela sumiria a cada destroy, porque o Grafana não tem disco
- **Os 24 do chart também saem da raiz.** Mover só os 4 deixaria a lista quase igual
- **Os alertas vão junto.** Uma pasta do Grafana guarda os dois, e a `SLO` apareceria na lista sem nenhum dashboard dentro

## Alternativas descartadas

**Uma pasta por assunto** (SRE, negócio, logs). Com 4 dashboards, cada pasta teria um ou dois. E não responde de que sistema eles são.

**Uma pasta por time ou por ambiente.** O projeto tem um time e um ambiente.

## Consequências

- **Os links dos dashboards não mudam.** Eles usam o identificador do dashboard, e não a pasta
- **O link da pasta muda a cada subida.** O Grafana sorteia o identificador dela
- **Um dashboard sem a anotação fica solto na raiz**
- **Na troca, um alerta que já estava aberto avisa de novo.** O Grafana reinicia e perde o estado, e o nome da pasta entra no agrupamento. Depois, tudo segue como antes, porque os 8 alertas mudaram juntos

## O que esta decisão não resolve

- **Quem pode ver cada pasta.** Só há o usuário `admin`. Com mais gente, a pasta é o lugar de dar a permissão
- **Dashboards do chart que não servem aqui,** como os de macOS e AIX

## Onde aprofundar

- [*Provision folders structure from filesystem to Grafana*](https://grafana.com/docs/grafana/latest/administration/provisioning/#provision-folders-structure-from-filesystem-to-grafana), na documentação do Grafana, na parte dos dashboards: como a pasta do disco vira a pasta da tela.
- [*Sidecar for dashboards*](https://github.com/grafana-community/helm-charts/tree/main/charts/grafana#sidecar-for-dashboards), no chart do Grafana: a anotação e as opções usadas aqui.
