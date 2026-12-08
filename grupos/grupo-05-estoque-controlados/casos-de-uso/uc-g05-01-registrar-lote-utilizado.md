# UC-G05-01 — Registro de consumos em campo

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G05-01 |
| **Módulo** | G05 — Estoque de Farmacos controlados |
| **Ator primário** | Equipe intervencao |
| **Atores secundários** | FarmaceuticoHospitalar, Sistema de auditoria (G06) |
| **Objetivo** | Registar os consumos/farmacos utilizados em campo |
| **Requisitos rastreados** | RF-G05-01, RF-G05-02, RF-G05-03, RF-G05-05, RF-G05-08 |
| **Prioridade** | essencial |

## Pré-condições

- Existe atendimento/prontuario ativo em (Contrato C4 'consumo_farmaco' de G03) e uma maleta vinculada à equipe
- O item que foi consumido em campo possui lote identificado no estoque da maleta

## Pós-condições

- **Sucesso:** Saldo do lote foi atualizado, movimentação foi registrada e evento sensível publicado no G06
- **Falha:** Nenhum abatimento indevido de saldo é gravado, o motivo da falha vai ser registrado e notificado

## Fluxo principal

1. A equipe de intervenção informa o consumo do item da maleta (`item_id`, `lote`, `quantidade`, `via`/`horario`, `responsavel_id`, `prontuario_id`)
2. O sistema vai validar os campos obrigatórios e localizar o lote da maleta
3. O sistema executa a validação do lote e validade (`<<include>>`)
4. O sistema atualiza o saldo do lote e registra a movimentação de saida.
5. O sistema publica o evento sensível correspondente para o G06 (`CONTROLADO_DISPENSADO`, no entanto, quando aplicável)
6. O sistema confirma o registro do consumo ao usuário


> Escreva no presente do indicativo, uma ação por passo, sem detalhe de interface.

## Fluxos alternativos

### FA-01 — Item consumido exige reposição do mesmo na maleta

- **Condição:** após o registro do consumo, o saldo atinge um nível mínimo ou requere reposição (`<<extend>>` de solicitação de reposição)
- **Passos:** 1. O sistema sinaliza a necessidade de reposição do material 2. O sistema gera a solicitação para o `FarmaceuticoHospitalar`
- **Reconvergência:** retorna ao passo 6 do fluxo principal.

## Fluxos de exceção

### FE-01 — Lote está vencido ou item está bloqueado/travado

- **Condição:** faltam campos obrigatórios do contrato `C4` ou o lote não consta na maleta
- **Passos:** 1. O sistema rejeita o lançamento e aponta os campos/dados inconsistentes 2. O sistema registra o resultado da falha para a auditoria
- **Estado final:** movimentação não gravada. A ocorrência fica pendente de correção pela equipe

## Regras de negócio aplicadas

| Regra | Descrição |
| --- | --- |
| RN-08 | passo 3 e FE-01 - impede o uso de item vencido ou sob bloqueio sanitário |
| RN-09 | passo 5 e FE-01 - registra auditável de evento sensível|
| RN-11 | passos 1 e 4 - vincula ao prontuário respeitando acesso por necessidade |


## Relacionamentos

- `<<include>>` *UC-G05-02* — obrigatório em todo consumo para verificar validade e status sanitário do lote
- `<<extend>>` *UC-G04-04* — extensão condicional quando a equipe identifica alguma suspeita sanitária durante o uso
- `<<extend>>` *UC-G04-03* — extensão condicional quando exige reposição da maleta

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Consumo/prontuário | `item_id`, `lote`, `quantidade`, `via`/`horario`, `responsavel_id`, `prontuario_id` | Contrato C4 (G03) |
| Lote / ItemEstoque | `lote`, `validade`, `saldo`, `status` | G05 |
| MovimentacaoEstoque | `quantidade`, `data_hora`, `responsavel_id`, `tipo_movimentacao` | G05 |

## Critérios de aceite

- [ ] Nenhum consumo de lote vencido ou travado é irá ser concluído como válido
- [ ] Todo consumo válido atualiza o saldo por lote e gera um evento para G06
- [ ] Falhas na validação não deixam saldo inconsistente na maleta

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G05-01 | pendente | pendente | pendente |
| RF-G05-02 | pendente | pendente | pendente |
| RF-G05-03 | pendente | pendente | pendente |
| RF-G05-05 | pendente | pendente | pendente |
| RF-G05-08 | pendente | pendente | pendente |
