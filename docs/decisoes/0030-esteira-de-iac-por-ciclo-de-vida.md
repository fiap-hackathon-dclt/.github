# 0030 — A esteira de IaC no desenho do ToggleMaster: um workflow por ciclo de vida, e destroy toda noite

**Status:** aceita, exceto no destroy agendado, superado pela [0110](0110-destroy-so-pelo-botao.md), na aprovação do destroy manual, superada pela [0039](0039-environment-production-sem-aprovacao.md), e na expressão do environment, superada pela [0042](0042-environment-production-e-o-que-muda-producao.md) · **Domínio:** CI/CD · FinOps · **Data:** 02/12/2026 · **Fase:** 5 · **Validação:** não validada

> **03/12/2026, superada em parte pela [0033](0033-destroy-agendado-em-duas-tentativas.md).**
> - **O que caiu:** o agendamento único às 04:00 UTC e a previsão "um esquecimento custa no máximo até a 01:00". Na primeira madrugada, o GitHub não disparou o agendado ([desafio 0018](../desafios/0018-destroy-agendado-nao-rodou.md)). O destroy passa a rodar às 01:23 e de novo às 02:47.
> - **O que continua valendo:** um workflow por ciclo de vida; o destroy agendado sem confirmação nem aprovação; a expressão do environment.

> **04/12/2026, superada em parte pela [0039](0039-environment-production-sem-aprovacao.md).**
> - **O que caiu:** a aprovação do environment `production` no destroy manual.
> - **O que continua valendo:** o destroy manual exige digitar `DESTROY` e só roda na `main`; todo o resto desta ADR e da nota acima.

> **04/12/2026, superada em parte pela [0042](0042-environment-production-e-o-que-muda-producao.md).**
> - **O que caiu:** a expressão que tirava o environment do destroy agendado. Sem aprovação, o destroy declara o `production` sempre, como todo job que muda produção.
> - **O que continua valendo:** o destroy agendado sem confirmação; todo o resto desta ADR e das notas acima.

> **29/12/2026, superada em parte pela [0110](0110-destroy-so-pelo-botao.md).**
> - **O que caiu:** o destroy agendado. Em 51 disparos, nenhum chegou de madrugada. O custo de um esquecimento, medido de novo, é de US$ 13 por dia, e não US$ 8,40.
> - **O que continua valendo:** um workflow por ciclo de vida e o destroy pelo botão, digitando `DESTROY`.

## Contexto

A [0029](0029-stage-infra.md) deixou um workflow de apply por stage: `iac-apply-foundation.yml`, `iac-apply-infra.yml` e `iac-destroy-infra.yml`. O motivo era técnico: no GitHub Actions, o filtro de caminho vale para o workflow inteiro, e não para cada job. Num workflow só, um merge na `foundation` recriaria a `infra` derrubada.

A pergunta foi por que não seguir o desenho do ToggleMaster. Consultado, ele tinha:
- **`iac-apply.yml`**, encadeando `infra → addons → pagerduty → datadog`;
- **`iac-destroy.yml`**, a mesma cadeia ao contrário, também agendado todo dia à 01:00;
- **`iac-bootstrap.yml`**, à parte, para a stage de vida longa;
- **`datadog-apply.yml`**, à parte, pelo mesmo motivo do filtro de caminho.

Ou seja, ele também separava. Mas separava por **ciclo de vida**, e não por stage.

## Decisão

| Workflow | Stages | Gatilho |
|---|---|---|
| `iac-plan.yml` | todas, em matriz | PR |
| **`iac-apply.yml`** "Apply (infra → addons)" | a cadeia que sobe e desce; a `addons` entra com `needs: infra` | push em `infra/**`, mais o botão |
| **`iac-destroy.yml`** "Destroy (addons → infra)" | a cadeia ao contrário, com `eks-cleanup` | botão (digitar `DESTROY` mais a aprovação do environment `production`) **e todo dia às 04:00 UTC (01:00 em Brasília)** |
| **`iac-foundation.yml`** | `foundation`, o par do `iac-bootstrap.yml` | push em `foundation/**` |

No destroy agendado, a confirmação por texto e a aprovação do environment são dispensadas. O environment vem de `github.event_name == 'workflow_dispatch' && 'production' || ''`.

## Alternativas descartadas

**Um workflow só, com detecção de mudança por job** (`git diff` ou `dorny/paths-filter`, com um `if:` em cada job). Põe lógica nossa no lugar do gatilho nativo. Se a detecção errar, aplica o que não devia, e na `infra` isso é custo.

**A `foundation` só por botão, como o bootstrap do ToggleMaster.** Lá o bootstrap criava o próprio bucket do state e ficava fora do plan. A `foundation` passa pelo plan no PR, então aplicar no merge é seguro.

**O destroy agendado com aprovação.** De madrugada não há quem aprove, e o job ficaria parado esperando. A rede de segurança não funcionaria.

**Sem destroy agendado.** Um esquecimento custaria US$ 8,40 por dia, ou mais de US$ 20 num fim de semana.

## Consequências

- **Um esquecimento custa no máximo até a 01:00**
- **Quem trabalhar de madrugada vê o ambiente cair**, e sobe de novo pelo botão
- **Com o ambiente já derrubado, o destroy noturno termina sem nada a fazer.** O `eks-cleanup` sai limpo quando o parâmetro do cluster não existe no SSM, e o Terraform não tem o que destruir
- **A expressão do environment tem uma armadilha:** a string vazia é falsa no GitHub Actions. Escrita como `schedule && '' || 'production'`, ela devolveria `production` também no agendamento

## O que esta decisão não resolve

- **O GitHub desliga workflows agendados** em repositórios públicos depois de 60 dias sem atividade
- **O apply não tem agendamento:** subir o ambiente continua manual, pelo botão ou por merge

## Onde aprofundar

O [README do `solidarytech-iac`](https://github.com/fiap-hackathon-dclt/solidarytech-iac) e o [`iac-destroy.yml` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/togglemaster-iac/blob/main/.github/workflows/iac-destroy.yml).
