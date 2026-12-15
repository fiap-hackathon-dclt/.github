# 0034 — A Hostinger não permite delegar um subdomínio com registros NS

**Onde:** DNS do `vitaolabs.com.br`, na Hostinger · **Data:** 14/12/2026 · **Fase:** 5

## Sintoma

Depois do PR #15, a zona `solidarytech.vitaolabs.com.br` existe no Route 53, e os três certificados esperam em `PENDING_VALIDATION`. Para a delegação da [ADR 0051](../decisoes/0051-exposicao-com-dominio-e-allowlist.md) (E1), faltavam 4 registros `NS` na Hostinger, mas o editor de zona não oferece esse tipo. A lista do painel tem só `A`, `MX`, `AAAA`, `CNAME`, `SRV`, `TXT` e `CAA`.

## Investigação

- O [artigo de ajuda da Hostinger](https://www.hostinger.com/support/1583249-how-to-manage-dns-records-at-hostinger/) diz: "Hostinger domains don't allow custom nameservers (NS records) for subdomains – only for the main domain."
- A [documentação para desenvolvedores](https://docs.hostinger.com/domains/dns) lista `NS` como tipo aceito, sem citar a restrição. A contradição só se resolveu no painel.
- Um `CNAME` em `solidarytech` não substitui o `NS`: vale só para aquele nome, e os nomes abaixo dele continuariam respondidos pela Hostinger.
- Registros públicos do domínio em 14/12, que qualquer troca de servidor de DNS precisa preservar: `A` na raiz, 2 `MX`, `TXT` de SPF e de DMARC, `CNAME` de `www`, `autodiscover`, `autoconfig` e 3 de DKIM. A consulta testou nomes conhecidos, então a lista do painel é a que vale.
- O domínio não tem registro `CAA` nem `DS`: nada impede o ACM de emitir os certificados, e uma troca de nameservers não esbarra em DNSSEC.

## Causa

A ADR 0051 supôs que o painel aceitaria `NS` em subdomínio. O desenho foi proposto e aprovado sem conferir essa capacidade no provedor.

## Solução

Por escolha do usuário, o DNS do domínio passa para a Cloudflare (plano Free), que delega `solidarytech` ao Route 53 por 4 registros NS. A Hostinger continua sendo o registro do domínio e a casa do e-mail. Entre as alternativas estavam o Route 53 para o domínio inteiro, a API da Hostinger e um domínio novo na AWS: a [ADR 0052](../decisoes/0052-dns-do-dominio-na-cloudflare.md) traz o motivo de cada escolha.

**Lição:** quando um desenho depende de um serviço de fora, conferir antes, na documentação ou no próprio painel, se ele faz o que o desenho pede.

## Como verificar

`nslookup -type=NS solidarytech.vitaolabs.com.br 8.8.8.8` devolve os 4 servidores `awsdns`, e os 3 certificados passam para `ISSUED`.
