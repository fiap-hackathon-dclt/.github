# 0109 — Um dashboard de incidente no Datadog, como JSON exportado

**Status:** aceita · **Domínio:** Observabilidade · IaC · **Data:** 28/12/2026 · **Fase:** 5 · **Validação:** parcial. As consultas de métrica rodaram com os dados reais, numa hora sem erro e na falha do `volunteer-service` de 24/12. Falta ver a tela depois do apply

> É o primeiro dashboard no Datadog deste projeto. A fronteira da [0060](0060-o-alerta-nasce-onde-o-dado-mora.md) continua: SLO e budget ficam no Grafana.

## Contexto

Antes de ligar a trava da [0108](0108-falha-escondida-numa-funcionalidade-com-flag.md), o usuário pediu dashboards no Datadog para acompanhar a falha.

O Datadog já recebia os dados, mas só havia monitores. Acompanhar um incidente pediria abrir várias telas: monitores, traces e logs.

## Decisão

| # | Decisão |
|---|---|
| **D1** | **Uma tela só, focada no `donation-service`,** com 12 painéis lidos de cima para baixo, como cinco perguntas |
| **D2** | **Nada de SLO nem de budget nela.** O Datadog mostra o que está quebrando agora ([0060](0060-o-alerta-nasce-onde-o-dado-mora.md)) |
| **D3** | **O arquivo é o JSON da tela, lido pelo Terraform** na stage `datadog`. O usuário vai refinar a tela na interface |

| Pergunta | O que mostra |
|---|---|
| **1. Quebrou?** | Taxa de erro, respostas com erro, latência p95, doações aceitas por minuto e os monitores |
| **2. Desde quando?** | A taxa de erro com as linhas de SEV2 (5%) e SEV1 (10%), e as respostas por código |
| **3. Onde?** | As rotas do `donation-service` e os 4 serviços, com pedidos, erro e p95 dos últimos 5 minutos |
| **4. Por quê?** | Os logs de erro, com o motivo, e a versão no ar |
| **5. Espalhou?** | A fila: doações publicadas, processadas e as falhas de cada lado |

**Como mudar a tela:** editar no Datadog, exportar o JSON e trocar o arquivo por PR, no mesmo dia.

## Por que assim

- **A linha do erro usa a mesma janela de 5 minutos do alerta.** Com pontos de 1 minuto, ela cruzaria os limites em horas diferentes das do alerta
- **JSON, e não HCL,** pelo motivo da [0038 do ToggleMaster](https://github.com/fiap-tech-challenge-devops/.github/blob/main/docs/decisoes/0038-dashboard-de-performance-no-datadog.md): em HCL, cada ajuste feito na tela teria de ser reescrito à mão

**Quatro contas que enganam:**

| Conta | Por quê |
|---|---|
| `erros + total * 0`, nas tabelas | Sem erro no período, a coluna ficaria vazia. Com `default_zero`, apareceria uma linha extra "N/A" |
| A linha do erro depois do conserto | Leva uns 5 minutos para zerar, porque a janela ainda carrega os erros antigos. Quem mostra a volta na hora é o gráfico por código |
| As tabelas olham 5 minutos, e não o período da tela | Na falha de 24/12, a janela de 1 hora diluía o erro de 97% para 63%. Na trava, deixaria o serviço sem cor com o SEV1 aberto |
| Doações aceitas: a soma de 5 minutos dividida por 5 | A média por minuto pula o minuto sem nenhuma doação. Treze minutos depois do desligamento de 27/12, ela ainda mostrava 40 por minuto; a soma mostra 0. Em troca, o normal aparece um pouco abaixo do real, porque o último minuto ainda está chegando |

## Alternativas descartadas

**Uma tela geral dos 4 serviços, como a do ToggleMaster.** Boa para demonstração, mas sem a taxa de erro contra os limites nem os logs. Pode vir depois.

**As duas telas de uma vez.** Atrasaria a falha provocada.

**Ler os limites do `locals.tf` com `templatefile`.** O arquivo deixaria de ser o export da tela, e cada ajuste pediria repor as variáveis à mão.

## Consequências

- **Os limites, os níveis e a janela do `donation-service` ficam em dois lugares:** no `locals.tf` e no JSON. Mudou um, mude o outro
- **O destroy da noite apaga o dashboard,** e a subida seguinte o recria do Git, com outro link. Qualquer apply da stage durante o dia também desfaz o que não foi exportado
- **A notificação de mudanças na tela fica desligada.** Ela guarda o e-mail de quem recebe, e o plan de qualquer PR publicaria a diferença num comentário público

## O que esta decisão não resolve

- **A tela não mostra quando uma opção foi ligada.** Ligar a trava é configuração e não cria versão: a versão fica igual enquanto o erro sobe. Achar o PR é trabalho da IA ([0099](0099-perguntas-fixas-e-depois-a-ia-livre.md))
- **O refinamento da tela,** que o usuário vai fazer depois. Já anotado: a latência só aparece como número, sem gráfico no tempo

## Onde aprofundar

- [*Dashboards*](https://docs.datadoghq.com/dashboards/), no Datadog: tipos de painel, exportar e importar o JSON.
- [`datadog_dashboard_json`](https://registry.terraform.io/providers/DataDog/datadog/latest/docs/resources/dashboard_json), no registro do Terraform.
- [*Monitoring Distributed Systems*](https://sre.google/sre-book/monitoring-distributed-systems/), no livro de SRE do Google: os quatro sinais e a diferença entre sintoma e causa.
