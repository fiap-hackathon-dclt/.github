# 0022 — Relatórios antes dos gates, e o produto no DefectDojo é o serviço

**Status:** superada por [0116](0116-defectdojo-aposentado.md) · **Domínio:** Segurança · CI/CD · **Validação:** não validada · **Data:** 28/11/2026 · **Fase:** 5

> **29/12/2026 — superada em parte pela [0115](0115-reescanear-o-que-esta-em-producao.md).** Caiu: o envio dos relatórios ao S3 pela esteira. Continua valendo: cada serviço é um produto, e a esteira reprova em falha crítica e em segredo vazado.

> **29/12/2026, superada pela [0116](0116-defectdojo-aposentado.md).** Sem o DefectDojo, o relatório à parte perde o destino, e cada scanner roda uma vez só. Continua valendo: a esteira reprova em segredo vazado e em falha crítica, e o Gosec e o Bandit só informam.

## Contexto

A [0019](0019-relatorios-no-s3-importados-pelo-keda.md) definiu que a esteira grava os relatórios no S3 em `<repositório>/<commit>/<ferramenta>.json`, e a [0018](0018-defectdojo-no-eks-pelo-argo-cd.md) fez de cada repositório um produto no DefectDojo. Nenhuma das duas definiu a ordem entre o relatório e o gate.

Ao adaptar os workflows, apareceram dois problemas:

- **A ordem.** Se o gate roda antes, um CRITICAL derruba o job, e o relatório nunca é enviado. Justamente o achado mais grave não chegaria ao DefectDojo
- **O caminho.** Os quatro serviços moram no mesmo repositório ([0001](0001-servicos-juntos-plataforma-separada.md)). Dois serviços alterados no mesmo commit gravariam o mesmo `trivy-fs.json`, um sobrescrevendo o outro

## Decisão

Cada scanner roda duas vezes, nesta ordem:

1. **Relatório:** JSON, todas as severidades, nunca falha
2. **Envio ao S3:** só no push para a `main` e com bucket configurado. Não bloqueia
3. **Gate:** texto no log, reprova em segredo vazado ou CRITICAL, como antes

O caminho passa a ser `<repositório>/<serviço>/<commit>/<ferramenta>.json`, e **cada serviço é um produto** no DefectDojo. Num repositório que não tem serviços, como o de infraestrutura, o serviço é o próprio repositório.

| Arquivo | Ferramenta |
|---|---|
| `gitleaks.json` | Gitleaks |
| `gosec.json` ou `bandit.json` | SAST |
| `trivy-fs.json` | Trivy nas dependências |
| `trivy-image.json` | Trivy na imagem |

## Alternativas descartadas

**O gate antes do relatório.** Um CRITICAL nunca chegaria ao DefectDojo.

**Uma execução só, com o gate lendo o JSON.** Exigiria um gate próprio para cada ferramenta, e o log perderia a tabela legível do achado que reprovou.

**O produto por repositório.** Os relatórios dos serviços se sobrescreveriam, e os achados de serviços diferentes ficariam misturados.

## Consequências

- Cada scanner roda duas vezes. No mesmo job, o Trivy reaproveita a base de vulnerabilidades baixada na primeira execução
- No DefectDojo, os achados ficam separados por serviço, que é a mesma unidade dos SLOs e dos donos do código
- A 0018 e a 0019 são superadas nesses pontos

## O que esta decisão não resolve

- Como o importador traduz o nome do arquivo em tipo de scan do DefectDojo, que continua em aberto na 0019

## Onde aprofundar

A documentação do [`go-ci`](https://github.com/fiap-hackathon-dclt/reusable-workflows/tree/main/docs/go-ci), seção "Relatórios antes dos gates".
