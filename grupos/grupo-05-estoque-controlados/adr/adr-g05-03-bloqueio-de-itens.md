# ADR-G05-03 — Bloqueio de Itens Vencidos ou Suspeitos

- **Status:** Proposto
- **Data:** 08/12/2026
- **Responsável:** G05 — Estoque de Fármacos Controlados

## 1. Contexto

Medicamentos vencidos ou sob suspeita sanitária não podem continuar disponíveis para dispensação ou consumo.

O sistema precisa representar o estado de cada lote e permitir o bloqueio de itens quando houver necessidade.

## 2. Decisão

O lote possuirá um atributo de status para representar sua situação no estoque.

Os estados definidos no modelo são:

- `Disponivel`
- `Vencido`
- `Travado`
- `Esgotado`

O bloqueio de um item deverá exigir o registro de um motivo e do responsável pela ação.

Lotes vencidos ou travados não poderão ser utilizados em novas dispensações ou consumos.

## 3. Justificativa

A utilização de estados permite identificar a situação de cada lote e aplicar regras de validação antes de qualquer movimentação de saída.

A exigência de justificativa também permite manter a rastreabilidade dos bloqueios realizados.

## 4. Consequências

- O sistema deverá verificar o status e a validade do lote antes da dispensação.
- O bloqueio deverá registrar motivo, responsável e data/hora.
- A alteração de status deverá ser refletida no histórico de movimentações.
- O evento `ITEM_TRAVADO` deverá ser publicado para o G06.

## 5. Requisitos relacionados

- RF-G05-03
- RF-G05-06
- RF-G05-08
- RNF-G05-02
- RNF-G05-05