# UC-G05-04 — Bloquear itens vencidos ou suspeitos

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G05-04 |
| **Módulo** | G05 — Estoque de Farmacos controlados |
| **Ator primário** | FarmaceuticoHospitalar |
| **Atores secundários** | EquipeIntervencao, Sistema de auditoria (G06) |
| **Objetivo** | Bloquear item vencido ou sob suspeita sanitária para impedir uso em atendimento e registrar a ocorrência |
| **Requisitos rastreados** | RF-G05-03, RF-G05-06, RF-G05-08 |
| **Prioridade** | essencial |

## Pré-condições

- O item e o lote existem no cadastro/estoque de uma maleta 
- Há identificação de vencimento, avaria ou suspeita sanitária associada ao lote

## Pós-condições

- **Sucesso:** o lote passa para o estado travado (`Bloqueado`/`Travado`) com motivo obrigatório registrado, fica indisponível para novas dispensações/consumos e o evento `ITEM_TRAVADO` é publicado para G06
- **Falha:** o item não tem o travamento concluído com segurança caso falte motivo obrigatório ou alguma identificação válida. A tentativa e o motivo são registrados para auditoria

## Fluxo principal

1. O farmacêutico hospitalar localiza o item e o lote a serem travados ou recebe o alerta de vencimento ou suspeita sanitária
2. O farmacêutico seleciona a opção de travar item e informa o motivo obrigatório e o responsável pelo registro
3. O sistema valida o motivo informado e o lote correspondente
4. O sistema altera o estado do lote para travado, impede sua seleção em fluxos de consumo ou dispensação e registra a data/hora e o autor do bloqueio
5. O sistema publica o evento sensível `ITEM_TRAVADO` para G06 conforme o contrato C5
6. O sistema confirma o travamento do item ao farmacêutico hospitalar

> Escreva no presente do indicativo, uma ação por passo, sem detalhe de interface.

## Fluxos alternativos

### FA-01 — Sinalização iniciada pela equipe de intervenção em campo

- **Condição:** a equipe de intervenção identifica item vencido ou sob suspeita sanitária durante o manuseio na maleta (`<<extend>>` de `UC-G05-01` ou durante campo)
- **Passos:** A equipe de intervenção registra a sinalização do item suspeito com o motivo observado 2. O sistema marca o item com restrição pendente de validação e notifica o `FarmaceuticoHospitalar`
- **Reconvergência:** retorna ao passo 3 do fluxo principal para consolidação/validação do travamento e emissão de `ITEM_TRAVADO`

## Fluxos de exceção

### FE-01 — Travamento sem motivo obrigatório informado

- **Condição:** o usuário tenta travar o item sem preencher o motivo da suspeita sanitária
- **Passos:** 1. O sistema rejeita a operação e exige o preenchimento do motivo obrigatório. 2. O sistema registra o evento com resultado `NEGADO` para G06
- **Estado final:** o item permanece sem travamento formal concluído, nenhuma alteração definitiva de bloqueio é confirmada

### FE-02 — 

- **Condição:** o identificador do item ou o lote informado não é encontrado no estoque.
- **Passos:** 1. O sistema informa que o item/lote não foi localizado. 2. O sistema registra a falha para auditoria com resultado `ERRO` ou `NEGADO`.
- **Estado final:** nenhum item é alterado no estoque.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RN-08 | Passos 2, 4, FA-01 e FE-01 — item vencido ou sob suspeita sanitária é travado para uso imediato |
| RN-09 | Passos 4, 5, FE-01 e FE-02 — toda ação sensível gera evento imutável com autor, ação, entidade e horário |


## Relacionamentos

- `<<extend>>` **UC-G05-01 Registrar Consumo em Campo** — extensão disparada quando o item apresenta suspeita sanitária ou vencimento durante o manuseio em campo

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| ItemEstoque / Lote | `item_id`, `lote`, `validade`, `status`/`bloqueado` | G05 |
| MovimentacaoEstoque | `tipo_movimentacao`, `motivo`, `data_hora`, `responsavel_id` | G05 |
| EventoAuditoria (via C5) | `tipo` (`ITEM_TRAVADO`), `ator_id`, `entidade_id`, `ocorrido_em`, `resultado`, `justificativa` | G05 → G06 |

## Critérios de aceite

- [ ] Item vencido ou com suspeita sanitária recebe travamento com motivo obrigatório registrado
- [ ] Item travado não pode ser dispensado ou consumido em novos atendimentos
- [ ] Evento `ITEM_TRAVADO` é enviado a G06 com dados da ação e do responsável

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G05-03 | pendente | pendente | pendente |
| RF-G05-06 | pendente | pendente | pendente |
| RF-G05-08 | pendente | pendente | pendente |