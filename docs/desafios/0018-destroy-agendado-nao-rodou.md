# 0018 — O destroy agendado não rodou na madrugada de 03/12

**Onde:** `solidarytech-iac`, `iac-destroy.yml` · **Data:** 03/12/2026 · **Fase:** 5

## Sintoma

O `iac-destroy.yml` tem `schedule: cron "0 4 * * *"` (01:00 em Brasília) desde o merge do PR #4, em 02/12 às 14:52 UTC. Na madrugada de 03/12, nenhuma execução apareceu, nem como falha nem como cancelada:

```
gh run list --workflow iac-destroy.yml
2026-12-02T18:56:14Z | workflow_dispatch | completed | success
```

A única execução é a manual de 02/12. Não houve custo, porque essa execução manual já tinha derrubado o ambiente.

## Investigação

- O workflow está `active`, e o `cron` está no arquivo da `main` desde o PR #4.
- Não houve push na `main` entre 02/12 às 15:00 UTC e 03/12 às 10:17 UTC.
- O incidente do GitHub "Incident with Webhooks and Actions" foi de 16:26 a 20:51 UTC de 02/12. O [status do GitHub](https://www.githubstatus.com/history) não registra incidente em 03/12.
- A [documentação do evento `schedule`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) diz:

  > The `schedule` event can be delayed during periods of high loads of GitHub Actions workflow runs. High load times include the start of every hour. If the load is sufficiently high enough, some queued jobs may be dropped.

## Causa

Não confirmada. A mais provável, pela documentação, é o horário cheio: `0 4` cai no início da hora, que é o pico de carga, e nele o GitHub pode descartar a execução agendada.

> **04/12/2026:** a causa provável acima foi desmentida. Fora do minuto cheio, os dois agendados também não dispararam, e o agendado do ToggleMaster, no minuto cheio, disparou na mesma noite ([desafio 0021](0021-agendado-nunca-disparou-neste-repositorio.md)).

O destroy noturno é a proteção de custo do ambiente. Se ele falhar com o ambiente de pé, o ambiente fica ligado até alguém perceber, a cerca de US$ 0,35/h.

## Solução

O agendamento sai do minuto cheio e ganha uma segunda tentativa: `23 4 * * *` (01:23) e `47 5 * * *` (02:47). Com o ambiente já derrubado, a segunda não faz nada. A escolha entre as alternativas está na [0033](../decisoes/0033-destroy-agendado-em-duas-tentativas.md).

## Como verificar

Toda manhã:

```bash
gh run list -R fiap-hackathon-dclt/solidarytech-iac --workflow iac-destroy.yml --event schedule --limit 3
```
