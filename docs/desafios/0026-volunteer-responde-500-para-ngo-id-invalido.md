# 0026 — O `volunteer-service` responde 500 para um `ngo_id` que não é número

**Onde:** `solidarytech-microservices`, `volunteer-service/app.py` · **Data:** 07/12/2026 · **Fase:** 5

## Sintoma

Na validação local da instrumentação ([ADR 0046](../decisoes/0046-instrumentacao-dos-servicos.md)), um cadastro com `ngo_id` em texto, para gerar um log de erro dentro de uma requisição, voltou **500**:

```
POST /volunteers {"name":"x","email":"y","ngo_id":"abc"}  →  500
ERROR [app] [trace_id=920a…] - Exception on /volunteers [POST]
```

O span `POST /volunteers` ficou com `Status: Error`.

## Investigação

- O `register_volunteer` confere se os campos existem, mas converte o `ngo_id` com `int(data['ngo_id'])` fora do `try`. Um valor que não é número levanta `ValueError`, e o Flask responde 500.
- O erro é do cliente, que mandou um dado inválido, e deveria ser 400, como os campos ausentes já são.
- O defeito já era conhecido: o teste `test_register_volunteer_rejects_text_ngo_id` o documentava como `xfail` estrito desde a adaptação do serviço, mas ele não tinha virado desafio nem correção.

## Causa

A conversão do `ngo_id` não é validada, então um erro de entrada vira erro do servidor.

## Por que importa

Com a instrumentação, o 500 entra na taxa de erro do serviço. Um cliente mandando dado inválido passaria a consumir error budget, e o alerta apontaria um defeito do servidor que não existe.

## Solução

A conversão do `ngo_id` foi para um `try`: um valor em texto ou nulo responde 400, como os campos ausentes (PR #16 dos microsserviços). O teste `xfail` virou um teste normal, para os dois casos, que também confere que nada é gravado.

**Lição:** um `xfail` documenta um defeito, mas não substitui o registro nem a correção.

## Como verificar

O mesmo `POST` responde 400, e o span não fica com `Status: Error`.
