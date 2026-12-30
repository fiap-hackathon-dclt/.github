# 0056 — O incidente fechou sozinho, e outro abriu na mesma hora

**Onde:** `solidarytech-iac/datadog/pagerduty.tf` · **Data:** 30/12/2026 · **Fase:** 5

## Sintoma

Na falha provocada de 30/12 ([0108](../decisoes/0108-falha-escondida-numa-funcionalidade-com-flag.md)), o serviço já tinha voltado quando o PagerDuty abriu um segundo incidente. O registro dele, em horário de Brasília:

| Hora | Incidente | O que houve |
|---|---|---|
| 9h56 | #17 | Aberto pelo Datadog, como SEV2 |
| 9h57 | #17 | Assumido no celular |
| 10h08 | #17 | **Fechado pelo Datadog** |
| 10h08 | #18 | **Aberto pelo Datadog, como SEV2** |
| 10h08 | #18 | Fechado à mão, no celular |

## Investigação

- **A falha tinha acabado.** O erro estava em 0% às 10h08min23, e os pods sem a trava, no ar desde as 10h03.
- **Na volta, o alerta desce um degrau de cada vez.** Às 10h07min23, o erro caiu de 10%, e o monitor passou de SEV1 para SEV2. Às 10h08min23, caiu de 5%, e o monitor se recuperou.
- **O aviso de SEV2 abre incidente mesmo na descida.** A mensagem do monitor chama o webhook `pagerduty-sev2` em todo aviso, sem olhar se o erro está subindo ou descendo.
- **O Datadog demora cerca de 1 min para entregar um aviso.** O workflow que acorda a IA escuta os mesmos avisos e começou 62, 61 e 63 s depois de cada um. O da descida começou às 10h08min26, 3 s **depois** da recuperação.
- **Para o PagerDuty, um código já fechado não reabre.** A [documentação](https://docs.pagerduty.com/developer/send-alert-event) diz que um novo pedido de abertura com o mesmo código cria outro incidente.

## Causa

**O certo:** a descida para SEV2 chamou o PagerDuty quando o #17 já estava fechado. Sem um incidente aberto com aquele código, ele criou o #18.

**O que não dá para afirmar é quem fechou o #17.** Há duas explicações:

- **Os avisos chegaram fora de ordem.** O "voltou" passou na frente do "caiu para SEV2", que era 1 min mais velho. Para isso, ele teria de sair em menos de 37 s, e os três avisos medidos levaram de 61 a 63 s.
- **A própria descida fechou.** Ao sair do crítico, o Datadog teria acionado também quem escuta a recuperação. A documentação descreve isso para uma condição parecida, a `is_alert_recovery`, mas não para a `is_recovery`, que é a nossa.

A solução serve para as duas, porque tira a descida do caminho.

**O que não deu para ver:** a hora exata de cada entrega. O registro do PagerDuty mostra só os minutos, e os envios do webhook não aparecem na busca de eventos do Datadog. A ordem vem do registro do PagerDuty, e o atraso, do workflow.

**O risco maior é o #18 não fechar sozinho.** Se a recuperação já tinha passado, não viria outra. De madrugada, o celular tocaria a cada 5 min, até 10 vezes, por um serviço que já voltou, e o incidente só fecharia sozinho em 4 h ([0094](../decisoes/0094-pagerduty-recebe-so-o-que-toca.md)).

## Solução

**No ar desde 30/12, 11h32, pelo [iac#58](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/58). Falta a prova numa falha real.** O monitor de erro ganha um [limite de recuperação](https://docs.datadoghq.com/monitors/guide/recovery-thresholds/) de 5%, igual ao do aviso. Depois de chegar a SEV1, ele só sai dali quando o erro cai a 5%, direto para o normal. A descida por SEV2, que chamava de novo, deixa de existir. Vale para os 4 serviços, que usam o mesmo código.

**O que foi descartado:** calar só o aviso da descida, com a condição `is_alert_to_warning` em volta da `is_warning`. A [documentação](https://docs.datadoghq.com/monitors/notify/variables/) diz que condições de estado não se combinam. O validador aceitou o texto, mas isso não prova o efeito, e o SEV2 poderia parar de tocar sem erro nenhum.

**O que a correção não cobre:** uma falha que dure menos que o atraso de 1 min. O aviso dela também poderia chegar depois da recuperação.

## Como verificar

Depois da correção, numa falha que chegue a SEV1 e volte, o registro do PagerDuty mostra um incidente só, fechado pela integração.
