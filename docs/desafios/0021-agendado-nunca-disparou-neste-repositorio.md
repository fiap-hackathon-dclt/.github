# 0021 — O destroy agendado nunca disparou neste repositório, nem fora do minuto cheio

**Onde:** `solidarytech-iac`, `.github/workflows/iac-destroy.yml` · **Data:** 04/12/2026 · **Fase:** 5

## Sintoma

Na madrugada de 04/12, as duas tentativas do destroy agendado, às 04:23 e às 05:47 UTC ([0033](../decisoes/0033-destroy-agendado-em-duas-tentativas.md)), não rodaram. Às 12:22 UTC, o cluster continuava de pé:

```
$ gh run list --workflow iac-destroy.yml
2026-12-02T18:56:14Z  workflow_dispatch  completed  success
$ aws eks list-clusters
eks-solidarytech
```

O workflow tem uma única execução, a manual de 02/12. **Nenhum evento `schedule` foi criado**, nem na madrugada de 03/12, com o `cron` antigo ([desafio 0018](0018-destroy-agendado-nao-rodou.md)), nem na de 04/12, com o novo.

## Investigação

- **O arquivo da `main` está certo:** os dois `cron` (`23 4` e `47 5`) desde o commit `013bdfc`, de 03/12 às 11:05 UTC. O actionlint não acusa nada, e o workflow está `active`.
- **O repositório está ativo,** com commits todos os dias. Ele é público, não é fork, a branch padrão é a `main`, e o Actions está liberado para todas as actions. A configuração é igual à do `togglemaster-iac`.
- **O agendador do GitHub funcionou nas mesmas noites em outro repositório.** O destroy do ToggleMaster, com `cron` às 04:00 UTC, no minuto cheio, rodou em 03/12 às 03:23 e em 04/12 às 04:56 UTC. Lá, os agendados chegam com atraso de horas, às vezes de quase um dia, mas chegam.
- **Isso desmente a causa provável do desafio 0018:** o minuto cheio não explica. O agendado do ToggleMaster, no minuto cheio, disparou, e os nossos, fora dele, não.
- O status do GitHub não mostra incidente de Actions em dezembro até agora. As causas conhecidas de agendado que não dispara (inatividade por 60 dias, fork, arquivo fora da branch padrão, workflow desativado) não se aplicam.

## Causa

Não confirmada. O problema está no nosso repositório ou no workflow, e não no agendador do GitHub como um todo.

## Solução

Pendente. Em 04/12, a investigação foi adiada. Ficaram propostos dois passos: desativar e reativar o workflow, para o GitHub registrar o agendamento de novo, e um workflow sentinela agendado a cada 15 minutos, para saber se algum agendado dispara neste repositório.

**Enquanto a causa não for achada, o ambiente não cai sozinho à noite:** o destroy precisa ser disparado à mão ao fim de cada dia de trabalho.

## Como verificar

`gh run list --workflow iac-destroy.yml --event schedule` mostra execuções nas madrugadas, e o cluster não existe de manhã.
