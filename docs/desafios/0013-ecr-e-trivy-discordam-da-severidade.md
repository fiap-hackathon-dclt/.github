# 0013 — O ECR acusa CRITICAL num CVE que o gate do Trivy deixou passar

**Onde:** `ngo-service`, `volunteer-service` e o gate de imagem do `python-ci` · **Data:** 01/12/2026 · **Fase:** 5

## Sintoma

Na primeira publicação no ECR, o gate `Gate - Trivy image CRITICAL` passou nos quatro serviços. O scan no push do ECR, porém, acusou nas duas imagens Python:

```
aws ecr describe-image-scan-findings --repository-name solidarytech/ngo-service --image-id imageTag=2eb5646...
→ COMPLETE  {"HIGH":6,"MEDIUM":1,"CRITICAL":1}

CRITICAL  CVE-2026-4738    zlib     1.3.2-r1
HIGH      CVE-2026-107493  openssl  3.5.9-r0   (e mais 5 do openssl)
```

As imagens Go, em distroless, vieram limpas nos dois scanners.

## Investigação

O mesmo Trivy da esteira (0.76.2), rodado contra a imagem publicada, encontra o CVE, mas com outra severidade:

```
zlib 1.3.2-r1   fix: 1.4-r0 (status: fixed)
Severity: MEDIUM
VendorSeverity: bitnami=4 (CRITICAL), julia=4 (CRITICAL), ubuntu=2 (MEDIUM)
```

O Alpine não publica severidade própria para esse CVE, e não há nota do NVD. Sem a fonte que costuma usar, o Trivy ficou com MEDIUM; o ECR, com CRITICAL. No total, o Trivy contou 2 HIGH na imagem, e o ECR, 6.

## Causa

Quando a distribuição não dá a severidade, cada scanner escolhe a sua entre as outras fontes, e eles escolhem diferente. O gate só enxerga a escolha do Trivy.

Por baixo disso, a imagem base Python, fixada por digest ([ADR 0007](../decisoes/0007-imagem-base-por-tag-e-digest.md)), tem um zlib que já tem correção publicada.

## Solução

Em aberto.

## Como verificar

Depois da correção, o scan do ECR na imagem nova não traz `CRITICAL`:

```bash
aws ecr describe-image-scan-findings --repository-name solidarytech/ngo-service \
  --image-id imageTag=<sha> --query 'imageScanFindings.findingSeverityCounts'
```
