# UC-G05-05 — Conciliar Estoque da Maleta

## Identificação

| Campo | Valor |
|---|---|
| **ID** | UC-G05-05 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | FarmaceuticoHospitalar |
| **Atores secundários** | EquipeIntervencao, Sistema de auditoria (G06) |
| **Objetivo** | Comparar o estoque físico da maleta com o saldo registrado no sistema, identificando e registrando possíveis divergências |
| **Requisitos rastreados** | RF-G05-07, RF-G05-08 |
| **Prioridade** | essencial |

## Pré-condições

- A maleta está cadastrada no sistema.
- Os itens e seus respectivos lotes estão registrados no estoque da maleta.
- O farmacêutico hospitalar possui acesso às informações do estoque.
- A maleta está disponível para realização da conferência física.

## Pós-condições

- **Sucesso:** a conferência física é comparada com o saldo registrado, o resultado da conciliação é registrado e o evento `ESTOQUE_CONCILIADO` é publicado para G06.
- **Falha:** a conciliação não é concluída, os dados do estoque permanecem inalterados e a falha é registrada para auditoria.

## Fluxo principal

1. O farmacêutico hospitalar seleciona a maleta que será conciliada.
2. O sistema consulta o saldo registrado de cada item e lote da maleta.
3. O farmacêutico hospitalar realiza a contagem física dos itens existentes na maleta.
4. O sistema recebe os dados da contagem física.
5. O sistema compara as quantidades físicas com as quantidades registradas para cada item e lote.
6. O sistema identifica se existem divergências entre o estoque físico e o estoque registrado.
7. O sistema registra o resultado da conciliação, incluindo as divergências encontradas ou a ausência delas.
8. O sistema consolida o resultado da conciliação.
9. O sistema publica o evento sensível `ESTOQUE_CONCILIADO` para G06 conforme o contrato C5.
10. O sistema apresenta o resultado da conciliação ao farmacêutico hospitalar.

## Fluxos alternativos

### FA-01 — Estoque físico corresponde ao saldo registrado

- **Condição:** as quantidades físicas conferidas correspondem às quantidades registradas no sistema.
- **Passos:**
  1. O sistema identifica que não existem divergências.
  2. O sistema registra a ausência de divergências.
  3. O sistema consolida o resultado da conciliação.
  4. O sistema publica o evento `ESTOQUE_CONCILIADO` para G06.
- **Reconvergência:** retorna ao passo 10 do fluxo principal.

### FA-02 — Divergências identificadas

- **Condição:** as quantidades físicas são diferentes das quantidades registradas no sistema.
- **Passos:**
  1. O sistema identifica os itens e lotes com divergências.
  2. O sistema registra as quantidades físicas e registradas correspondentes.
  3. O sistema consolida as divergências encontradas.
  4. O sistema publica o evento `ESTOQUE_CONCILIADO` para G06.
- **Reconvergência:** retorna ao passo 10 do fluxo principal.

## Fluxos de exceção

### FE-01 — Maleta não localizada

- **Condição:** a maleta informada não existe ou não está cadastrada no sistema.
- **Passos:**
  1. O sistema tenta localizar a maleta.
  2. O sistema identifica que a maleta não foi encontrada.
  3. O sistema informa a inconsistência ao farmacêutico hospitalar.
  4. O sistema registra a falha para auditoria.
- **Estado final:** a conciliação não é iniciada.

### FE-02 — Dados incompletos da contagem física

- **Condição:** a contagem física não contém informações suficientes para comparar os itens e seus respectivos lotes.
- **Passos:**
  1. O sistema identifica os dados ausentes.
  2. O sistema informa as inconsistências ao farmacêutico hospitalar.
  3. O sistema solicita a complementação das informações.
- **Estado final:** a conciliação permanece pendente até a correção dos dados.

### FE-03 — Item ou lote não identificado

- **Condição:** durante a contagem física, um item ou lote não possui identificação correspondente no estoque registrado.
- **Passos:**
  1. O sistema identifica o item ou lote não correspondente.
  2. O sistema registra a ocorrência como divergência.
  3. O sistema inclui a ocorrência no resultado da conciliação.
- **Estado final:** a ocorrência fica registrada para análise do farmacêutico hospitalar.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
|---|---|
| RF-G05-07 | Passos 3 a 7 — compara o estoque físico com o saldo registrado e identifica divergências |
| RN-09 | Passo 9 — publica evento sensível de conciliação para auditoria |
| RNF-G05-02 | Preserva a rastreabilidade das informações dos lotes e das movimentações do estoque |

## Relacionamentos

- Relaciona-se ao **UC-G05-01 Registrar Consumo em Campo**, pois os consumos registrados influenciam o saldo do estoque utilizado na conciliação.
- Relaciona-se ao **UC-G05-03 Solicitar Reposição de Maleta**, pois divergências identificadas podem exigir análise e eventual necessidade de reposição.

## Dados manipulados

| Entidade | Dado | Origem |
|---|---|---|
| Maleta | `idMaleta`, `identificacao`, `localizacao`, `status`, `dataUltimaConferencia` | G05 |
| ItemEstoque | `idItem`, `nome`, `unidadeMedida`, `status` | G05 |
| Lote | `idLote`, `numeroLote`, `dataValidade`, `quantidadeDisponivel`, `status` | G05 |
| MovimentacaoEstoque | `idMovimentacao`, `tipo`, `quantidade`, `dataHora`, `justificativa` | G05 |
| Resultado da conciliação | Quantidade física, quantidade registrada, divergências identificadas e resultado da conferência | G05 |
| EventoAuditoria (via C5) | `tipo` (`ESTOQUE_CONCILIADO`), `ator_id`, `entidade_id`, `ocorrido_em`, `resultado` | G05 → G06 |

## Critérios de aceite

- [ ] O sistema permite selecionar uma maleta para conciliação.
- [ ] O sistema consulta os saldos registrados por item e lote.
- [ ] A contagem física é comparada com os saldos registrados.
- [ ] O sistema identifica e registra as divergências encontradas.
- [ ] O sistema registra quando não existem divergências.
- [ ] O resultado da conciliação é consolidado.
- [ ] O evento `ESTOQUE_CONCILIADO` é publicado para G06.
- [ ] O resultado da conciliação é apresentado ao farmacêutico hospitalar.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
|---|---|---|---|
| RF-G05-07 | Diagrama de classes | Atividades — Conciliação de estoque | Pendente |
| RF-G05-08 | Diagrama de classes | Pendente | Pendente |