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

Trocar o digest não resolvia. O digest em uso já era o último build da `python:3.13.18-alpine3.24` (12/11), e o Alpine 3.24 tinha publicado depois o zlib `1.4-r0` (06/11) e o openssl `3.5.10-r0` (01/12). A imagem oficial é que não tinha sido reconstruída.

O estágio final dos dois Dockerfiles passou a atualizar os pacotes do Alpine no build ([PR #11](https://github.com/fiap-hackathon-dclt/solidarytech-microservices/pull/11)):

```dockerfile
RUN apk upgrade --no-cache \
    && pip uninstall -y --root-user-action=ignore pip \
```

Medido no scan do ECR, nas duas imagens:

| | Achados | Tamanho comprimido |
|---|---|---|
| Antes | 1 CRITICAL, 6 HIGH, 1 MEDIUM | ngo 21,80 MB · volunteer 35,98 MB |
| Depois | nenhum | ngo 25,06 MB · volunteer 39,23 MB |

Os 3,25 MB a mais são as versões antigas, que continuam na camada da imagem base, com as novas numa camada por cima. Somem quando a imagem oficial for reconstruída e o digest for trocado.

**Continua em aberto:**
- o cache do build reaproveita a camada do `apk upgrade`, e correções publicadas depois não entram sozinhas;
- o gate continua dependendo da severidade que o Trivy escolhe.

> **01/12/2026:**
> - **O cache** foi resolvido na [ADR 0028](../decisoes/0028-alpine-atualizado-a-cada-build.md): o estágio final é refeito a cada build.
> - **A divergência** foi aceita como está (nota de 01/12 na mesma ADR). Se o assunto voltar, a configuração medida que faz o gate pegar este caso é uma linha no `env` do `go-ci` e do `python-ci`:
>
>   ```yaml
>   TRIVY_VULN_SEVERITY_SOURCE: alpine,nvd,bitnami,auto
>   ```
>
>   Na imagem antiga do `ngo-service`, com ela, o gate de CRITICAL reprova pelo `CVE-2026-4738`. Os demais achados não mudam.

## Como verificar

Depois da correção, o scan do ECR na imagem nova não traz `CRITICAL`:

```bash
aws ecr describe-image-scan-findings --repository-name solidarytech/ngo-service \
  --image-id imageTag=<sha> --query 'imageScanFindings.findingSeverityCounts'
```
