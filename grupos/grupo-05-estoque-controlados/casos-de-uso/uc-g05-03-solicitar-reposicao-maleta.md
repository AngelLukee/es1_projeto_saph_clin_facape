# UC-G05-03 — Solicitar Reposição de Maleta

## Identificação

| Campo | Valor |
|---|---|
| **ID** | UC-G05-03 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | FarmaceuticoHospitalar |
| **Atores secundários** | EquipeIntervencao |
| **Objetivo** | Gerar uma solicitação de reposição de itens da maleta após consumo ou redução do saldo disponível |
| **Requisitos rastreados** | RF-G05-05 |
| **Prioridade** | essencial |

## Pré-condições

- Existe uma maleta cadastrada e vinculada a uma equipe de intervenção.
- Os itens e seus respectivos lotes estão registrados no estoque da maleta.
- Existe registro de consumo ou identificação de redução do saldo disponível.
- O responsável pela solicitação está identificado.

## Pós-condições

- **Sucesso:** uma solicitação de reposição é registrada, contendo a identificação da maleta e dos itens que necessitam de reposição, e fica disponível para acompanhamento pelo farmacêutico hospitalar.
- **Falha:** a solicitação não é gerada e o sistema registra o motivo da falha.

## Fluxo principal

1. O sistema identifica a necessidade de reposição após o registro de consumo ou a redução do saldo de um item.
2. O sistema localiza a maleta relacionada à necessidade de reposição.
3. O sistema identifica os itens e os respectivos lotes que necessitam de reposição.
4. O sistema consulta o saldo disponível de cada item.
5. O sistema identifica os itens cujo saldo está abaixo do estoque mínimo configurado ou que necessitam de reposição em decorrência do consumo.
6. O sistema reúne os dados dos itens e suas respectivas quantidades necessárias.
7. O sistema gera a solicitação de reposição vinculada à maleta.
8. O sistema disponibiliza a solicitação para o farmacêutico hospitalar.
9. O sistema confirma o registro da solicitação.

## Fluxos alternativos

### FA-01 — Consumo não gera necessidade de reposição

- **Condição:** após o registro do consumo, o saldo permanece dentro do limite mínimo configurado.
- **Passos:**
  1. O sistema verifica que o saldo disponível não atingiu o nível mínimo.
  2. O sistema não gera solicitação de reposição.
  3. O sistema mantém o saldo atualizado.
- **Estado final:** o consumo permanece registrado sem necessidade de reposição.

### FA-02 — Necessidade de reposição identificada pelo farmacêutico

- **Condição:** o farmacêutico hospitalar identifica a necessidade de reposição ao consultar o estoque da maleta.
- **Passos:**
  1. O farmacêutico hospitalar consulta o estoque da maleta.
  2. O sistema apresenta os itens com saldo reduzido ou abaixo do estoque mínimo.
  3. O farmacêutico hospitalar seleciona os itens que necessitam de reposição.
  4. O sistema reúne os itens selecionados e suas quantidades necessárias.
  5. O sistema gera a solicitação de reposição.
- **Reconvergência:** retorna ao passo 8 do fluxo principal.

## Fluxos de exceção

### FE-01 — Maleta não localizada

- **Condição:** a maleta relacionada à necessidade de reposição não é encontrada.
- **Passos:**
  1. O sistema identifica que a maleta não está cadastrada ou vinculada ao registro informado.
  2. O sistema informa que não foi possível localizar a maleta.
  3. O sistema registra a falha para auditoria.
- **Estado final:** nenhuma solicitação de reposição é gerada.

### FE-02 — Item não localizado no estoque

- **Condição:** um dos itens identificados para reposição não possui cadastro ou registro correspondente no estoque da maleta.
- **Passos:**
  1. O sistema identifica a inconsistência do item.
  2. O sistema informa qual item não foi localizado.
  3. O sistema registra a ocorrência para auditoria.
- **Estado final:** a solicitação referente ao item inconsistente não é gerada até a regularização dos dados.

### FE-03 — Dados insuficientes para gerar a solicitação

- **Condição:** faltam informações necessárias para identificar a maleta, o item ou a quantidade necessária.
- **Passos:**
  1. O sistema identifica os dados ausentes ou inconsistentes.
  2. O sistema informa as pendências.
  3. O sistema impede a geração da solicitação com dados incompletos.
- **Estado final:** a solicitação não é registrada.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
|---|---|
| RF-G05-05 | Passos 1, 5 e 7 — gera solicitação de reposição após consumo ou redução do saldo |
| RNF-G05-02 | Mantém a identificação dos itens e lotes relacionados ao estoque da maleta |
| Regra de estoque mínimo | Passo 5 — considera o estoque mínimo configurado para identificar necessidade de reposição |

## Relacionamentos

- `<<extend>>` **UC-G05-01 Registrar Consumo em Campo** — a solicitação de reposição pode ocorrer após o registro de consumo quando o saldo atingir o nível mínimo ou houver necessidade de reposição.
- Relaciona-se ao **UC-G05-05 Conciliar Estoque da Maleta**, pois a conciliação pode identificar divergências que indiquem necessidade de reposição, conforme decisão operacional do farmacêutico hospitalar.

## Dados manipulados

| Entidade | Dado | Origem |
|---|---|---|
| Maleta | `idMaleta`, `identificacao`, `localizacao`, `status` | G05 |
| ItemEstoque | `idItem`, `nome`, `estoqueMinimo`, `status` | G05 |
| Lote | `idLote`, `numeroLote`, `dataValidade`, `quantidadeDisponivel`, `status` | G05 |
| MovimentacaoEstoque | `idMovimentacao`, `tipo`, `quantidade`, `dataHora` | G05 |
| Solicitação de reposição | Identificação da maleta, itens e quantidades necessárias | G05 |

## Critérios de aceite

- [ ] O sistema identifica a necessidade de reposição após consumo ou redução do saldo.
- [ ] O sistema verifica o estoque mínimo configurado para os itens.
- [ ] A solicitação contém a identificação da maleta e dos itens que necessitam de reposição.
- [ ] A solicitação é disponibilizada ao farmacêutico hospitalar.
- [ ] O sistema não gera solicitações com dados obrigatórios ausentes.
- [ ] O sistema não gera solicitação quando não existe necessidade de reposição identificada.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
|---|---|---|---|
| RF-G05-05 | Diagrama de classes | Pendente | Pendente |