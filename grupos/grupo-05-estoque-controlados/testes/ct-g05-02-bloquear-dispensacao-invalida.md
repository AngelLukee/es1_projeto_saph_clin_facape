# CT-G05-02 — Bloquear dispensação de lote vencido, travado ou sem autorização

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-02 |
| **Requisito rastreado** | RF-G05-03, RF-G05-04 (também RNF-G05-03) |
| **Caso de uso** | UC-G05-01, UC-G05-02 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Garante que o sistema nega a baixa quando o lote está vencido, travado por suspeita
sanitária ou quando não há autorização registrada, sem afetar os outros lotes.

## Pré-condições

- Item `MORFINA-10MG` com três lotes: `L-VENC` (validade passada), `L-TRAV` (travado com motivo "suspeita sanitária") e `L-OK` (ativo, autorizado).

## Dados de entrada

| Caso | Lote | Autorização | Esperado |
| --- | --- | --- | --- |
| A | L-VENC | registrada | negada: `LOTE_VENCIDO` |
| B | L-TRAV | registrada | negada: `LOTE_TRAVADO` |
| C | L-OK | ausente | negada: `SEM_AUTORIZACAO` |

## Passos

1. Para cada caso, tentar registrar consumo de 1 unidade.
2. Consultar o saldo do lote e o registro de tentativas.
3. Confirmar que `L-OK` com autorização continua dispensável.

## Resultado esperado

- Nos casos A, B e C a baixa é negada com o motivo indicado e o saldo não muda.
- Cada tentativa negada gera registro auditável (autor, ação, entidade, horário).
- O lote travado exibe o motivo da trava registrado em UC-G05-04.
- `L-OK` com autorização continua aceitando baixa.

## Resultado obtido

não executado

## Critério de aceite

Passa se os três casos forem negados sem alterar saldo e `L-OK` seguir dispensável.
Falha se qualquer baixa indevida for aceita.

## Observações

Decisões em ADR-G05-01 (trava por lote) e ADR-G05-02 (autorização obrigatória).
