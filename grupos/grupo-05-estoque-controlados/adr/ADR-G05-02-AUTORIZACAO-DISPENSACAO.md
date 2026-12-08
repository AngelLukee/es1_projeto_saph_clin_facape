# ADR-G05-02 — Autorização para Dispensação de Controlados

- **Status:** Proposto
- **Data:** 08/12/2026
- **Responsável:** G05 — Estoque de Fármacos Controlados

## 1. Contexto

A dispensação de medicamentos controlados exige autorização farmacêutica registrada. O sistema precisa impedir que uma dispensação seja concluída sem essa autorização.

Também é necessário manter informações que permitam identificar o responsável pela autorização e consultar sua situação.

## 2. Decisão

A entidade `AutorizacaoDispensacao` será utilizada para registrar as solicitações e autorizações de dispensação de medicamentos controlados.

O fluxo deverá permitir:

- Solicitar autorização.
- Registrar a justificativa.
- Identificar o responsável pela autorização.
- Autorizar ou rejeitar a solicitação.
- Consultar a situação da autorização.

A dispensação somente poderá ser concluída quando existir uma autorização válida e registrada.

## 3. Justificativa

O registro formal da autorização permite controlar quem autorizou a dispensação e evitar saídas de medicamentos controlados sem a devida aprovação.

## 4. Consequências

- A dispensação deverá verificar a autorização antes de registrar a saída.
- O sistema deverá manter o histórico da autorização.
- A identificação do responsável deverá ser preservada.
- Uma autorização rejeitada não poderá permitir a dispensação.

## 5. Requisitos relacionados

- RF-G05-02
- RF-G05-04
- RNF-G05-02
- RNF-G05-03
- RNF-G05-05