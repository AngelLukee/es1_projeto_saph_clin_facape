# UC-G05-02 — Dispensar Controlado

## Identificação

| Campo | Valor |
|---|---|
| **ID** | UC-G05-02 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | FarmaceuticoHospitalar |
| **Atores secundários** | EquipeIntervencao, Sistema de auditoria (G06) |
| **Objetivo** | Realizar a dispensação de medicamentos controlados mediante autorização farmacêutica, validando lote, validade e disponibilidade do estoque |
| **Requisitos rastreados** | RF-G05-02, RF-G05-03, RF-G05-04, RF-G05-08 |
| **Prioridade** | essencial |

## Pré-condições

- O item controlado está cadastrado no estoque de uma maleta.
- O lote do medicamento está identificado e possui registro de validade.
- Existe uma solicitação de dispensação vinculada a um atendimento/prontuário.
- O responsável pela dispensação está identificado.

## Pós-condições

- **Sucesso:** a autorização farmacêutica é registrada, o saldo do lote é atualizado, a movimentação de saída é registrada e o evento sensível `CONTROLADO_DISPENSADO` é publicado para G06.
- **Falha:** a dispensação não é concluída, o saldo do lote permanece inalterado e o resultado da tentativa é registrado para auditoria.

## Fluxo principal

1. O farmacêutico hospitalar recebe a solicitação de dispensação do medicamento controlado.
2. O sistema identifica o item, o lote, a quantidade solicitada e o prontuário relacionado.
3. O sistema verifica a disponibilidade do lote no estoque da maleta.
4. O sistema valida a validade e o estado sanitário do lote.
5. O farmacêutico hospitalar analisa a solicitação e informa a autorização da dispensação.
6. O sistema registra a autorização, incluindo responsável, data/hora, justificativa e status.
7. O sistema atualiza o saldo disponível do lote conforme a quantidade dispensada.
8. O sistema registra a movimentação de saída no estoque.
9. O sistema publica o evento sensível `CONTROLADO_DISPENSADO` para G06 conforme o contrato C5.
10. O sistema confirma a dispensação ao farmacêutico hospitalar.

## Fluxos alternativos

### FA-01 — Autorização farmacêutica rejeitada

- **Condição:** o farmacêutico hospitalar não autoriza a dispensação.
- **Passos:**
  1. O farmacêutico hospitalar rejeita a solicitação e informa a justificativa.
  2. O sistema registra a rejeição da autorização.
  3. O sistema mantém o saldo do lote inalterado.
  4. O sistema registra o resultado da operação para auditoria.
- **Estado final:** a dispensação não é realizada.

### FA-02 — Quantidade solicitada disponível parcialmente

- **Condição:** o lote possui quantidade disponível inferior à quantidade solicitada.
- **Passos:**
  1. O sistema informa a quantidade disponível no lote.
  2. O farmacêutico hospitalar avalia a solicitação.
  3. O farmacêutico hospitalar decide se a dispensação parcial será autorizada ou rejeitada.
  4. Caso autorizada, o sistema registra a quantidade efetivamente dispensada e atualiza o saldo correspondente.
- **Reconvergência:** retorna ao passo 8 do fluxo principal, quando houver dispensação parcial autorizada.

## Fluxos de exceção

### FE-01 — Lote vencido ou travado

- **Condição:** o lote está vencido ou possui estado sanitário travado.
- **Passos:**
  1. O sistema identifica a condição irregular do lote.
  2. O sistema rejeita a dispensação.
  3. O sistema registra o resultado da tentativa para auditoria.
- **Estado final:** nenhum saldo é descontado e a dispensação não é concluída.

### FE-02 — Ausência de autorização farmacêutica

- **Condição:** a solicitação não possui autorização farmacêutica registrada.
- **Passos:**
  1. O sistema identifica a ausência de autorização.
  2. O sistema impede a continuidade da dispensação.
  3. O sistema registra a tentativa para auditoria.
- **Estado final:** a dispensação não é realizada e o saldo permanece inalterado.

### FE-03 — Saldo insuficiente

- **Condição:** a quantidade disponível no lote é insuficiente para atender à solicitação e não existe autorização para dispensação parcial.
- **Passos:**
  1. O sistema identifica a insuficiência de saldo.
  2. O sistema informa a quantidade disponível.
  3. O sistema rejeita a operação.
  4. O sistema registra a ocorrência para auditoria.
- **Estado final:** nenhuma baixa indevida é realizada.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
|---|---|
| RN-07 | Passos 5 e 6 — exige autorização farmacêutica registrada antes da dispensação do medicamento controlado |
| RN-08 | Passos 3 e 4, FE-01 — impede dispensação de lote vencido ou travado |
| RN-09 | Passos 8 e 9, FA-01 e FE-02 — registra eventos sensíveis para auditoria |
| RNF-G05-02 | Preserva a rastreabilidade entre lote, paciente e profissional |
| RNF-G05-03 | Impede qualquer dispensação sem autorização registrada |

## Relacionamentos

- `<<include>>` **Validar Lote e Validade** — validação obrigatória das condições do lote antes de permitir a dispensação.
- Relaciona-se ao **UC-G05-01 Registrar Consumo em Campo**, pois ambos dependem da validação de lote, validade e disponibilidade do estoque.

## Dados manipulados

| Entidade | Dado | Origem |
|---|---|---|
| ItemEstoque | `idItem`, `nome`, `status` | G05 |
| Lote | `idLote`, `numeroLote`, `dataValidade`, `quantidadeDisponivel`, `status` | G05 |
| AutorizacaoDispensacao | `idAutorizacao`, `dataHora`, `justificativa`, `status`, `responsavelAutorizacao` | G05 |
| MovimentacaoEstoque | `idMovimentacao`, `tipo`, `quantidade`, `dataHora`, `justificativa` | G05 |
| Atendimento/Prontuário | `prontuario_id`, `responsavel_id` | Contrato C4 (G03) |
| EventoAuditoria (via C5) | `tipo`, `ator_id`, `entidade_id`, `ocorrido_em`, `resultado` | G05 → G06 |

## Critérios de aceite

- [ ] Toda dispensação de medicamento controlado exige autorização farmacêutica registrada.
- [ ] Nenhum lote vencido ou travado pode ser dispensado.
- [ ] O saldo do lote é atualizado conforme a quantidade efetivamente dispensada.
- [ ] Toda dispensação autorizada gera uma movimentação de saída.
- [ ] O evento `CONTROLADO_DISPENSADO` é publicado para G06.
- [ ] A operação mantém a rastreabilidade entre lote, paciente e profissional.
- [ ] Tentativas de dispensação rejeitadas não provocam baixa indevida no estoque.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
|---|---|---|---|
| RF-G05-02 | Diagrama de classes | Pendente | Pendente |
| RF-G05-03 | Diagrama de classes | Máquina de estados do lote | Pendente |
| RF-G05-04 | Diagrama de classes | Pendente | Pendente |
| RF-G05-08 | Diagrama de classes | Pendente | Pendente |