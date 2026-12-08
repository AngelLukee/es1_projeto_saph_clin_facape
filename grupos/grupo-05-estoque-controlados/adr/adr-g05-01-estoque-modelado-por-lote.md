# ADR-G05-01 — Estoque é modelado por lote, não por quantidade total

## Status

`proposto`

Data: 2026-12-02
Decisores: Lucas, Ariel, Luiz Gustavo

## Contexto

Maletas de emergência levam o mesmo fármaco em lotes diferentes, cada um com
validade e fabricante próprios. A RN-08 exige travar item vencido ou sob suspeita
sanitária, e a RN-07 exige lote válido para dispensar controlado. Um recolhimento
sanitário atinge um lote específico, não o fármaco inteiro. O README do grupo
lista como risco conhecido "modelar estoque apenas como quantidade (perde lote e
validade)". O contrato C4 (`consumo_farmaco`) já traz `lote` como campo obrigatório.

## Decisão

O sistema modela o estoque como `ItemEstoque` que possui um ou mais `Lote`, e cada
`Lote` guarda validade, saldo e estado (ativo, travado, vencido), de modo que
saldo, validade e bloqueio pertencem ao lote.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A. Saldo único por item na maleta | Modelo simples, baixa rápida | Não rastreia validade nem recolhimento; não atende C4 | Viola RN-07/RN-08 e RNF-02 |
| B. Saldo por item + lista de validades solta | Menos classes | Baixa não sabe de qual lote sair; conciliação ambígua | Perde o vínculo lote → paciente → profissional |
| C. Saldo por lote (escolhida) | Rastreio sanitário, trava seletiva, alerta de vencimento | Mais entidades e cadastro de lote na reposição | — |

## Consequências

**Positivas**

- Travar um lote suspeito não bloqueia os demais lotes do mesmo fármaco.
- Alerta de vencimento (RNF-04) e rastreabilidade (RNF-02) saem do próprio modelo.

**Negativas / custos**

- A equipe em campo precisa informar o lote a cada consumo (campo obrigatório em C4).
- A reposição precisa cadastrar o lote novo, o que aumenta o trabalho do farmacêutico.

**Impactos em outros grupos**

- G3 deve enviar `lote` em `consumo_farmaco` (já obrigatório em C4); sem mudança de contrato.
- G6 recebe `lote` nos eventos `CONTROLADO_DISPENSADO` e `ITEM_TRAVADO`.

## Como verificar

CT-G05-02 (lote vencido ou travado é bloqueado sem afetar outro lote) e
CT-G05-03 (alerta de vencimento no limite de 30 dias). Classes `ItemEstoque` e
`Lote` no diagrama de classes e no dicionário de dados.
