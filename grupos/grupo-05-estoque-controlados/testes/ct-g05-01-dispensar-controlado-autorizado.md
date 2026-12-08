# CT-G05-01 — Dispensar controlado com autorização e lote válido

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-01 |
| **Requisito rastreado** | RF-G05-01, RF-G05-02, RF-G05-04, RF-G05-08 (também RNF-G05-01, RNF-G05-02, RNF-G05-03) |
| **Caso de uso** | UC-G05-01 (`<<include>>` UC-G05-02) |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Garante que a baixa de um controlado com autorização registrada e lote válido
reduz o saldo do lote, vincula autor e prontuário e publica o evento.

## Pré-condições

- Maleta `MAL-01` com item controlado `MORFINA-10MG`, lote `L-2027-01` ativo, validade futura, saldo 5.
- `AutorizacaoDispensacao` registrada pelo farmacêutico para o item e o lote.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `item_id` | MORFINA-10MG |
| `lote` | L-2027-01 |
| `quantidade` | 1 |
| `responsavel_id` | profissional da equipe de intervenção |
| `prontuario_id` | prontuário do paciente atendido |

## Passos

1. A equipe registra o consumo informando item, lote, quantidade, responsável e prontuário.
2. O sistema valida lote (ativo, não vencido) e a existência da autorização.
3. O sistema cria a `MovimentacaoEstoque` de saída e baixa o saldo do lote.
4. O sistema publica `CONTROLADO_DISPENSADO`.

## Resultado esperado

- Saldo de `L-2027-01` passa de 5 para 4.
- Movimentação liga lote → paciente (prontuário) → profissional e referencia a autorização.
- Evento `CONTROLADO_DISPENSADO` publicado com autor, ação, entidade e horário.
- Registro concluído em ≤ 3 s (RNF-G05-01).

## Resultado obtido

não executado

## Critério de aceite

Passa se o saldo reduz em 1, a movimentação contém lote, prontuário, responsável e
autorização, e o evento é publicado. Falha se qualquer um faltar.

## Observações

Decisão registrada em ADR-G05-02. Confirmar com G3 o envio de `lote` no contrato C4.
