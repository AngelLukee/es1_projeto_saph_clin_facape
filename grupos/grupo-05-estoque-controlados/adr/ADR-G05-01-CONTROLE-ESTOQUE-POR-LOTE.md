# ADR-G05-01 — Controle de Estoque por Lote

- **Status:** Proposto
- **Data:** 08/12/2026
- **Responsável:** G05 — Estoque de Fármacos Controlados

## 1. Contexto

O módulo G05 precisa controlar os medicamentos e insumos armazenados nas maletas de emergência, considerando quantidade disponível, lote e validade.

Controlar somente a quantidade total de um item não permite identificar quais unidades pertencem a um lote específico nem impedir a utilização de produtos vencidos.

## 2. Decisão

O estoque será controlado por item e por lote.

A entidade `ItemEstoque` representa o medicamento ou insumo cadastrado, enquanto `Lote` registra informações específicas de cada lote, incluindo número, data de fabricação, data de validade, quantidade disponível e status.

As movimentações de entrada, saída e ajuste serão registradas pela entidade `MovimentacaoEstoque`.

## 3. Justificativa

Essa organização permite:

- Consultar a quantidade disponível de cada lote.
- Identificar produtos próximos do vencimento.
- Impedir a utilização de lotes vencidos ou travados.
- Manter o histórico das movimentações do estoque.
- Preservar a rastreabilidade dos medicamentos.

## 4. Consequências

- O sistema precisará identificar o lote relacionado a cada movimentação.
- A baixa de estoque deverá atualizar a quantidade disponível do lote correspondente.
- Não será suficiente consultar apenas o saldo geral do item.
- Os diagramas e o dicionário de dados deverão manter essa separação entre item e lote.

## 5. Requisitos relacionados

- RF-G05-01
- RF-G05-02
- RF-G05-03
- RNF-G05-02