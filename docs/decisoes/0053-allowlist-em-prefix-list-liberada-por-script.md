# 0053 — Allowlist numa prefix list da AWS, liberada por script e limpa no destroy

**Status:** aceita · **Domínio:** Segurança · IaC · GitOps · **Data:** 15/12/2026 · **Fase:** 5 · **Validação:** validada em 16/12. A A4 foi validada no destroy manual de 15/12, às 19:11 UTC. O job "Esvaziar a allowlist" removeu a única entrada, e o log mostrou só "1 entradas removidas.", sem nenhum IPv4. Os dois agendados que chegaram fora da madrugada, às 00:28 e às 01:36 UTC, foram barrados pelo guard, e a limpeza também não rodou. A A1, a A2 e a A3 foram validadas em 15/12. A lista `pl-0291706d105e28caa` nasceu vazia, com até 20 entradas. O script gravou a primeira entrada e, rodado de novo, não repetiu, depois da correção do `\r` no Git Bash ([desafio 0036](../desafios/0036-aws-cli-com-cr-no-git-bash.md)). O security group de entrada do ALB tem só duas regras, nas portas 80 e 443, ambas com origem na prefix list e nenhuma em `0.0.0.0/0`. Do IP liberado, a API responde 200. De seis servidores externos do check-host, em seis países, a porta 443 dá "Connection timed out"

> **16/12/2026 — complementada pela [0054](0054-trafego-sintetico-com-k6-no-fargate.md).** Nada desta decisão cai. A lista ganha mais uma origem de entrada: o `infra` grava o IP do NAT do dia, para o gerador de tráfego, e o remove no destroy. As pessoas continuam se liberando pelo script, e a limpeza continua esvaziando o resto. O IP do NAT aparece no log público da esteira, e essa exceção foi aceita (veja em "O que esta decisão não resolve"). O IP das pessoas continua fora do Git e dos logs.

## Contexto

A [0051](0051-exposicao-com-dominio-e-allowlist.md) decidiu versionar a lista de IPs liberados no gitops (E5). Liberar um IP seria um workflow que grava a lista no gitops com a deploy key do CD (E8).

Ao preparar o Ingress, apareceu o problema: **o `solidarytech-gitops` é público**. Os IPs residenciais da equipe ficariam visíveis para qualquer pessoa, inclusive no histórico do Git. Também não adianta mudar o workflow de lugar dentro do mesmo cenário. O log do Actions num repositório público é aberto, e o GitHub imprime as variáveis de cada passo antes de qualquer máscara. Tornar o repositório privado complicaria a entrega, que exige o repositório para a banca.

O AWS Load Balancer Controller aceita uma **prefix list gerenciada da AWS** no security group do ALB, pela anotação `security-group-prefix-lists`. Segundo a documentação, usando só essa anotação, sem `inbound-cidrs`, o controller não acrescenta o `0.0.0.0/0` padrão.

## Decisão

| # | Decisão |
|---|---|
| **A1** | **Prefix list `solidarytech-allowlist` no stage `foundation`**, com até 20 entradas. O Terraform cria a lista e ignora as entradas. Ela sobrevive ao destroy |
| **A2** | **O Ingress referencia a lista pelo ID**, na anotação `security-group-prefix-lists`, fixa no template do chart base. O ID não é segredo, e os IPs nunca entram no Git |
| **A3** | **Liberar um IP é rodar `scripts/liberar-ip.sh`** do `solidarytech-iac`, com a credencial da AWS de quem vai testar. O script descobre o IP, só adiciona e é idempotente. A descrição da entrada leva nome e data. Ele acha a lista pelo nome, tenta de novo uma vez se outra pessoa alterou a lista ao mesmo tempo e avisa quando ela enche |
| **A4** | **O destroy esvazia a lista** num job final, que roda mesmo se o destroy falhar e não imprime nenhum IP no log |

## Alternativas descartadas

**A lista no gitops (a 0051 como estava).** Os IPs ficariam públicos, para sempre no histórico.

**Um workflow num repositório privado, por OIDC.** Os colegas se liberariam sem credencial da AWS, mas exige mais peças: uma role OIDC, um repositório novo e o workflow. Fica como evolução sobre a mesma lista, se alguém precisar se liberar sozinho.

**O workflow no repositório público, com o IP mascarado.** O IP apareceria no log antes de a máscara valer.

**Tornar o gitops privado.** A banca precisa de acesso aos repositórios, e o Argo CD passaria a precisar de credencial.

**Uma entrada fixa por pessoa, trocada a cada execução.** A limpeza diária resolve os IPs velhos de todo mundo, sem o script precisar saber de quem é cada entrada.

## Consequências

- Nenhum IP vai para o Git nem para um log público. Quem alterou a lista fica registrado no CloudTrail
- Toda manhã a lista começa vazia, e ninguém alcança o ALB até alguém rodar o script
- Quem não tem credencial na conta da AWS depende de alguém que tenha
- As 20 entradas contam como 40 das 60 regras do security group, porque são duas portas, a 80 e a 443
- Não há tipo de cobrança para prefix list na API de preços da AWS: nenhum entre os 1.906 tipos de uso da VPC
- Uma exceção à regra "tudo pela esteira": o recurso é do Terraform, e só as entradas mudam fora dele, como dado de operação
- É mais um script local, o padrão que a [0040](0040-segredo-digitado-entra-pelo-github.md) evitou para segredos. Aqui o dado não é segredo, e a alternativa sem script exigiria um repositório privado
- Resolve um ponto que a 0051 deixou em aberto: os IPs antigos expiram a cada destroy

## O que esta decisão não resolve

- As noites sem destroy agendado ([desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md)): a lista fica com os IPs até o próximo destroy
- As entradas fixas para os health checks do Route 53 no failover do DR, que a limpeza apagaria. Uma saída é marcar essas entradas e poupá-las, na frente de DR
- O IP do NAT, para um gerador de carga dentro do cluster, na frente de SRE

  > **16/12/2026:** resolvido pela [0054](0054-trafego-sintetico-com-k6-no-fargate.md) e pela [0055](0055-trafego-sintetico-com-k6-num-pod-no-cluster.md). O `infra` grava o IP do NAT do dia na lista e o remove no destroy. O ID dessa entrada leva o IP ao log público da esteira: no apply, em todo plan com o ambiente ligado e no destroy ([desafio 0037](../desafios/0037-id-da-entrada-vaza-o-ip-do-nat.md)). A exceção foi aceita. O IP é da infraestrutura, muda a cada apply, só serve para tráfego que sai da VPC e já aparece para todo serviço externo que o cluster chama. A alternativa, tirar a entrada do Terraform e gravá-la por um job mascarado na esteira, foi descartada: seriam um job a mais e uma entrada fora do state para proteger um IP sem risco.
- Uma rede móvel com IP compartilhado (CGNAT) libera também outros clientes da operadora, como já registrado na 0051

## Onde aprofundar

As anotações de acesso do [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/) e as [cotas da VPC](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html), onde está a regra de contagem das prefix lists.
