# 0103 — Os guardrails da IA ficam no código, e não só na instrução

**Status:** aceita · **Domínio:** Segurança · AIOps · **Data:** 27/12/2026 · **Fase:** 5 · **Validação:** parcial. As permissões foram conferidas no cluster em 27/12: a conta do serviço lista deployments, pods e eventos, e não lista Secrets nem ConfigMaps. Em 28/12, a primeira análise com a OpenAI ficou dentro dos limites: 11 das 15 consultas e 25 s dos 5 min. Falta ver no cluster um limite ser atingido e a máscara agir: até aqui, só nos testes

> Substitui, na [0101](0101-openai-com-o-modelo-luna.md), a regra de mascarar os dados pessoais antes de saírem da AWS. E junta num lugar só os cuidados que estavam espalhados da [0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md) à [0102](0102-a-ia-grava-cada-passo-e-o-portal-vem-depois.md).

## Contexto

O auxiliar lê logs, métricas e o cluster, e manda parte disso para a OpenAI, às 3h da manhã, sem ninguém olhando. São três riscos: um dado que não devia sair, um texto malicioso num log que engane a IA, e um gasto sem fim.

A 0101 mandava mascarar todo dado pessoal antes do envio. O usuário questionou até onde isso vale a pena: os agentes dos desenvolvedores já acessam o ambiente, e o dado escondido pode ser justamente a pista. Em 27/12, medimos 18.540 linhas de log, de 24 h: nenhum e-mail, CPF, telefone ou senha.

## Decisão

**O que precisa valer sempre é garantido por permissão ou por código.** A instrução dada à IA ajuda, mas não conta como trava: ela pode falhar.

```
fontes → tira senha e token → IA analisa o resto → mensagem → tira e-mail → Slack e tabela
```

| Cuidado | Quem garante | Situação |
|---|---|---|
| Só lê o cluster: lista deployments, pods e eventos, só no namespace dos serviços. Não alcança os Secrets | Permissão do Kubernetes | No ar |
| Na AWS, só alcança a própria fila e a própria tabela | Role da AWS | No ar |
| O pod roda sem root, sem privilégios e sem gravar no disco | Chart base | No ar |
| O endereço do Slack e a chave da OpenAI ficam no Secrets Manager, fora do Git e dos logs | External Secrets e código | No ar |
| A IA não acessa nada: ela pede uma consulta, e o nosso código a faz | Código | No ar |
| Até 15 consultas e 5 min por análise | Código | No ar |
| Senha, token e chave viram `[segredo]` antes de sair da AWS | Código | No ar |
| E-mail vira `[e-mail]` antes do Slack e da tabela | Código | No ar |
| A conversa não fica guardada na OpenAI para consulta (`store: false`) | Código | No ar |
| O prejuízo máximo é o crédito de US$ 5, sem recarga automática, com aviso aos US$ 4 | Conta da OpenAI e código | O aviso, no ar; a recarga se confere na conta da OpenAI |
| Texto de log é dado, e não ordem | Instrução | No ar |
| Hipótese com evidência, e o direito de dizer "não sei" | Instrução, e o analista confere | No ar |

> 28/12/2026 — a recomendação de solução ([0099](0099-perguntas-fixas-e-depois-a-ia-livre.md)) ganhou uma trava no código. Ela só sai com confiança alta ou média, com algo a confirmar antes e **sem comando nem link:** a correção vai por PR. No mesmo dia, um alerta falso com o serviço saudável terminou sem hipótese e sem recomendação.
>
> A trava não segura uma má ideia escrita em português, como "apague a fila". E em "Confirme antes" e "O que conferir", não mexer em nada é só instrução. Falta ver uma recomendação sair, o que pede uma falha real.
>
> 28/12/2026 — com a recomendação em duas partes ([0099](0099-perguntas-fixas-e-depois-a-ia-livre.md)), a IA pode sugerir reverter um PR, e a trava cresceu. O código joga fora a recomendação inteira se ela citar um PR que não estava nos fatos ou mandar reverter um que ela mesma não apontou como causa. O nome e o link do PR são escritos pelo código. Quem reverte é sempre uma pessoa.

> 28/12/2026 — **a máscara do e-mail escondia o que não era e-mail.** Ela estragava o registro dos PRs na tabela e trocava versões, como `cd.yml@v3.0.0`, por `[e-mail]`. Corrigido no mesmo dia ([desafio 0054](../desafios/0054-mascara-do-email-quebra-o-registro.md)). Risco aceito: um e-mail cortado bem no meio de um domínio que começa com `v` e número, como `maria@v8`, apareceria.

> 28/12/2026 — na AWS, a role vai alcançar mais do que a fila e a tabela: também lê o histórico de mudanças da conta, as medidas do CloudWatch e o estado dos dois bancos ([0107](0107-a-ia-le-a-aws-pela-role-do-pod.md)).

## Por que assim

- **Limitar o acesso protege mais do que mascarar.** O que o serviço não consegue ler não vaza. A máscara é a rede de segurança para o que escapar no texto de um erro

> 27/12/2026 — a máscara de segredos foi rediscutida e **fica, como segunda proteção.** O usuário apontou que a causa está na aplicação que escreve o segredo no log, e não na falta de máscara. A causa foi corrigida no `ngo-service` ([desafio 0051](../desafios/0051-senha-do-banco-no-texto-do-erro.md)). A máscara cobre o próximo descuido e os textos que não são nossos, como os eventos do Kubernetes. Mascarar no Collector, o que limparia também o Loki e o Datadog, fica para o refinamento: o suporte a logs ainda é *alpha*.

- **A senha sai antes, porque o valor dela nunca é a pista.** Basta a IA saber que a senha foi recusada
- **O e-mail sai só no fim, porque ele pode ser a pista.** Um cadastro que falha por um e-mail mal escrito só se explica vendo o e-mail
- **O nome de role e o IP interno ficam.** Foi o nome da role que explicou o erro do `volunteer-service` em 24/12 ([desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md))

## Alternativas descartadas

**Mascarar todo dado pessoal antes da IA,** a regra da 0101. Protege contra algo que não apareceu nos nossos logs, e pode esconder a pista.

**Só pedir à IA que não mostre.** Um texto num log pode convencê-la a ignorar o pedido.

**Nenhuma máscara.** Uma senha no texto de um erro iria para a OpenAI e para o Slack.

**Uma biblioteca que reconhece nomes de pessoas.** É pesada e erra, e nenhum serviço nosso escreve nomes no log.

## Consequências

- **Um dado pessoal que apareça num log chega à OpenAI,** que pode guardar registros por [até 30 dias](https://developers.openai.com/api/docs/guides/your-data), mesmo com `store: false`. Aqui os dados são de teste. Com doadores reais, esta decisão precisa ser revista, por causa da LGPD
- **Um nome solto numa frase chega também ao Slack**
- **O filtro reconhece formatos conhecidos.** Uma senha num formato estranho passaria

## O que esta decisão não resolve

- **Provar que o filtro não deixa passar nada.** Os testes cobrem os formatos que conhecemos
- **Para onde o pod pode falar.** Nenhuma regra de rede limita os endereços: hoje, quem limita é o código
- **Um reforço da segurança,** que o usuário quer discutir na etapa de refinamento

## Onde aprofundar

- [*LLM01: Prompt Injection*](https://genai.owasp.org/llmrisk/llm01-prompt-injection/), da OWASP: por que a instrução sozinha não segura a IA.
- [*Your data*](https://developers.openai.com/api/docs/guides/your-data), na OpenAI: o que é guardado, por quanto tempo e como reduzir.
