# ADR-G05-05 — Reposição e Conciliação de Estoque

- **Status:** Proposto
- **Data:** 08/12/2026
- **Responsável:** G05 — Estoque de Fármacos Controlados

## 1. Contexto

O módulo G05 precisa manter as maletas de emergência abastecidas e permitir a conferência entre o estoque físico e o saldo registrado no sistema.

O consumo ou a redução do saldo pode indicar a necessidade de reposição. Já a conciliação permite identificar diferenças entre as quantidades físicas e registradas.

## 2. Decisão

O G05 deverá permitir a solicitação de reposição após o consumo ou a redução do saldo de estoque.

Também deverá permitir a conciliação do estoque da maleta, comparando:

- Quantidade física encontrada.
- Quantidade registrada no sistema.
- Diferenças identificadas entre os valores.

As divergências deverão ser registradas e o resultado da conciliação deverá ser publicado para o G06 por meio do evento `ESTOQUE_CONCILIADO`.

A conciliação não deverá realizar ajustes automáticos no estoque sem uma ação específica de registro e validação.

## 3. Justificativa

A solicitação de reposição ajuda a manter as maletas abastecidas, enquanto a conciliação permite identificar divergências e preservar a confiabilidade das informações de estoque.

## 4. Consequências

- O sistema deverá permitir identificar quando existe necessidade de reposição.
- O processo de conciliação deverá registrar o resultado da comparação.
- As divergências deverão ficar disponíveis para análise.
- O evento `ESTOQUE_CONCILIADO` deverá ser publicado para o G06.

## 5. Requisitos relacionados

- RF-G05-05
- RF-G05-07
- RF-G05-08
- RNF-G05-01
- RNF-G05-02