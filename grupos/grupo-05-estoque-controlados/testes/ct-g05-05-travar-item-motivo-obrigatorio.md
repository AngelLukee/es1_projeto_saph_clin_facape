# CT-G05-05 — Travar item exige motivo obrigatório

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-05 |
| **Requisito rastreado** | RF-G05-06, RF-G05-08 (evento `ITEM_TRAVADO`) |
| **Caso de uso** | UC-G05-04 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Garante que o farmacêutico só consegue travar um lote informando o motivo e que o
lote travado fica indisponível para consumo.

## Pré-condições

- Lote `L-SUSP` de `MORFINA-10MG` ativo, com saldo 3, na maleta `MAL-01`.
- Usuário autenticado como `FarmaceuticoHospitalar`.

## Dados de entrada

| Caso | Lote | Motivo |
| --- | --- | --- |
| A | L-SUSP | (vazio) |
| B | L-SUSP | suspeita sanitária: embalagem violada |
| C | L-INEXISTENTE | suspeita sanitária |

## Passos

1. Caso A: tentar travar `L-SUSP` sem motivo.
2. Caso B: travar `L-SUSP` com motivo.
3. Tentar registrar consumo de `L-SUSP` (UC-G05-01).
4. Caso C: tentar travar um lote que não existe.

## Resultado esperado

- Caso A: operação rejeitada, motivo exigido, resultado `NEGADO` registrado para G06, lote continua ativo.
- Caso B: lote passa a travado com motivo, autor e horário; evento `ITEM_TRAVADO` publicado.
- Passo 3: consumo de `L-SUSP` é negado.
- Caso C: sistema informa lote não localizado e registra a falha; nenhum item é alterado.

## Resultado obtido

não executado

## Critério de aceite

Passa se não existe lote travado sem motivo e o lote travado não aceita consumo.
Falha se qualquer travamento for concluído sem motivo.

## Observações

Deriva de UC-G05-04 (FE-01 e FE-02). Decisão por lote em ADR-G05-01.
