# 0007 — O lint achou um bug: o `GET /donations` podia devolver doação zerada

**Onde:** `donation-service` · **Data:** 28/11/2026 · **Fase:** 5

## Sintoma

O primeiro CI dos serviços deixou o lint vermelho no `donation-service`, com cinco achados `errcheck`. Um deles:

```
main.go:126:13: Error return value of `rows.Scan` is not checked (errcheck)
        rows.Scan(&d.ID, &d.NgoID, &d.Amount, &d.DonorName, &d.Status, &d.CreatedAt)
```

## Investigação

Quatro dos cinco achados eram higiene: o erro de escrever a resposta e de fechar a consulta, que só falham com o cliente já desconectado.

O do `rows.Scan` era diferente. Se a leitura de uma linha falhasse, o erro era ignorado, e a `Donation` vazia entrava na lista assim mesmo: `id` 0, valor 0, sem nome. A API respondia **200 com um dado falso**. O mesmo valia para uma conexão que caísse no meio da leitura, porque o código também não conferia o `rows.Err()` depois do laço.

Os testes unitários escritos depois provaram o comportamento. Rodando contra o código de antes da correção:

```
--- FAIL: TestListDonationsErrors/linha_ilegível_não_vira_doação_zerada    status = 200, esperado 500
--- FAIL: TestListDonationsErrors/conexão_cai_no_meio_da_leitura           status = 200, esperado 500
```

## Causa

Código do curso que ignorava o erro de leitura do banco. Em Go, um erro não conferido não interrompe nada: o programa segue com o valor zero.

## Solução

No PR #5 do `solidarytech-microservices`, o `rows.Scan` e o `rows.Err()` passaram a ser conferidos, e respondem 500 com o erro no log. Os outros quatro passaram a registrar o erro. No PR #6, os testes `TestListDonationsErrors` passaram a proteger o comportamento.

## Como verificar

```bash
docker run --rm -v "$PWD/donation-service":/src -w /src golang:1.27.4-alpine3.24 go test -run TestListDonationsErrors -v ./...
```

Os três casos passam com o código atual.
