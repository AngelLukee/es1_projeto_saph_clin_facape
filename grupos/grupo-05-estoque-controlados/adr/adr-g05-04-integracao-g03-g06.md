# ADR-G05-04 — Integração com G03 e G06

- **Status:** Proposto
- **Data:** 08/12/2026
- **Responsável:** G05 — Estoque de Fármacos Controlados

## 1. Contexto

O módulo G05 não funciona isoladamente. Ele recebe informações de consumo do G03 e precisa disponibilizar eventos importantes para o módulo de auditoria G06.

É necessário definir como essas informações serão trocadas entre os módulos.

## 2. Decisão

O G05 consumirá o contrato C4 (`consumo_farmaco`), proveniente do G03.

As informações recebidas incluem:

- `item_id`
- `lote`
- `quantidade`
- `via`
- `horario`
- `responsavel_id`
- `prontuario_id`

Após as operações relevantes, o G05 publicará eventos sensíveis para o G06 por meio do contrato C5.

Eventos previstos:

- `CONTROLADO_DISPENSADO`
- `ITEM_TRAVADO`
- `ESTOQUE_CONCILIADO`

## 3. Justificativa

A integração por contratos mantém as responsabilidades dos módulos separadas e permite que o G05 controle o estoque sem assumir funções de outros grupos.

A publicação dos eventos também permite que as ações relevantes sejam acompanhadas pelo módulo de auditoria.

## 4. Consequências

- O G05 deverá respeitar os campos definidos no contrato C4.
- Os eventos publicados deverão conter informações suficientes para permitir sua identificação e auditoria, conforme o contrato C5.
- O G05 não deverá assumir as responsabilidades de prescrição ou conduta clínica do G03.
- O G05 não deverá assumir a responsabilidade pela compilação dos indicadores gerais do G06.

## 5. Requisitos relacionados

- RF-G05-01
- RF-G05-08
- RNF-G05-02
- RNF-G05-05