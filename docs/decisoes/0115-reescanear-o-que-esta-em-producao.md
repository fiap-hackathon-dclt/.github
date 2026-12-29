# 0115 — A esteira barra o que entra, e o DefectDojo acompanha o que está em produção

**Status:** superada por [0116](0116-defectdojo-aposentado.md) · **Domínio:** Segurança · CI/CD · GitOps · **Data:** 29/12/2026 · **Fase:** 5 · **Validação:** não validada

> Supera em parte a [0018](0018-defectdojo-no-eks-pelo-argo-cd.md), a [0019](0019-relatorios-no-s3-importados-pelo-keda.md), a [0022](0022-relatorios-antes-dos-gates-e-produto-por-servico.md), a [0112](0112-servicos-e-gitops-no-defectdojo.md) e a [0113](0113-importador-do-defectdojo-em-shell.md): o DefectDojo deixa de receber os relatórios das esteiras.

> **29/12/2026, superada pela [0116](0116-defectdojo-aposentado.md).** O CronJob sai junto com o DefectDojo. Continua valendo: a esteira barra o que entra. Volta a ficar sem dono a falha publicada depois do merge.

## Contexto

O DefectDojo foi instalado sem a conversa sobre como ele seria usado no dia a dia. Ela veio em 29/12, com o primeiro relatório já importado, e começou por uma medição das imagens em produção:

| Serviço | Última esteira | Falhas conhecidas em 29/12 |
|---|---|---|
| `donation-service` | 28/12, verde | 6 CVEs: 5 altas e 1 média |
| `analytics-service` | 07/12, verde | as mesmas 6 |
| `ngo-service`, `volunteer-service`, `aiops-service` | 24 a 29/12, verdes | nenhuma |

As seis foram publicadas em 10/12 (o DefectDojo conta 8 achados, porque duas atingem dois pacotes cada), com correção disponível, e ninguém soube. A esteira só reprova em falha crítica, e só roda quando o serviço muda. A imagem do `analytics-service` foi escaneada três dias antes de as falhas existirem.

São dois problemas com origens diferentes. **O defeito no nosso código nasce num merge. A falha numa biblioteca nasce com o tempo,** numa imagem que ninguém mexeu.

## Decisão

| | Esteira | DefectDojo |
|---|---|---|
| Olha | O que está entrando | O que está em produção |
| Quando | No PR e no merge | A cada 4 horas |
| O que faz | Barra falha crítica e segredo vazado | Registra o achado e o fecha quando ele some |

- **Um CronJob no cluster** lê na `main` do gitops a tag das cinco imagens, escaneia com o Trivy, em todas as severidades, e entrega direto na API interna do DefectDojo
- **Um produto por serviço,** sempre no mesmo teste, `<serviço>/trivy-image`: o relatório novo abre o que surgiu e fecha o que sumiu
- **O bucket, a fila, o importador e o envio pela esteira ficam até o CronJob ser provado em produção.** Depois saem. Eles existiam porque a esteira roda fora do cluster e não alcança o DefectDojo

## Alternativas descartadas

**As esteiras dos cinco serviços enviando, como na 0112.** A falha publicada depois do merge continuaria invisível, que é o caso medido.

**A esteira e o CronJob enviando juntos.** Dois remetentes para o mesmo teste, e a fila, o bucket e o importador para manter, por um ganho de poucas horas no aviso.

**Uma esteira agendada no GitHub.** Os agendamentos deste projeto chegaram com 5 a 20 horas de atraso ([desafio 0021](../desafios/0021-agendado-nunca-disparou-neste-repositorio.md)).

## Consequências

- A tela do DefectDojo passa a mostrar só o que está no ar. A exceção são os 3 avisos do Bandit do `aiops-service`, já importados pela esteira: ninguém mais os fecha, e eles saem na limpeza
- **O gosec, o Bandit e o Gitleaks ficam só na esteira.** Os avisos médios do Bandit voltam a aparecer apenas no log
- **Os 199 achados de configuração do GitOps ficam sem lugar de triagem.** Era a segunda etapa da 0112
- Cada execução baixa a base do Trivy, que ocupa 1,9 GB no disco do nó até o Job terminar
- Uma permissão nova na AWS, que só baixa as imagens do projeto

## O que esta decisão não resolve

- **Ninguém é avisado de um achado novo,** nem de um Job que falhou
- Quem trata cada achado, e em quanto tempo
- Se a esteira passa a barrar as fraquezas altas do gosec e do Bandit
- **A triagem se perde quando o achado muda.** Se a imagem nova traz outra versão do pacote ou do sistema base, ou se o texto da falha muda na base do Trivy, o DefectDojo o trata como novo

## Onde aprofundar

O texto que o DefectDojo compara está no [parser do Trivy](https://github.com/DefectDojo/django-DefectDojo/blob/3.6.300/dojo/tools/trivy/parser.py). A seção "O reescaneamento" do [README do `solidarytech-gitops`](https://github.com/fiap-hackathon-dclt/solidarytech-gitops#o-reescaneamento) mostra como operar.
