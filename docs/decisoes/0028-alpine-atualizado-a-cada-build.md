# 0028 — As imagens Python atualizam os pacotes do Alpine a cada build

**Status:** aceita · **Domínio:** Segurança · CI/CD · **Data:** 01/12/2026 · **Fase:** 5 · **Validação:** em execução

## Contexto

Na primeira publicação no ECR, o scan acusou 1 CRITICAL (zlib) e 6 HIGH (openssl) nas imagens do `ngo-service` e do `volunteer-service` ([desafio 0013](../desafios/0013-ecr-e-trivy-discordam-da-severidade.md)). As correções já estavam no repositório do Alpine 3.24 (zlib `1.4-r0` desde 06/11, openssl `3.5.10-r0` desde 01/12). Mas a imagem oficial `python:3.13.18-alpine3.24`, cujo digest fixamos ([0007](0007-imagem-base-por-tag-e-digest.md)), não tinha sido reconstruída desde 12/11. Não havia digest mais novo para trocar.

O build tem cache por serviço ([0005](0005-imagens-minimas-com-cache.md)). Ele reaproveita uma camada enquanto a camada de baixo e o texto da instrução não mudam.

## Decisão

1. **O estágio final dos Dockerfiles Python roda `apk upgrade --no-cache`**, junto do `RUN` que já existia, antes do `USER`. Todos os pacotes, não só os afetados.
2. **O estágio final se chama `runtime` e é refeito a cada build.**
   - O `python-ci` ganha o input `no-cache-stages`, repassado como `no-cache-filters` ao `build-push-action` (`reusable-workflows` v2.1.0).
   - Os callers do `ngo-service` e do `volunteer-service` passam `runtime`.
   - Os outros estágios mantêm o comportamento de cache de antes.

Os serviços Go não mudam: a imagem distroless não tem gerenciador de pacotes.

## Alternativas descartadas

**Atualizar só os pacotes afetados** (`apk upgrade zlib libssl3 libcrypto3`). A lista cresceria a cada CVE novo, e seria fácil esquecer um pacote.

**Esperar a imagem oficial.** Ela não foi reconstruída nem com o zlib de 06/11, e não há prazo.

**`apk upgrade` com cache.** O texto da instrução nunca muda, então só o primeiro build executaria o upgrade. Os seguintes reaproveitariam a camada, congelada na data dele.

**Chave semanal por `ARG`.** Também invalida o cache, mas com até 7 dias de atraso e uma lógica de data na esteira, para economizar 2 a 3 segundos por build.

**Rebuild agendado, mesmo sem mudança no código.** Resolveria também o serviço parado, mas conflita com a tag igual ao SHA e com o ECR `IMMUTABLE` (seção "Tag da imagem" do [README do `reusable-workflows`](https://github.com/fiap-hackathon-dclt/reusable-workflows#tag-da-imagem)): o mesmo commit não pode ser republicado. Exigiria outro esquema de tag e promoção pelo CD.

## Consequências

- Cada build leva as correções do Alpine publicadas até aquele momento. O `apk upgrade` custou de 2,2 a 3,3 s nos builds medidos
- **O build deixa de ser reprodutível nos pacotes do sistema.** O mesmo commit, construído em dias diferentes, pode trazer versões diferentes. A rastreabilidade se mantém, porque a imagem escaneada pelo gate é a publicada, com o SHA como tag
- A imagem cresceu 3,25 MB comprimidos: as versões antigas continuam na camada da imagem base. Somem quando a imagem oficial for reconstruída e o digest for trocado
- No ECR, a camada do estágio final deixa de ser compartilhada entre imagens. O custo é desprezível nos volumes do projeto

## O que esta decisão não resolve

- **O serviço parado.** Sem commit, não há build, e a imagem em produção envelhece. O scan básico do ECR só olha a imagem no push; o contínuo é o do Amazon Inspector, que é pago

  > **01/12/2026: decidido não tratar.** Foram avaliados três caminhos:
  > - um scan semanal agendado das imagens no ECR, gratuito;
  > - o scan contínuo do Inspector, a US$ 0,09 por imagem nova mais US$ 0,01 por novo scan;
  > - o rebuild agendado, que conflita com a tag igual ao SHA.
  >
  > O foco não vale para o projeto. Um commit no serviço continua sendo a forma de atualizar a imagem.
- **A divergência de severidade entre o Trivy e o ECR**, que deixou o CRITICAL passar pelo gate

  > **01/12/2026: aceita como está.** O gate continua com a nota que o Trivy escolhe. O scan do ECR segue ligado, de graça, como segunda opinião visível só no console. Avaliados e não adotados:
  > - **ordem de fontes no Trivy** (`TRIVY_VULN_SEVERITY_SOURCE=alpine,nvd,bitnami,auto`): medido na imagem antiga, faria o gate reprovar o zlib CRITICAL sem mudar os outros achados;
  > - **levar os achados do ECR ao DefectDojo:** não há importador nativo, e seria preciso converter para o *Generic Findings Import*;
  > - **desligar o scan do ECR:** esconderia o sinal, e o próprio Trivy acusa a configuração como `AWS-0030 (HIGH)`.

## Onde aprofundar

O [desafio 0013](../desafios/0013-ecr-e-trivy-discordam-da-severidade.md) e a seção "Estágio sem cache" da [documentação do `python-ci`](https://github.com/fiap-hackathon-dclt/reusable-workflows/tree/main/docs/python-ci).
