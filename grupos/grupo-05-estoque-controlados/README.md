# G05 — Estoque de Fármacos Controlados

> Grupo responsável pelo subprocesso **Maletas de emergência, dispensação por lote, validade e reposição** do SAPH-Clin.
> Módulo: M3 — Gestão de Recursos Críticos e Estoque Finitivo

## Integrantes

| Nome | Matrícula | Papel no grupo |
| --- | --- | --- |
| Lucas Almeida Costa | 26648 | requisitos, testes e rastreabilidade |
| Luiz Gustavo Carvalho Sena de Miranda | 26709 | modelagem estrutural |
| Ariel Jéfte Da Silva Almeida | 26200 | modelagem comportamental |


## Escopo do módulo (E1)

### Problema resolvido
- Elimina o registro manual em papel do consumo de medicamentos e insumos em campo e reduz divergências de estoque entre maletas de emergência e sistema
- Previne riscos sanitários e legais ao impor validação de lote e validade, bloqueio imediato de itens vencidos ou sob suspeita sanitária e autorização rastreável para dispensação de controlados

### Fronteiras do módulo (onde começa e termina)
- **Início / Entrada:** consumo registrado em campo recebido via contrato **C4 (`consumo_farmaco`)** proveniente de **G03** (`item_id`, `lote`, `quantidade`, `via`/`horario`, `responsavel_id`, `prontuario_id`), bem como demandas de validação de lote e validade, travamento de itens, reposição de maleta e conciliação de estoque
- **Fim / Saída:** baixa por lote, geração de solicitação de reposição, travamento de itens vencidos ou sob suspeita sanitária e publicação de eventos sensíveis (**C5**) para **G06** (`CONTROLADO_DISPENSADO`, `ITEM_TRAVADO`, `ESTOQUE_CONCILIADO`)
- **Atores envolvidos:** `EquipeIntervencao` e `FarmaceuticoHospitalar` (em integração com **G03** e **G06**).
- **Entidades de domínio (donas do módulo):** `ItemEstoque`, `Lote`, `Maleta`, `MovimentacaoEstoque`, `AutorizacaoDispensacao`.


### Fora do escopo do grupo

- prescrever ou indicar conduta clínica (G3).
- controlar leitos (G4).
- compilar indicadores gerais (G6).


## Casos de uso (E3)

- UC-G05-01 Registrar Consumo em Campo
- UC-G05-02 Dispensar Controlado (`<<include>>` Validar Lote e Validade)
- UC-G05-03 Solicitar a Reposição de Maleta
- UC-G05-04 Bloquear Item Vencido ou Suspeito
- UC-G05-05 Conciliar Estoque da Maleta

## Requisitos âncora (ponto de partida, não de chegada)

| ID | Requisito funcional | Caso de uso |
| --- | --- | --- |
| RF-G05-01 | Registrar consumo de itens da maleta em campo com `item_id`, `lote`, `quantidade`, `via`/`horario`, `responsavel_id` e `prontuario_id` | UC-G05-01 |
| RF-G05-02 | Controlar saldo de estoque por item, lote e validade na maleta e vincular dispensação a autor e prontuário | UC-G05-02 |
| RF-G05-03 | Validar lote e validade e bloquear dispensação/consumo de item vencido ou travado (RN-08) | UC-G05-02, UC-G05-04, UC-G05-01|
| RF-G05-04 | Exigir e registrar autorização farmacêutica para dispensação de controlado (RN-07) | UC-G05-02 |
| RF-G05-05 | Gerar solicitação de reposição após consumo ou redução do saldo | UC-G05-03 |
| RF-G05-06 | Travar item vencido ou sob suspeita sanitária com motivo obrigatório (RN-08) | UC-G05-04 |
| RF-G05-07 | Conciliar estoque físico da maleta com consumo registrado e apontar divergências | UC-G05-05 |
| RF-G05-08 | Publicar eventos sensíveis (`CONTROLADO_DISPENSADO`, `ITEM_TRAVADO`, `ESTOQUE_CONCILIADO`)(RN-09) | UC-G05-01, UC-G05-02, UC-G05-04, UC-G05-05 |

| ID | Requisito não funcional (com métrica) | Categoria |
| --- | --- | --- |
| RNF-G05-01 | Baixa de controlado registrada em ≤ 3 s em campo | desempenho |
| RNF-G05-02 | Rastreabilidade lote → paciente → profissional preservada | conformidade |
| RNF-G05-03 | Nenhuma dispensação sem autorização registrada | segurança |
| RNF-G05-04 | Alerta de vencimento com 30 dias de antecedência | usabilidade |
| RNF-G05-05 | Dados aderentes à Portaria SVS/MS 344/1998 e RDC 22/2014 | conformidade |


## Eventos que o módulo publica para G06

- `CONTROLADO_DISPENSADO`
- `ITEM_TRAVADO`
- `ESTOQUE_CONCILIADO`

## Riscos de modelagem conhecidos

- modelar estoque apenas como quantidade (perde lote e validade).
- dispensação sem autorização registrada.
- não modelar o que acontece com sobra de controlado.

## Estado da entrega

| Artefato | M1 (Aula 18) | M2 (Aula 24) | M3 (Aula 27) |
| --- | --- | --- | --- |
| E1 Visão e escopo | concluido | — | — |
| E2 Catálogo RF/RNF | concluido | — | — |
| E3 Casos de uso | concluido | — | — |
| E4 Classes + dicionário | — | concluido | — |
| E5 Sequência + estados | — | concluido | — |
| E6 ADRs, matriz e testes | — | concluido | concluido |
| E7 Protótipos + relatório | — | — | parcial (relatório pronto, wireframes em andamento) |

Atualize esta tabela a cada PR: é o primeiro lugar onde o professor olha.

## Relatório técnico (E7)

### Decisões

- **Estoque por lote** (ADR-G05-01): saldo, validade e trava ficam no lote, o que permite travar um lote suspeito sem bloquear os demais do mesmo fármaco.
- **Autorização antes da baixa** (ADR-G05-02): controlado só sai com `AutorizacaoDispensacao` registrada, e tentativas negadas ficam auditáveis.
- **Bloqueio, integração e reposição** (ADR-G05-03 a 05): trava com motivo obrigatório, eventos C5 para G06 a partir do contrato C4 de G03, e conciliação que aponta divergência.

### Dificuldades

- Os requisitos âncora do README e os casos de uso usavam numeração e nomes diferentes (por exemplo, RF-G05-06 ligado ao caso de uso errado e "Travar" contra "Bloquear"); a matriz foi refeita a partir dos casos de uso.
- O dia exato em que um lote passa a vencido não está definido nos requisitos; o CT-G05-03 assume que o lote vale durante o dia inteiro da validade.

### Limitações

- Não há fluxo para dispensação em urgência extrema sem o farmacêutico: a baixa de controlado depende da autorização.
- O tratamento de sobra de controlado não está modelado.
- A regra do dia de validade (CT-G05-03) precisa de confirmação.
- Os casos de teste estão escritos, mas não foram executados (resultado obtido: não executado).
- Os wireframes ficam para o final da entrega.

## Como rodar a validação local

```bash
python3 scripts/check_entrega.py --grupo grupo-05-estoque-controlados
```

## Estrutura da pasta

```text
grupo-05-estoque-controlados/
├── README.md                  ← este arquivo (escopo, requisitos, estado)
├── matriz-rastreabilidade.md  ← RF → UC → Classe → Sequência → CT
├── casos-de-uso/              ← UC-G0X-NN-*.md
├── diagramas/                 ← fonte (.puml/.drawio/.bpmn) + export (.png/.svg)
├── prototipos/                ← wireframes (fonte + imagem)
├── adr/                       ← ADR-G0X-NN-*.md
└── testes/                    ← CT-G0X-NN-*.md
```
