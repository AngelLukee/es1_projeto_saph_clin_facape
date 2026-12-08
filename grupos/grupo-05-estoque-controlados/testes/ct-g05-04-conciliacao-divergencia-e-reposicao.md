# CT-G05-04 — Conciliação aponta divergência e consumo gera reposição

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-04 |
| **Requisito rastreado** | RF-G05-05, RF-G05-07, RF-G05-08 (evento `ESTOQUE_CONCILIADO`) |
| **Caso de uso** | UC-G05-03, UC-G05-05 |
| **Tipo** | funcional |
| **Prioridade** | média |

## Objetivo

Garante que, após consumo, o sistema gera solicitação de reposição e que a
conciliação aponta divergência entre consumo registrado e estoque físico.

## Pré-condições

- Maleta `MAL-01` com item `MORFINA-10MG`, lote `L-OK`, saldo registrado 5 e 2 consumos registrados no plantão.
- Contagem física informada na conciliação: 2 unidades (esperado pelo sistema: 3).

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `quantidade_consumida` (registrada) | 2 |
| `contagem_fisica` | 2 |
| `saldo_esperado` | 3 |

## Passos

1. Registrar os 2 consumos e verificar a solicitação de reposição gerada.
2. Iniciar a conciliação da `MAL-01` e informar a contagem física.
3. Consultar o resultado da conciliação.

## Resultado esperado

- Solicitação de reposição criada para o item, ligada à maleta, com a quantidade consumida.
- Divergência de 1 unidade (|esperado − físico|) apontada com item, lote e maleta.
- Evento `ESTOQUE_CONCILIADO` publicado com a divergência.

## Resultado obtido

não executado

## Critério de aceite

Passa se a reposição é gerada e a divergência de 1 unidade é apontada. Falha se a
divergência for omitida ou se não houver solicitação de reposição.

## Observações

Pendência: definir o tratamento de sobra de controlado (risco conhecido no README).
Variação sugerida: contagem igual ao esperado deve resultar em divergência 0.
