# 0114 — O DefectDojo abre pelo domínio, só para IP liberado

**Status:** superada por [0116](0116-defectdojo-aposentado.md) · **Domínio:** Segurança · IaC · GitOps · **Data:** 29/12/2026 · **Fase:** 5 · **Validação:** não validada

> Supera em parte a [0019](0019-relatorios-no-s3-importados-pelo-keda.md): a interface deixa de abrir só por `port-forward`.

> **29/12/2026, superada pela [0116](0116-defectdojo-aposentado.md).** O endereço e o certificado saem junto com o DefectDojo. A entrada pelo domínio, com o `admin`, funcionou em 29/12, às 15h04.

## Contexto

A 0019 escolheu o `port-forward` porque o projeto não teria domínio nem HTTPS: o token da API e a lista de vulnerabilidades trafegariam em texto claro. Em dezembro, o projeto ganhou domínio, certificado e uma lista de IPs liberados ([0051](0051-exposicao-com-dominio-e-allowlist.md) e [0053](0053-allowlist-em-prefix-list-liberada-por-script.md)). O motivo deixou de existir.

## Decisão

- **O endereço é `defectdojo.solidarytech.vitaolabs.com.br`,** com certificado próprio, no mesmo ALB e com a mesma lista de IPs do Grafana e do Argo CD
- **A pessoa entra com o usuário `admin`** e a senha gerada pelo Terraform, guardada na AWS junto das outras do DefectDojo ([0111](0111-disco-e-senhas-do-defectdojo-fora-do-destroy.md))
  > 29/12/2026: a senha do `admin` passa a ser digitada no environment `production` do GitHub, como a do Grafana e a do Argo CD ([0040](0040-segredo-digitado-entra-pelo-github.md)), e fica num segredo próprio na AWS. As outras seis, que só as máquinas usam, seguem geradas pelo Terraform. O DefectDojo só lê a do `admin` na primeira instalação: para trocar, é preciso mudar na tela dele e no GitHub.
- **O importador continua na rede interna.** Ele não passa pelo domínio, e a esteira segue sem chamar o DefectDojo

## Alternativas descartadas

**Só por `port-forward`,** como na 0019. Nada exposto, mas cada pessoa precisaria de acesso ao cluster, e a demonstração dependeria de um terminal aberto.

## Consequências

- Um link abre a tela para quem está na lista, sem credencial da AWS
- O ALB é o que já existe: entram um certificado e um registro de DNS
- **A lista de falhas do sistema fica atrás de duas travas,** o IP liberado e a senha. O Argo CD, que muda o cluster, já é exposto do mesmo jeito

## O que esta decisão não resolve

- Um usuário por pessoa: quem entra usa o mesmo `admin`

## Onde aprofundar

A [0051](0051-exposicao-com-dominio-e-allowlist.md), sobre a exposição com domínio.
