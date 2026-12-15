# 0052 — DNS do `vitaolabs.com.br` na Cloudflare, com `solidarytech` delegado ao Route 53

**Status:** aceita · **Domínio:** IaC · **Data:** 15/12/2026 · **Fase:** 5 · **Validação:** validada em 15/12, com uma ressalva. O e-mail de teste enviado do domínio chegou ao Gmail, mas na pasta de spam ("semelhante a outras mensagens identificadas como spam"). O cabeçalho com o resultado de SPF, DKIM e DMARC não foi conferido, e o usuário considerou o teste suficiente. Às 16:32 UTC, pelos resolvers públicos, o SPF, o DMARC e a chave do DKIM `hostingermail-a` resolviam como antes da troca. Os 11 registros conferidos nos dois nameservers da Cloudflare antes da troca saíram idênticos aos da Hostinger. O `.br` passou a indicar a Cloudflare às 14:06 UTC. Às 14:17, o `8.8.8.8` e o `1.1.1.1` já respondiam com a Cloudflare, a delegação devolvia os 4 servidores da AWS e os 3 certificados estavam `ISSUED`

## Contexto

A [0051](0051-exposicao-com-dominio-e-allowlist.md) (E1) delegaria `solidarytech.vitaolabs.com.br` ao Route 53 por 4 registros NS no DNS da Hostinger. Em 14/12, com a zona e os três certificados já criados, o editor de zona da Hostinger não ofereceu o tipo NS, e a ajuda oficial confirma: os domínios dela só aceitam NS no domínio principal, não em subdomínio ([desafio 0034](../desafios/0034-hostinger-nao-delega-subdominio.md)).

Sem a delegação, os certificados não validam: o ACM tenta por 72 h, até 17/12 por volta das 14h40 (Brasília), e o external-dns não teria onde gravar.

O usuário usa o domínio para e-mail (os `MX` apontam para a Hostinger), então qualquer troca de DNS precisa preservar esses registros. O domínio não tem DNSSEC nem registro `CAA`, que atrapalhariam a troca ou a emissão pelo ACM.

## Decisão

| # | Decisão |
|---|---|
| **D1** | **O DNS do `vitaolabs.com.br` passa para a Cloudflare, no plano Free.** O domínio continua registrado na Hostinger; só os nameservers mudam |
| **D2** | **A delegação de `solidarytech` ao Route 53 são 4 registros NS na Cloudflare**, criados à mão, uma vez. A zona e os certificados do `foundation` não mudam |
| **D3** | **Antes da troca, os registros do domínio (e-mail, `www` e raiz) são copiados para a Cloudflare, todos como "somente DNS", e conferidos contra a lista da Hostinger.** A zona da Hostinger fica intacta até a troca estar validada, para dar para voltar |
| **D4** | **O que fica na Cloudflare não passa pelo Terraform:** são registros pessoais do usuário, com o e-mail, e os 4 NS só mudam se a zona do `foundation` for recriada |

## Alternativas descartadas

**Um `CNAME` em `solidarytech` na Hostinger.** Vale só para esse nome; `api.`, `grafana.` e os nomes da validação dos certificados continuariam com a Hostinger.

**Route 53 para o domínio inteiro.** O e-mail e o site passariam a depender da conta da AWS, que tem crédito limitado, e os registros pessoais iriam para o Terraform da equipe.

**Ficar na Hostinger, com `CNAME` e a API deles.** O endereço do ALB muda a cada recriação do ambiente, então o pipeline reescreveria os `CNAME` pela API, cujo token herda as permissões da conta (a documentação não descreve como limitá-lo ao DNS). O external-dns sairia do desenho.

**Um domínio novo registrado no Route 53.** Resolveria sem tocar no e-mail, mas custa US$ 3 por ano num `.click` e US$ 5 num `.link`, no cartão: o crédito promocional não cobre o registro de domínio. Descartada porque o usuário quer o menor custo possível.

## Consequências

- A zona, os certificados e o external-dns ficam como na 0051. Custo extra zero: a Cloudflare no plano Free, e a zona do Route 53 já estava prevista (US$ 0,50 por mês)
- O domínio inteiro, e-mail incluído, passa a ser resolvido pela Cloudflare. A conta precisa de verificação em duas etapas, e um registro esquecido na cópia pode derrubar o e-mail: é o ponto de risco desta decisão
- Enquanto a troca propaga, as duas listas respondem o mesmo, e por isso o e-mail não para
- Se a delegação não estiver no ar até 17/12, os três certificados são recriados pelo Terraform

## O que esta decisão não resolve

- O que está na Cloudflare fica fora do Git e da esteira
- Se a zona do `foundation` for recriada, os 4 NS mudam e precisam ser atualizados à mão na Cloudflare
- O DNSSEC continua desligado, como na [0033](../desafios/0033-checkov-reprova-zona-e-certificado.md)

## Onde aprofundar

A documentação da Cloudflare sobre [delegar subdomínios](https://developers.cloudflare.com/dns/manage-dns-records/how-to/subdomains-outside-cloudflare/) e sobre o [full setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/), e a ajuda da Hostinger sobre [registros DNS](https://www.hostinger.com/support/1583249-how-to-manage-dns-records-at-hostinger/).
