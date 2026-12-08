# ADR-G05-02 — Baixa de controlado só ocorre com autorização registrada

## Status

`proposto`

Data: 2026-12-08
Decisores: Lucas, Ariel, Luiz Gustavo

## Contexto

A RN-07 determina que fármaco controlado só é dispensado com lote válido e
autorização registrada, e a Portaria SVS/MS 344/1998 exige controle especial desses
itens. Em campo a equipe pode agir em urgência, e o farmacêutico hospitalar
autoriza a dispensação. O risco conhecido do grupo é "dispensação sem autorização
registrada". A decisão clínica é do ator (arquitetura modular, regras de integração):
o sistema registra e bloqueia a baixa, não prescreve.

## Decisão

A `MovimentacaoEstoque` de saída de item controlado só é criada se existir uma
`AutorizacaoDispensacao` registrada e vinculada a ela, com autor e horário, e sem
autorização o sistema nega a baixa e gera registro da tentativa.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A. Baixa livre e auditoria depois | Não atrasa o atendimento | Dispensação ilegal só é descoberta a posteriori | Viola RN-07 e RNF-03 |
| B. Autorização como campo texto da movimentação | Simples | Sem autor, horário nem validade verificável | Não prova a autoria exigida por RN-09 |
| C. Entidade própria `AutorizacaoDispensacao` obrigatória antes da baixa (escolhida) | Prova de autoria, bloqueio objetivo, evento imutável | Exige o farmacêutico disponível | — |

## Consequências

**Positivas**

- Nenhuma baixa de controlado fica sem autorização (RNF-03).
- Tentativas negadas ficam auditáveis (RN-09).

**Negativas / custos**

- Depende da disponibilidade do farmacêutico, o que pode atrasar a baixa em campo
  (RNF-01 mede ≤ 3 s só após a autorização existir).
- Um fluxo de exceção para urgência extrema fica fora do modelo e vira limitação
  declarada no relatório técnico.

**Impactos em outros grupos**

- G6 recebe `CONTROLADO_DISPENSADO` com o identificador da autorização.
- G3 continua dono da decisão clínica; G5 não valida conduta.

## Como verificar

CT-G05-01 (baixa autorizada) e CT-G05-02 (baixa sem autorização negada).
Diagrama de sequência UC-G05-01 e classe `AutorizacaoDispensacao`.
