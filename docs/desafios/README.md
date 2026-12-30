# Desafios

Problemas reais encontrados na construção da SolidaryTech, e como foram resolvidos. Centralizados aqui para o projeto inteiro: serviços, infraestrutura, GitOps e esteiras.

Um desafio conta **o que aconteceu**. Quando a solução envolve uma escolha entre alternativas, a escolha vira [ADR](../decisoes/), e o desafio aponta para ela.

## Formato

Um arquivo por desafio, em `NNNN-titulo-em-kebab.md`, numerado pela ordem de registro. O número nunca é reaproveitado.

Seções: **Sintoma · Investigação · Causa · Solução · Como verificar.** O sintoma vem com a evidência: a mensagem de erro, o log ou a saída do comando, como apareceu.

## Índice

| # | Desafio | Onde |
|---|---|---|
| [0001](0001-donation-service-nao-compila.md) | O `donation-service` entregue pelo curso não compila | `donation-service` |
| [0002](0002-psycopg2-sem-wheel-no-alpine.md) | O `psycopg2-binary` 2.9.5 não tem wheel para Python 3.13 no Alpine | `ngo-service` |
| [0003](0003-gunicorn-27-control-socket.md) | O gunicorn 27 tenta criar um socket de controle no home do usuário | `ngo-service`, `volunteer-service` |
| [0004](0004-erro-do-banco-some-do-log.md) | O erro de conexão com o banco some do log | `donation-service` |
| [0005](0005-gosec-aprova-sem-analisar.md) | O Gosec da action aprova código Go 1.27 sem analisar nada | `reusable-workflows` |
| [0006](0006-trivy-action-herda-configuracao.md) | A `trivy-action` herda a configuração de uma chamada para a outra no mesmo job | `reusable-workflows` |
| [0007](0007-lint-acha-doacao-zerada.md) | O lint achou um bug: o `GET /donations` podia devolver doação zerada | `donation-service` |
| [0008](0008-testes-python-morrem-no-import.md) | Os testes dos serviços Python morriam antes de começar | `ngo-service`, `volunteer-service` |
| [0009](0009-assert-dos-testes-viram-ruido-no-bandit.md) | Os `assert` dos testes viravam mais de 90% do relatório do Bandit | `reusable-workflows` |
| [0010](0010-exemplos-validavam-o-togglemaster.md) | Os exemplos dos módulos validavam o código do ToggleMaster, não o nosso | `terraform-aws-modules` |
| [0011](0011-trivy-do-plan-pula-regras-novas.md) | O Trivy do `terraform-plan` pula as regras mais novas sem reprovar | `reusable-workflows` |
| [0012](0012-sub-do-oidc-com-ids.md) | A role de plan não é assumida: a `sub` do token OIDC traz os IDs do repositório | `solidarytech-iac` |
| [0013](0013-ecr-e-trivy-discordam-da-severidade.md) | O ECR acusa CRITICAL num CVE que o gate do Trivy deixou passar | `ngo-service`, `volunteer-service` |
| [0014](0014-pip-install-fora-do-cache.md) | O `pip install` das imagens Python roda em todo build, apesar do cache | `ngo-service`, `volunteer-service` |
| [0015](0015-codigo-dos-modulos-sem-scan.md) | O código dos módulos não é escaneado em lugar nenhum | `terraform-aws-modules` |
| [0016](0016-rds-subiu-na-minor-padrao.md) | O RDS subiu no PostgreSQL 18.3, e não no 18.7 decidido | `solidarytech-iac` |
| [0017](0017-policy-do-karpenter-da-era-1-3.md) | A policy do Karpenter no módulo é da época da versão 1.3 | `terraform-aws-modules` |
| [0018](0018-destroy-agendado-nao-rodou.md) | O destroy agendado não rodou na madrugada de 03/12 | `solidarytech-iac` |
| [0019](0019-condicao-do-token-do-ecr-publico.md) | A role de plan não consegue o token do ECR público, mesmo com a permissão | `solidarytech-iac` |
| [0020](0020-deploy-keys-desligadas-na-org.md) | O GitHub recusa a deploy key do CD: organizações novas nascem com deploy keys desligadas | `solidarytech-iac` |
| [0021](0021-agendado-nunca-disparou-neste-repositorio.md) | O destroy agendado nunca disparou neste repositório, nem fora do minuto cheio | `solidarytech-iac` |
| [0022](0022-push-sem-evento-no-pr.md) | O push foi para um PR que já tinha sido mergeado | `solidarytech-iac` |
| [0023](0023-dependency-build-com-chart-lock-exige-repositorio.md) | Com o `Chart.lock` versionado, o `helm dependency build` exige o repositório cadastrado | `solidarytech-gitops` |
| [0024](0024-grafana-oomkilled-pelo-limite-de-memoria.md) | O Grafana morria na inicialização: o limite de memória estava abaixo do mínimo do próprio Grafana | `solidarytech-gitops` |
| [0025](0025-port-forward-nao-alcanca-o-collector.md) | O port-forward não alcançava o Collector: os receivers escutavam só no IP do pod | `solidarytech-gitops` |
| [0026](0026-volunteer-responde-500-para-ngo-id-invalido.md) | O `volunteer-service` responde 500 para um `ngo_id` que não é número | `solidarytech-microservices` |
| [0027](0027-service-instance-id-sobrescrito-no-fork.md) | Nos serviços Python, o `service.instance.id` vira um UUID, e não o nome do pod | `solidarytech-gitops` · `solidarytech-microservices` |
| [0028](0028-increase-zerado-em-contador-novo.md) | Num contador recém-criado, o `increase()` do Prometheus dá zero | `solidarytech-gitops` |
| [0029](0029-otel-go-do-togglemaster-reprova-no-lint.md) | O `otel.go` do ToggleMaster reprova no lint com o `otel` v1.48.0 | `solidarytech-microservices` |
| [0030](0030-merge-sem-execucao-durante-incidente-do-actions.md) | Merge sem execução da esteira durante um incidente do GitHub Actions | `solidarytech-microservices` |
| [0031](0031-ong-inexistente-aparece-como-erro-no-apm.md) | A doação para ONG inexistente aparece como erro no APM | `solidarytech-microservices` |
| [0032](0032-get-donations-sem-paginacao.md) | O `GET /donations` devolve a tabela inteira, sem paginação | `solidarytech-microservices` |
| [0033](0033-checkov-reprova-zona-e-certificado.md) | O Checkov reprova a zona do Route 53 e o certificado curinga | `solidarytech-iac` |
| [0034](0034-hostinger-nao-delega-subdominio.md) | A Hostinger não permite delegar um subdomínio com registros NS | DNS do domínio |
| [0035](0035-policy-do-lb-controller-desatualizada.md) | A policy do LB Controller herdada do ToggleMaster está desatualizada | `terraform-aws-modules` |
| [0036](0036-aws-cli-com-cr-no-git-bash.md) | No Git Bash do Windows, o AWS CLI devolve `\r` e quebra a conta do script | `solidarytech-iac` |
| [0037](0037-id-da-entrada-vaza-o-ip-do-nat.md) | O `sensitive()` esconde o `cidr` no plan, mas o ID da entrada leva o IP do NAT ao log público | `solidarytech-iac` |
| [0038](0038-chart-guardado-validado-como-outro-chart.md) | O CI validou o chart guardado do Thanos como outro chart, e a varredura leu os valores padrão | `solidarytech-gitops` |
| [0039](0039-ci-do-gitops-nao-confere-promql.md) | O CI do gitops aprova uma regra com PromQL quebrado | `solidarytech-gitops` |
| [0040](0040-deploy-derruba-requisicoes.md) | Cada deploy derruba requisições por alguns segundos | `solidarytech-gitops` |
| [0041](0041-mesma-consulta-duas-respostas.md) | A mesma consulta no Prometheus dá respostas diferentes: são duas réplicas | `solidarytech-gitops` |
| [0042](0042-histograma-do-banco-no-ngo-service.md) | O histograma do banco no `ngo-service` diz que toda consulta leva segundos | `solidarytech-microservices` |
| [0043](0043-lista-de-voluntarios-incompleta-sem-erro.md) | A lista de voluntários vem incompleta, sem nenhum erro | `solidarytech-microservices` |
| [0044](0044-permissao-certa-e-acesso-negado.md) | A role já tinha a permissão, e o acesso continuou negado por 4 min 33 s | `solidarytech-iac` |
| [0045](0045-composto-sem-estado.md) | O monitor composto nasceu sem estado, porque um dos dois nunca mediu nada | `solidarytech-iac` |
| [0046](0046-dns-guarda-o-nao-existe.md) | O nome da API já existia, e o cluster continuou ouvindo que não | `solidarytech-iac` · `solidarytech-gitops` |
| [0047](0047-validacao-falha-no-download-dos-modelos.md) | A validação falhou sem nada errado nos arquivos: o download dos modelos do Kubernetes falhou | `solidarytech-gitops` |
| [0048](0048-p95-estimado-por-faixas.md) | O p95 do Thanos saiu quase o dobro do real, porque entre 100 e 250 ms há uma faixa só | `solidarytech-microservices` · `solidarytech-gitops` |
| [0049](0049-grafico-do-alerta-chega-como-link.md) | O gráfico do alerta chega ao Slack como link. O excesso de links era a suspeita, e não bastou tirá-los | `solidarytech-iac` |
| [0050](0050-policy-da-fila-espera-o-topico-existir.md) | O plan não sabia se criava a policy da fila, porque ela citava um tópico que ainda não existia | `solidarytech-iac` |
| [0051](0051-senha-do-banco-no-texto-do-erro.md) | Com a `DATABASE_URL` mal escrita, o `ngo-service` escrevia a senha do banco no log | `solidarytech-microservices` |
| [0052](0052-workflow-do-datadog-nao-preenche-os-campos.md) | O workflow do Datadog mandou os nomes dos campos no lugar dos valores, porque a mensagem misturava as duas formas de preenchê-los | `solidarytech-iac` |
| [0053](0053-ia-troca-total-por-minuto.md) | A IA contou o total de 5 minutos e escreveu "por minuto", cinco vezes mais que o real | `solidarytech-microservices` |
| [0054](0054-mascara-do-email-quebra-o-registro.md) | A máscara do e-mail trocou um pedaço dos PRs e o registro da análise deixou de abrir, porque ela rodava depois da conversão para JSON | `solidarytech-microservices` |
| [0055](0055-nos-fixos-param-em-29-pods.md) | Os nós fixos aceitam 29 pods, mesmo com a delegação de prefixos ligada | `terraform-aws-modules`, `solidarytech-iac` |
| [0056](0056-segundo-incidente-depois-da-volta.md) | O incidente fechou sozinho, e outro abriu na mesma hora: na volta, a descida de SEV1 para SEV2 chamou o PagerDuty de novo | `solidarytech-iac` |
