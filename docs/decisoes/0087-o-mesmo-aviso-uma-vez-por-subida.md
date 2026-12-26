# 0087 — O mesmo aviso chega uma vez por subida, e não a cada 4 horas

**Status:** aceita · **Domínio:** ITSM · SRE · Observabilidade · **Data:** 26/12/2026 · **Fase:** 5 · **Validação:** não validada

> Responde o alerta que fecha e reabre, em aberto na [0080](0080-cada-alerta-tem-um-papel-chamar-ou-informar.md) e na [0086](0086-carencia-na-sonda-e-nao-existe-mais-curto-no-dns.md).

## Contexto

Às 19h15 de 24/12 (Brasília), a lentidão do `donation-service` consumiu metade do budget do mês, e o alerta disparou. A correção entrou na manhã seguinte ([0077](0077-get-donations-paginado-por-marcador.md)). Mas a conta soma 30 dias: em 26/12, ele continuava disparado, com 70% consumidos e nada novo para contar.

Com o Slack ligado, a mesma mensagem chegaria de novo por três caminhos:

- **O relógio.** No padrão, o Grafana [repete a cada 4 h](https://grafana.com/docs/grafana/latest/alerting/fundamentals/notifications/group-alert-notifications/#repeat-interval) o que continua disparado
- **A subida.** O ambiente é recriado toda manhã, e o Grafana nasce sem lembrar o que já avisou. Em 26/12, o alerta disparou 31 s depois de ele subir
- **A mudança na regra.** O Grafana [zera o estado](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/) do alerta alterado, que fecha e dispara de novo

Quem recebe a mesma mensagem várias vezes por dia para de ler o canal e perde a que importa.

## Decisão

| # | Decisão | Onde |
|---|---|---|
| **K1** | **Os 6 alertas de SLO avisam uma vez por subida.** O intervalo de repetição passa de 4 para 24 h | Regra de notificação do Grafana, para o papel `informar` |
| **K2** | **Alerta que chama não se altera enquanto está disparado.** É uma regra de trabalho, sem código: primeiro se fecha o incidente, depois se mergeia | Revisão do PR, no Grafana e no Datadog |

As duas sondas chamam, e por isso ficam com o intervalo padrão.

## Por que assim

Quantas mensagens esse alerta teria gerado, pelos horários em que o Grafana esteve no ar:

| Opção | Em 24 e 25/12 | A cada dia seguinte |
|---|---|---|
| Padrão, a cada 4 h | 4 | 3 ou 4 |
| **Uma por subida** | **2** | **1** |
| Só quando cruza os 50% | 1 | nenhuma |
| Grafana com memória, a cada 5 dias | 1 | nenhuma, com um lembrete a cada 5 dias |

- **O lembrete da manhã é útil.** A mensagem traz o número do dia: "a lentidão já consumiu 70% do budget". SLO é assunto de analisar, e não de agir na hora
- **24 h cobrem o dia.** O ambiente fica no ar de 11 a 13 h por vez. Se ficar ligado direto, será uma mensagem por dia
- **Aviso novo não espera.** O intervalo só vale para o que já foi avisado. Quando o budget cruza os 50%, a mensagem sai na hora
- **A K2 protege o incidente aberto.** Alterada durante um SEV1, a sonda do caminho fecharia e levaria de 2 a 3 min para disparar de novo. O PagerDuty poderia registrar dois incidentes curtos no lugar de um, e o MTTR sairia errado
- **A K2 não vale para os de SLO.** Eles podem ficar disparados por dias, e a regra travaria qualquer ajuste neles

## Alternativas descartadas

**Ficar com o padrão.** Não pede nada, mas são 3 ou 4 mensagens iguais por dia.

**Avisar só quando cruza os 50%.** A consulta passaria a se comparar com a da hora anterior. Seria uma mensagem só. Mas, se ninguém a lesse, nada lembraria depois, e o alerta apareceria como resolvido com o budget ainda gasto.

**Dar memória ao Grafana,** com um banco fora do cluster. Resolveria a subida. Mas é um banco ligado dia e noite, para poupar uma mensagem por dia.

## Consequências

- **Nada muda até as notificações terem destino.** O intervalo entra junto com a configuração do Slack e do PagerDuty
- **Enquanto o budget passar de 50%, chega uma mensagem toda manhã**
- **A K2 depende de quem faz o merge.** Nada na esteira a impõe
- **Mudar um alerta não mexe nos outros.** Em 26/12, com o merge da carência da sonda, o Grafana zerou só o dela, e os outros 7 mantiveram o estado
- **Se o Grafana reiniciar no meio de uma falha,** a sonda dispara de novo, mas cai no mesmo incidente. A chave que ele manda ao PagerDuty [vem do grupo do alerta](https://github.com/grafana/alerting/blob/71374176ca7b14fab11169d68fe99b0c557f5414/receivers/pagerduty/v1/pagerduty.go#L149), e não do disparo
- **No Datadog, nada muda.** Lá a repetição é [opcional](https://docs.datadoghq.com/monitors/notify/#renotify), e os nossos monitores não a ligam

## O que esta decisão não resolve

- **O "resolvido" do Grafana pode atrasar até 5 min.** É o intervalo em que ele [procura mudanças](https://grafana.com/docs/grafana/latest/alerting/fundamentals/notifications/group-alert-notifications/#group-interval) para avisar. Num SEV1, esse atraso entra no MTTR. Fica para a etapa do destino das notificações

  > 26/12/2026 — esse atraso não entra mais no MTTR: a hora da volta sai das métricas, e não do alerta ([0091](0091-mttr-sai-do-registro-de-cada-incidente.md)).

- **O que acontece com um monitor do Datadog alterado enquanto está disparado.** Não ficou claro na documentação, e não foi testado. Por isso a K2 vale para as duas ferramentas
- **O incidente que ninguém fecha.** Ele fecha quando o monitor avisa que voltou ao normal, e esse aviso pode não chegar. Sem dado, a latência passa de vermelho a cinza ([0081](0081-sem-dado-contagem-vale-zero-e-latencia-fica-cinza.md)), e o destroy da noite apaga o monitor com o incidente aberto. Em 26/12, ficou para um refino futuro. Se o Terraform não disser nada, o PagerDuty [fecha sozinho depois de 4 h](https://github.com/PagerDuty/terraform-provider-pagerduty/blob/v3.38.0/pagerduty/resource_pagerduty_service.go#L152-L156), pouco para um SEV3, que espera a manhã ([0084](0084-severidade-por-impacto-e-urgencia.md))

  > 26/12/2026 — o SEV3 não abre mais incidente no PagerDuty ([0094](0094-pagerduty-recebe-so-o-que-toca.md)), e as 4 h ficam para SEV1 e SEV2.

## Onde aprofundar

- O [agrupamento e os intervalos](https://grafana.com/docs/grafana/latest/alerting/fundamentals/notifications/group-alert-notifications/) das notificações do Grafana, com exemplos no relógio.
- [*Alerting Principles*](https://response.pagerduty.com/oncall/alerting_principles/), no guia do PagerDuty: o que merece chamar alguém e o que pode ser só uma mensagem.
- [*Error Budget Policy*](https://sre.google/workbook/error-budget-policy/), no SRE Workbook: o que fazer quando o budget está acabando.
