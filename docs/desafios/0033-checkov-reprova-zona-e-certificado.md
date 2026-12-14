# 0033 — O Checkov reprova a zona do Route 53 e o certificado curinga

**Onde:** `solidarytech-iac` (`foundation`) · **Data:** 14/12/2026 · **Fase:** 5

## Sintoma

O PR #15, primeiro passo da exposição ([ADR 0051](../decisoes/0051-exposicao-com-dominio-e-allowlist.md)), passou no `terraform validate` dos três stages, mas o job **Security** reprovou, e o plan nem rodou:

```
Passed checks: 542, Failed checks: 3, Skipped checks: 0
Check: CKV2_AWS_71: "Ensure AWS ACM Certificate domain name does not include wildcards"   aws_acm_certificate.wildcard
Check: CKV2_AWS_39: "Ensure Domain Name System (DNS) query logging is enabled for Amazon Route 53 hosted zones"   aws_route53_zone.project
Check: CKV2_AWS_38: "Ensure Domain Name System Security Extensions (DNSSEC) signing is enabled for Amazon Route 53 public hosted zones"   aws_route53_zone.project
```

## Investigação

- **Curinga:** a chave de um certificado `*.solidarytech.vitaolabs.com.br` vale para qualquer subdomínio. Se vazar, todos ficam expostos. Os hosts do projeto são poucos e conhecidos.
- **Um certificado com vários nomes** também não serve bem: acrescentar um nome exige um certificado novo, e o antigo não pode ser apagado enquanto o ALB o usa.
- **DNSSEC:** só protege com cadeia de confiança. A zona-mãe `vitaolabs.com.br`, na Hostinger, teria de estar assinada e publicar um registro DS do subdomínio. Sem isso, assinar não protege nada, e um erro de assinatura derruba a resolução do domínio.
- **Log de consultas DNS:** grava cada consulta no CloudWatch. O repositório já dispensa logs parecidos, como os Flow Logs da VPC, na categoria de custo do `.checkov.yaml`.

## Causa

A primeira versão usou um certificado curinga, e a zona nova trouxe duas checagens que o repositório ainda não tratava.

## Solução

Por escolha do usuário:

- **Um certificado por host** (`api.`, `grafana.` e `argocd.`), pela variável `hosts`. Um host novo cria só o certificado dele, sem tocar nos que o ALB já usa. A E2 da ADR 0051 ganhou uma nota datada
- **Exceções com motivo no `.checkov.yaml`:** o CKV2_AWS_38 em "decisões já tomadas" e o CKV2_AWS_39 na categoria de custo

Na segunda rodada, o Checkov reprovou o CKV_AWS_233 ("Create before destroy for ACM certificates") nos três certificados: o `create_before_destroy` tinha saído por engano na troca do curinga. Ele voltou, e o job passou com o plan de 7 recursos novos, sem alterar nem destruir nada.

**Lição:** um gate de segurança na esteira aponta escolhas de desenho, não só erros. O curinga era uma escolha, e o achado mostrou uma alternativa melhor.

## Como verificar

O job Security do PR #15 passa, e o plan mostra a zona, três certificados e três registros de validação.
