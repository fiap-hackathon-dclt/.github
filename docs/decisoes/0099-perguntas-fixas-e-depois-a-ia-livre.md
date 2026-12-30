# 0099 — A investigação tem perguntas fixas e, depois, a IA livre

**Status:** aceita · **Domínio:** AIOps · Observabilidade · **Data:** 27/12/2026 · **Fase:** 5 · **Validação:** validada em 30/12. Em 28/12, com um alerta falso e o serviço saudável, a IA fez 11 consultas em 25 s e respondeu que não achou a causa. As evidências que citou batem com os dados gravados. Os traces, o GitHub e a AWS já entraram. No mesmo dia, em dois alertas falsos, ela avaliou certo os três PRs que recebeu. Em 30/12, na falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)), apontou os dois PRs certos com uma consulta livre só

## Contexto

A [0098](0098-auxiliar-de-diagnostico-com-ia-para-sev1-e-sev2.md) criou o auxiliar. Falta dizer como ele investiga, o que pode ler e o que entrega.

A [0032](0032-copiloto-de-troubleshooting-com-ia.md) preferia um fluxo fixo, com uma pergunta só ao modelo. O usuário imaginou mais: uma IA que consulta o que precisar para ligar o problema à causa.

## Decisão

**1. As perguntas de sempre, pelo código, sem gastar tokens:**
- Qual alerta disparou, e desde quando?
- O que mudou na última hora: deploy, Terraform ou AWS?
- Quais erros apareceram nos logs?
- Em que ponto o trace quebra?
- Como estão os pods e os serviços vizinhos?

**2. A investigação livre.** A IA recebe esse resumo, levanta hipóteses e consulta o que precisar para confirmar ou descartar cada uma.

> 27/12/2026 — o que ela pode pedir. **Nas métricas, escreve a consulta que quiser:** o Thanos tem 2.729 métricas, só 15 são das nossas aplicações, e um cardápio pronto só responderia o que nós previmos. **Nos logs e no cluster, só preenche campos,** como serviço, período e palavra, e o código monta a consulta. Nos três casos o código corta a resposta grande e avisa a IA: uma consulta ampla às métricas do namespace devolveu 872 KB, mais que uma análise inteira. Foram descartadas a opção só com consultas prontas e a toda livre.
>
> A consulta de métricas tem uma trava, aprovada no mesmo dia: precisa dizer o nome da métrica ou filtrar pelo namespace dos serviços. Sem isso, uma consulta como `{__name__=~".+"}` abriria todas as séries do cluster no meio de um incidente.
>
> 28/12/2026 — nos logs, o período tem começo **e fim** desde a primeira versão no ar. A busca devolve só as linhas mais novas: sem escolher o fim, a IA nunca veria o começo de um problema longo.

**O que ele lê:**

| Fonte | Para quê |
|---|---|
| **Prometheus e Thanos** | Tráfego, erro, latência e CPU |
| **Loki** | Os logs das últimas 24 h |
| **Cluster** | Pods, reinícios e eventos, sem acesso aos Secrets |
| **GitHub** | Deploys, Terraform, ADRs e desafios. Os repositórios são públicos, e não precisa de senha |
| **AWS** | O que mudou na conta, e o estado do banco e da fila |
| **Datadog, opcional** | Os traces, que só existem lá |

> 28/12/2026 — o GitHub entrou ([microservices#28](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/28)), com pergunta fixa e consulta livre, sem senha:
>
> - **Em todo alerta:** o que entrou na `main` do gitops, do iac e do microservices, e as execuções do Terraform, desde 1 h antes.
> - **Quando a IA pede:** as linhas alteradas de uma mudança. Só abre o que está na `main`, porque o GitHub entrega sem senha até o commit de um PR que qualquer pessoa abriu.
> - **O limite é de 60 pedidos por hora.** Uma análise gasta 4, e cada mudança aberta, mais 2.
> - **As ADRs e os desafios ficam de fora por enquanto.** Com eles, a falha provocada mediria se a IA acha a resposta escrita, e não se ela investiga.
>
> No alerta de teste das 13h04, a mensagem trouxe as quatro mudanças da última hora. A IA abriu duas delas e concluiu certo que só mexiam no próprio `aiops-service`. Ela também errou uma unidade ([desafio 0053](../desafios/0053-ia-troca-total-por-minuto.md)).
>
> 28/12/2026 — a pedido do usuário, **toda análise avalia os PRs recentes** ([microservices#31](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/31)), porque mudança é o que mais causa problema. Até aqui, abrir um PR era escolha da IA: em três alertas de teste, ela abriu 2 de 4, 1 de 2 e nenhum de 3.
>
> - **O código abre os PRs antes de chamar a IA:** até 3 desde 1 h antes do alerta, com os do serviço do alerta primeiro, e o da versão que está no ar, mesmo antiga. Ligar uma opção hoje pode acordar um defeito de dias atrás.
> - **Ela dá um parecer de cada um:** causa, sem relação ou não dá para dizer. Se esquecer algum, o código cobra uma vez, e o que faltar sai como "não analisado".
> - **O custo:** cada análise passa de 4 para até 8 pedidos ao GitHub, e gastou cerca de US$ 0,003 nos dois testes.
>
> Foram descartadas a opção de só pedir na instrução, que ela pode não seguir, e a de recusar o diagnóstico até ela abrir todos, que gastaria tempo no meio de um incidente.
>
> 30/12/2026 — **a janela dos PRs passou de 1 h para 7 dias, e o limite, de 3 para 5** ([microservices#38](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/38)). Foi decisão do usuário, porque acontece muito de uma mudança degradar aos poucos. Com 1 h, ela já teria saído da lista quando o alerta tocasse.
>
> A conta usou o histórico de 16 a 30/12, com um alerta simulado por hora, das 9h às 19h. Das mudanças feitas no `donation-service` nos 7 dias anteriores, a IA abriria:
>
> | Janela | Limite | Mudanças vistas |
> |---|---|---|
> | 1 h | 3 PRs | 2% |
> | 24 h | 3 PRs | 17% |
> | **7 dias** | **5 PRs** | **97%** |
> | 7 dias | 8 PRs | 100% |
>
> - **Os PRs da última hora vêm primeiro,** e os mais antigos ocupam as vagas que sobram. O da versão que está no ar continua entrando.
> - **As mudanças na AWS e no Terraform** continuam com 1 h.
> - **O custo:** cada análise passa a gastar de 4 a 10 pedidos ao GitHub. Nos dois alertas de teste com a janela nova, levou 27 s e 49 s, e custou US$ 0,0041 e US$ 0,0066.

**Os limites:**

| Limite | Valor | Quando chega nele |
|---|---|---|
| Consultas livres | 15 por análise | Entrega o que achou até ali |
| Tempo | 5 min por análise | Entrega o que achou até ali |
| O mesmo alerta | 1 vez por hora | Não analisa de novo. Um alerta diferente sempre é analisado |

**A mensagem no Slack,** no formato aprovado, com os números do [desafio 0032](../desafios/0032-get-donations-sem-paginacao.md):

> **Diagnóstico: `donation-service`, lentidão no `GET /donations`**
>
> **Hipótese** (confiança alta): a rota devolve a tabela inteira, e a tabela cresceu o dia todo.
>
> **Evidências:** às 9h, 232 doações e 8 ms (p95). Às 19h, 5.596 doações e 106 ms. O `POST` ficou entre 5 e 9 ms.
>
> **O que fazer:** devolver a lista em páginas. Aumentar a CPU só alivia.
>
> **O que não consegui ver:** nada relevante ficou de fora.
>
> *Quem confirma o diagnóstico é o analista.*

> 27/12/2026 — **uma mensagem só,** com a hipótese em cima e os fatos embaixo, em vez de uma para cada passo. Sem a IA, por falta de chave ou com a OpenAI fora, ela sai só com os fatos e diz o motivo.
>
> 28/12/2026 — a pedido do usuário, a IA passa a **recomendar uma solução,** deixando claro que não é certeza ([microservices#27](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/27)). "O que fazer" deu lugar a duas linhas: "Confirme antes" e "Recomendação da IA, não é certeza", que diz como resolver e qual é o risco. Sem confiança alta ou média, sai só "O que conferir". As travas estão na [0103](0103-os-guardrails-da-ia-ficam-no-codigo.md).
>
> 28/12/2026 — a pedido do usuário, **o detalhe só sai quando interessa** ([microservices#29](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/29)). Num alarme falso, a lista de deploys e os avisos do cluster só poluíam.
>
> - **A IA ganhou a resposta "alarme falso",** separada de "não achei a causa". Antes, as duas eram a mesma, e a mensagem resumiria também uma falha real que ela não explicou.
> - **São duas travas para resumir:** a IA diz que é alarme falso, e o código não vê erro, lentidão, queda de tráfego, pod com problema nem Terraform que falhou. Sem as métricas, nada é resumido.
> - **Os assuntos seguem separados,** um por linha. Juntar tudo numa linha "Verificado" foi descartado pelo usuário, porque embola do mesmo jeito.
> - **As evidências só saem com uma hipótese.** Ficam sempre na tabela, por 1 ano.
>
> No alerta de teste das 14h, a IA consultou a sonda, respondeu "Parece alarme falso", e a mensagem saiu com 952 letras. No teste das 13h04, no formato antigo, foram 2.139. O Datadog não respondeu a uma das perguntas em 10 s, e a análise seguiu e avisou.
>
> 28/12/2026 — a pedido do usuário, **a recomendação vem em duas partes** ([microservices#31](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/31)): "Agora", o que fazer para a falha parar, como reverter um PR, e "Depois, com calma", o trecho a corrigir. Nenhuma saiu ainda, porque os dois testes foram com alerta falso. A prova é a falha provocada ([0108](0108-falha-escondida-numa-funcionalidade-com-flag.md)).
>
> 30/12/2026 — a pedido do usuário, **a mensagem só descreve o PR que é a causa ou pode ser** ([microservices#39](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/39)). Com a janela de 7 dias, ela listava até 6 PRs, quase todos "sem relação".
>
> - **Os que a IA descartou viram uma contagem,** em toda mensagem, e não só no alarme falso.
> - **O que ninguém analisou sai com o link,** como "sem análise", no lugar do antigo "não analisado". Ele não pode passar por "sem relação".
> - **O PR grande, que chegou cortado à IA,** é contado como "só em parte".
> - **O parecer e o motivo de cada um** ficam na tabela, por 1 ano.
>
> No alerta de teste das 18h02, saiu: "a IA analisou 5 (1 só em parte) e não achou relação com o problema". Falta ver, numa falha real, a mensagem com um PR descrito.

**As três regras da mensagem:** toda hipótese vem com evidência, ela pode dizer "não sei", e ela diz o que não conseguiu consultar.

## Por que assim

O caso do `volunteer-service` em 24/12 ([desafio 0044](../desafios/0044-permissao-certa-e-acesso-negado.md)) mostra o papel de cada passo:

- **Só o primeiro passo diria "foi o deploy",** e talvez sugerisse um rollback sem necessidade. Os erros começaram junto com ele
- **O segundo acharia a permissão na AWS,** trocada 34 s depois do deploy. Era só esperar
- **Só o segundo passo** começaria cada análise do zero, mais cara e menos previsível

## Alternativas descartadas

**Só o fluxo fixo, como na 0032.** Previsível e barato, mas não vai atrás de uma pista que ninguém previu.

**Só a IA livre.** Gastaria tokens para descobrir o que o código já sabe perguntar.

**O Grafana como fonte.** Ele mostra dados que já vêm do Prometheus, do Thanos e do Loki.

**O PagerDuty como fonte.** Ele diz quem foi chamado, e isso não ajuda a achar a causa.

## Consequências

- **Sem o Datadog, a análise sai sem os traces,** e a mensagem avisa. O nosso cluster não guarda nenhum
- **Um texto malicioso num log pode enganar a IA** (0032). O estrago fica limitado: ela só lê, não vê os Secrets, e a hipótese passa por uma pessoa
- **Os limites são um ponto de partida,** e não uma medição. Ficam como configuração
- **As fontes entram aos poucos:** primeiro as do cluster, depois o GitHub e a AWS, e o Datadog por último

  > 28/12/2026 — a ordem mudou: o Datadog passa na frente do GitHub e da AWS.

## O que esta decisão não resolve

- **Como ler o Datadog:** pela API ou pelo MCP Server, a preferência da 0032

  > 28/12/2026 — pela API, com uma chave que só lê traces ([0105](0105-a-ia-le-os-traces-pela-api-do-datadog.md)).

- **As permissões exatas de leitura** no cluster e na AWS

  > 28/12/2026 — na AWS, são três, só de leitura ([0107](0107-a-ia-le-a-aws-pela-role-do-pod.md)). No cluster, estão na [0103](0103-os-guardrails-da-ia-ficam-no-codigo.md).

- **As instruções que o modelo recebe**

## Onde aprofundar

- [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents), da Anthropic: a diferença entre um fluxo fixo e um agente, e quando cada um vale a pena.
- [*LLM01: Prompt Injection*](https://genai.owasp.org/llmrisk/llm01-prompt-injection/), da OWASP: como um texto lido pelo modelo vira instrução.
