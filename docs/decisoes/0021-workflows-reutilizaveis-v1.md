# 0021 — Os workflows reutilizáveis na v1.0.0: por subdiretório, com a versão do código e publicação opcional

**Status:** aceita · **Domínio:** CI/CD · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

## Contexto

Os workflows foram copiados do ToggleMaster na `v2.4.0` ([0002](0002-base-do-togglemaster-copiada-para-a-org.md)). Lá, cada serviço tinha o próprio repositório, e tudo rodava na raiz. Aqui os quatro serviços moram juntos ([0001](0001-servicos-juntos-plataforma-separada.md)).

Testados contra o código atual, eles mostraram mais três problemas:

- Os padrões eram Go 1.21 e Python 3.9, e a [0006](0006-go-1-27-python-3-13.md) adotou 1.27 e 3.13
- A action do Gosec roda Go 1.26 e aprova código Go 1.27 sem analisar nada ([desafio 0005](../desafios/0005-gosec-aprova-sem-analisar.md))
- A `trivy-action` guarda a configuração de cada chamada em `trivy_envs.txt`, e não grava o que for igual ao padrão. Uma segunda chamada no mesmo job herdaria o formato e a saída da primeira

Ainda não existem ECR, papel de CI nem bucket de relatórios na AWS.

## Decisão

Na `v1.0.0` do `reusable-workflows`, primeira tag de uma série nova nesta organização:

- **`working-directory`:** build, testes, lint, SAST, SCA e contexto do Docker rodam na pasta do serviço. O Gitleaks é a exceção e varre o repositório inteiro
- **Versão:** a do Go vem do `go.mod` (`go-version-file`), e o input `go-version` sai. O Python tem padrão `3.13`
- **Gosec** por `go install`, na `v2.30.0`, com o Go do próprio serviço
- **Trivy** instalado pela `setup-trivy` e chamado pela linha de comando, fixo na `v0.76.2`
- **Cache** do build no GitHub Actions (`type=gha`), com escopo por serviço, como previa a [0005](0005-imagens-minimas-com-cache.md)
- **`publish`** (padrão `true`): com `false`, a imagem é construída e escaneada sem acessar a AWS
- **`cd`:** o repositório GitOps padrão passa a ser o `solidarytech-gitops`

## Alternativas descartadas

**Gitleaks só na pasta do serviço.** Os arquivos da raiz, como o `docker-compose.yml`, não seriam varridos por ninguém.

**Manter o input `go-version` com o padrão novo.** Seriam duas fontes da versão, livres para divergir.

**O Gosec pela action, ou a `v2.29.0` por `go install`.** A action não analisa nada. A `v2.29.0` analisa, mas sem as informações de tipo do Go 1.27.

**A `trivy-action` duas vezes no mesmo job.** O gate herdaria a configuração do relatório.

**Exigir o papel de CI e deixar a esteira falhar até o bootstrap.** A `main` ficaria vermelha por semanas. Pular o push em silêncio quando o secret faltasse esconderia um erro de configuração. Com `publish`, a escolha fica explícita no caller.

**Continuar a numeração do ToggleMaster (`v3.0.0`).** A escolha foi recomeçar a série na organização nova.

## Consequências

- Cada serviço tem um caller próprio, com filtro de caminho e um grupo de concorrência que inclui o nome do workflow. Sem isso, o CI de um serviço cancelaria o dos outros
- Até o bootstrap, os callers usam `publish: false` e `reports-bucket` vazio
- O Gosec passa a achar os problemas reais do `donation-service`, como o servidor HTTP sem timeout. Eles não bloqueiam e vão para o DefectDojo
- A troca do Trivy da `v0.70.0` para a `v0.76.2` pode mudar o que ele acusa
- Os workflows de Terraform continuam os do ToggleMaster até a frente de IaC

## O que esta decisão não resolve

- O CD de cada serviço, que depende do GitOps
- Os workflows de Terraform
- Um ruleset com checks obrigatórios, que precisa conviver com o filtro de caminho

> 28/12/2026 — respondido em parte. A `main` do `solidarytech-microservices` agora **só recebe mudança por PR,** e ninguém pode apagá-la nem reescrever o histórico: até aqui, um envio direto que passasse nos testes ia para produção. **Os testes não são obrigatórios para o merge.** Num PR que não toca em nenhum serviço, o filtro de caminho impede o teste de rodar, e o GitHub esperaria por ele para sempre. Quem segura um teste vermelho é a esteira: ela roda de novo na `main` e não publica a imagem. Uma checagem única, que rode em todo PR, fica para o refinamento.

- Guardar em cache a base de vulnerabilidades do Trivy entre execuções

## Onde aprofundar

O [`README` do `reusable-workflows`](https://github.com/fiap-hackathon-dclt/reusable-workflows) e a documentação do [`go-ci`](https://github.com/fiap-hackathon-dclt/reusable-workflows/tree/main/docs/go-ci).
