# 0089 — A IA do Datadog vigia deploys e logs, e avisa sem chamar

**Status:** aceita · **Domínio:** ITSM · Observabilidade · SRE · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** parcial. Em 26/12, o [PR #36](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/36) criou os dois monitores, e os 17 estavam em OK. Em 30/12, na falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)), o de comportamento fora do normal disparou. Falta o de deploy com defeito

> **26/12/2026 — ampliada antes do código.** A primeira versão dizia que o Watchdog não tinha achado nada nesta conta. Tinha: em 24/12, percebeu sozinho a alta de erros do [desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md).
> - **O que mudou:** o segundo monitor da X1 cobre também erro e latência dos serviços, e não só os logs.
> - **O que continua:** o resto. A prova da X3 serve para os dois monitores.

## Contexto

O enunciado pede para ativar a IA da ferramenta de APM, "ex: *Watchdog* no Datadog", e detectar anomalias sozinha. Pede também que tudo apareça "operando na prática". E abre a frente de ITSM com uma frase maior: "Incidentes devem ser previstos antes de afetarem o doador".

Um monitor comum avisa quando um número passa do limite que nós escolhemos. O Watchdog aprende o normal sozinho e aponta o que fugiu dele. Em 24/12, às 19h16 (Brasília), percebeu a alta de erros na lista de voluntários, um dia antes de existir monitor de erro para ela. Só vimos o achado dois dias depois.

Cada recurso precisa de histórico, e um trial de 14 dias nasce vazio a cada troca ([0044](0044-conta-do-datadog-trocavel.md)):

| Recurso | Precisa de | Cabe? |
|---|---|---|
| [Latência e erro fora do normal](https://docs.datadoghq.com/watchdog/alerts/) | 2 semanas de histórico, segundo a documentação | Sim, na prática: o achado de 24/12 veio no primeiro dia de dados |
| [Deploy com defeito](https://docs.datadoghq.com/watchdog/faulty_deployment_detection/) | A versão em cada trace e alguns deploys anteriores | Sim. Os 4 serviços já mandam a versão |
| [Erro novo ou em alta nos logs](https://docs.datadoghq.com/watchdog/alerts/) | 24 h de logs e pelo menos 10 min de erro | Sim. Os nossos erros já chegam marcados como erro |

## Decisão

| # | Decisão |
|---|---|
| **X1** | **Dois monitores na stage `datadog`:** um para os deploys com defeito, outro para os erros nos logs. Valem para os 4 serviços |
| **X2** | **A IA avisa, mas não chama.** Os dois são SEV4 ([0084](0084-severidade-por-impacto-e-urgencia.md)): só mensagem no Slack. Quem chama continua sendo o monitor com limite |
| **X3** | **A prova é uma versão do `volunteer-service` com defeito no código,** que responde erro 500 em parte dos cadastros por mais de 10 min. Vai ao ar pela esteira e sai pelo Git, junto da falha provocada ([0082](0082-falha-provocada-depois-do-ciclo-de-itsm.md)) |
| **X4** | **A antecipação do incidente é explicada no relatório, com evidência.** Foi escolha do usuário: ao vivo, no vídeo, seria muito difícil de demonstrar |

### O que o relatório mostra sobre antecipar

| Como nos antecipamos | Evidência |
|---|---|
| **Alerta de budget:** avisa com metade do budget do mês gasta ([0062](0062-sete-alertas-do-slo-no-grafana.md)) | O caso de 24/12 ([desafio 0032](../desafios/0032-get-donations-sem-paginacao.md)). Avisou às 19h15, com 50,2% gastos, sem nenhum erro 5xx no `donation-service` e com a doação ainda entre 5 e 9 ms. A correção entrou na manhã seguinte, com o gasto em 90,5% |
| **Dois limites por monitor:** o aviso vem antes do crítico ([0078](0078-limiares-dos-doze-monitores.md)) | Os monitores no ar |
| **Watchdog:** percebe sozinho o que fugiu do normal, sem limite escrito por nós | O achado de 24/12, com o print guardado. Os erros já tinham começado, então é detecção, e não antecipação |

O relatório diz "antecipar", e não "prever". Nada disso adivinha a falha: só pega o sinal cedo.

## Por que assim

- **O Watchdog encontra, e o monitor comunica.** Sozinho, ele só registra o achado no Datadog. O de 24/12 ficou dois dias sem ninguém ver
- **Avisar sem chamar.** Ele acertou uma vez aqui, e um caso é pouco. Um alarme falso de madrugada custaria a confiança nos outros
- **O defeito fica no código.** O Watchdog compara versões, e a nossa é a tag da imagem. Mudar só uma configuração, como a tabela errada da 0082, não cria versão nova
- **No `volunteer-service`.** Ele não tem SLO, então a falha não gasta budget, e as doações continuam
- **O enunciado aceita o relatório.** A regra é "demonstrado no vídeo ou documentado no relatório", e a previsão não está na lista de cenas do vídeo

## Alternativas descartadas

**Um monitor de previsão na latência do `donation-service`.** Ele estende a tendência e avisa horas antes de ela passar do limite. No caso real de 24/12, não avisaria: às 13h30, a linha previa 43 ms para as 17h30, e o p95 foi de 95 ms. A latência não subiu em linha reta. Estava em 30 ms às 15h30 e em 85 às 16h, quando as chamadas começaram a passar da cota de CPU. A conta usou uma linha reta simples, porque o Datadog não devolve a projeção de um período passado.

**Um monitor de anomalia.** Aprende o normal de uma métrica com 3 h a 3 dias de dados. Com o tráfego constante do k6, um limite fixo faria o mesmo. É o plano B, se o Watchdog não apontar a versão com defeito.

**Só deixar o Watchdog ligado.** Ele acha, mas não avisa ninguém, como em 24/12.

**O Bits, a IA do Datadog que investiga alertas.** É o papel do microsserviço de AIOps ([0032](0032-copiloto-de-troubleshooting-com-ia.md)), a próxima frente.

## Consequências

- **O teste rende um incidente completo,** da detecção à recuperação, para o desenho do ciclo de vida. E mostra de uma vez a esteira, o deploy pelo Argo CD, o trace e os alertas, que o vídeo também cobra
- **Vale para qualquer deploy.** Se uma versão de verdade sair com defeito, o aviso já diz qual foi e em qual rota
- **As evidências têm prazo.** O que está no Datadog some com o trial. O caso de 24/12, no Thanos, some em 23/01, depois de 30 dias. Os prints precisam sair antes
- **São 17 monitores no Datadog,** e não 15

## O que esta decisão não resolve

- **Se o deploy com defeito vai ser marcado.** Em 24/12, o Datadog analisou por 1 hora a versão que falhou, com 43 erros em 61 chamadas, e não a marcou. A documentação dá dois motivos que servem: o erro passou em 5 min, e só havia uma versão anterior. A prova pede mais de 10 min de erro e mais deploys antes
- **Se o segundo monitor recebe o achado.** A busca é a mesma do modelo oficial do Datadog, mas o achado de 24/12 não apareceu na busca de eventos, que é o que o monitor escuta. Só a próxima falha vai dizer

  > 30/12/2026 — recebe. Às 10h02min12, ele avisou da alta de erros no `POST /donations`, quase 7 min depois do monitor com limite. Na falha que cresce aos poucos, o limite chegou antes.

- **Até quando dá para testar.** Os primeiros dados são de 24/12, e 14 dias dariam 07/01. Falta confirmar. Numa conta nova, os deploys anteriores começam do zero
- **Qual defeito pôr na versão.** Ele precisa passar nos testes da esteira e falhar só em parte das chamadas
- **A ligação do Datadog com o Slack** ([0083](0083-pagerduty-chama-e-slack-recebe-tudo.md)). Sem ela, o achado aparece só na tela
- **O post-mortem e a comunicação,** que fecham o ciclo pedido no enunciado: a próxima decisão de ITSM

  > 26/12/2026 — a comunicação está na [0090](0090-dashboard-de-negocio-no-grafana.md). O post-mortem fica para depois do AIOps ([0032](0032-copiloto-de-troubleshooting-com-ia.md)).

## Onde aprofundar

- [*Automatic Faulty Deployment Detection*](https://docs.datadoghq.com/watchdog/faulty_deployment_detection/), no Datadog: o que o Watchdog compara e quando ele não marca o deploy.
- [*Watchdog Alerts*](https://docs.datadoghq.com/watchdog/alerts/), no Datadog: o que ele observa e com quanto histórico.
- [*Forecasts Monitor*](https://docs.datadoghq.com/monitors/types/forecasts/), no Datadog: como a previsão funciona. O exemplo deles é um disco que enche, uma subida bem mais reta que a nossa.
