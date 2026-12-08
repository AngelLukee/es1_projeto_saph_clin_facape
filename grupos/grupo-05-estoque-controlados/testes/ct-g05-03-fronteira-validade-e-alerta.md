# CT-G05-03 — Fronteira de validade e alerta de 30 dias

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-03 |
| **Requisito rastreado** | RF-G05-02, RNF-G05-04 |
| **Caso de uso** | UC-G05-01, UC-G05-02 |
| **Tipo** | fronteira |
| **Prioridade** | alta |

## Objetivo

Garante o comportamento exato nos limites de validade: alerta a partir de 30 dias
antes do vencimento e bloqueio da baixa a partir do dia em que o lote vence.

## Pré-condições

- Data de referência fixa `D`. Lotes do mesmo item com validade em `D+31`, `D+30`, `D+1` e `D`, saldo 3 cada, ativos.

## Dados de entrada

| Lote | Validade | Esperado em D |
| --- | --- | --- |
| L-31 | D+31 dias | sem alerta, baixa aceita |
| L-30 | D+30 dias | alerta de vencimento, baixa aceita |
| L-01 | D+1 dia | alerta, baixa aceita |
| L-00 | D (hoje) | tratado conforme decisão abaixo |

## Passos

1. Executar a verificação diária de validade na data `D`.
2. Listar alertas gerados.
3. Tentar baixar 1 unidade de cada lote.

## Resultado esperado

- Alertas somente para L-30, L-01 e L-00; nenhum para L-31.
- Baixa aceita em L-31, L-30 e L-01.
- L-00: o lote é válido durante o dia inteiro da validade e passa a vencido no dia seguinte (decisão assumida; confirmar com o grupo e o professor). Em `D+1` a baixa de L-00 é negada com `LOTE_VENCIDO`.

## Resultado obtido

não executado

## Critério de aceite

Passa se o alerta aparece exatamente a partir de 30 dias antes e a baixa só é
bloqueada a partir do dia seguinte à validade. Falha em qualquer desvio de 1 dia.

## Observações

Pendência: confirmar a regra "válido até o fim do dia da validade". Se o grupo
decidir o oposto, ajustar este teste e o diagrama de estados do Lote.
