# 0016 — O RDS subiu no PostgreSQL 18.3, e não no 18.7 decidido

**Onde:** `solidarytech-iac`, stage `infra` · **Data:** 02/12/2026 · **Fase:** 5

## Sintoma

Depois do primeiro apply da `infra`, as duas instâncias estavam numa minor diferente da decidida (D2) e da usada no `docker-compose` local:

```
aws rds describe-db-instances ...
rds-solidarytech-donation   18.3   db.t4g.micro   available
rds-solidarytech-ngo        18.3   db.t4g.micro   available
```

## Investigação

A `infra` declarava só a major, `engine_version = "18"`, com o comentário "a minor é atualizada pelo RDS". A versão padrão do RDS para essa major é outra que não a mais nova:

```
aws rds describe-db-engine-versions --engine postgres --engine-version 18 --default-only
→ 18.3
```

A mais nova disponível é a 18.7. As instâncias estão com `AutoMinorVersionUpgrade: True` e janela de manutenção na terça, das 07:46 às 08:16 UTC.

## Causa

Com só a major, o RDS cria a instância na versão **padrão** daquela major, e não na mais nova. A atualização automática de minor acontece só na janela de manutenção e segue a versão que a AWS recomenda, que não é necessariamente a mais nova. Num ambiente recriado a cada destroy e apply, as instâncias nascem sempre na padrão.

O texto da decisão D2 ("18.7, a mais nova do RDS") não batia com o código.

## Solução

A versão passa a ser exata, e a minor só muda por PR:

```hcl
engine_version             = "18.7"   # variável rds_engine_version
auto_minor_version_upgrade = false
apply_immediately          = true
```

- **`auto_minor_version_upgrade = false`:** com a versão fixa e a atualização automática ligada, uma 18.8 aplicada pela AWS na janela de manutenção faria o próximo plan tentar "voltar" para 18.7, e o apply falharia.
- **`apply_immediately = true`:** sem isso, a troca de versão ficaria agendada para a janela de terça, e o plan mostraria a mesma diferença até lá.

Foram descartados:
- manter só a major e descer o `docker-compose` local para 18.3: a versão mudaria sempre que a AWS trocasse a padrão;
- fixar a 18.7 com a atualização automática ligada, pelo conflito acima.

O apply atualiza as duas instâncias de 18.3 para 18.7 no lugar, com alguns minutos fora do ar.

> **02/12/2026, conferido depois do apply** ([PR #5](https://github.com/fiap-hackathon-dclt/solidarytech-iac/pull/5), `0 added, 2 changed, 0 destroyed`): as duas instâncias estão na 18.7, com `AutoMinorVersionUpgrade: False` e status `available`. A troca exigiu uma exceção no Checkov, a `CKV_AWS_226`, consequência direta desta decisão.

## Como verificar

```bash
aws rds describe-db-instances --query 'DBInstances[?starts_with(DBInstanceIdentifier,`rds-solidarytech`)].[DBInstanceIdentifier,EngineVersion]'
```
