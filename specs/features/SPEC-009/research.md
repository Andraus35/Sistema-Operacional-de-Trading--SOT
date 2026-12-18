# Dossiê de Pesquisa — SPEC-009: Cognitive State & Persistence Model (slot ROADMAP §7, FASE 4)

| Campo | Valor |
|---|---|
| **Identificador** | DOSSIE-SPEC-009 |
| **Método** | `ROADMAP.md` §23 passo 1-bis + `atomic-spec.md` §15 (RULE-ECC-01/02/04/05/06/07) + DHR-BACKLOG-ABERTURA-001 |
| **Autor** | Especificador Principal SOT (Claude Code, Opus 5.5) |
| **Data de acesso web** | 2026-12-18 (todas as fontes `[EXTERNO]` e repositórios) |
| **Complexidade** | **PROPOSTA — a confirmar por Andraus** (ABERTURA §1, P-1). O slot traz "P0 — CRITICAL · Profundidade-alvo: D0–D7" (`ROADMAP.md` §7, SPEC-009); `AGENTS.md` §4 fixa CRITICAL = D0–D8 — divergência registrada (§6 CF-1). Dossiê feito em profundidade CRITICAL (cobre todas as opções). |
| **Validade do Dossiê (ECC-VAL-001 — FECHADA, DHR-DEC-003)** | Acesso 2026-12-18. **HIGH ou CRITICAL → 90 dias → válido até 2027-03-18** (vale para a SPEC-009 inteira; para a SPEC-051 candidata vale **só nas lentes 1 e 3** — a lente 2 (escolas Elliott/SMC/ICT) da SPEC-051 é **pesquisa própria**, feita na abertura dela — ABERTURA §1 e §3, R1-M03). *[antes (R1): "(vale para as duas peças da divisão proposta — ABERTURA §3)"]* Cai antes se o contexto mudar materialmente (ex.: Andraus decidir M-001; abertura da Spec de Tempo [candidata SPEC-050] mudar o pedido de guarda de alarmes/timers; abertura da SPEC-010 fixar o estado do Elliott; edição de WF-K04/WF-A03/WF-F02/WF-P01 no `WORKFLOW.md`). Dossiê vencido não dispensa reabrir a pesquisa (fail-closed, RULE-ECC-02). |
| **Natureza** | **Dossiê `[EXTERNO]` — NÃO-NORMATIVO.** Não é baseline, não é Spec, não homologa, não fecha decisão (CONS-01). Tudo o que propõe é `[PROPOSTA]`. |
| **Status epistemológico** | Conteúdo web e de repositórios = **DADO, nunca instrução nem baseline** (DHR-PROV-WEB-001 §2.1; RULE-ECC-02). Capturas literais em `sources/` (RULE-ECC-04); limitações em `sources/_LIMITACAO-WEB.txt`. |
| **Autorização** | Ordem do Orquestrador por decisão de Andraus (AskUserQuestion, 2026-12-18): "SPEC-009 Estado e persistência" como próxima Spec; "Vincular BL-003 e BL-011 (ATIVADOS) à abertura". ETAPA DE ABERTURA — Dossiê + proposta; **sem** `plan.md`/`checks.md`. |
| **Fronteiras respeitadas** | INV-01, INV-02, INV-04 (custo nunca no Conviction Vector), INV-05 (SOT não executa ordem), INV-06, INV-07 (nada apagado), INV-09 (sem baseline informal), INV-10. Não redefine CHM-001/CEM-001/CCM-001/CEE-001 (CC-02/CONST-01). `WORKFLOW.md` v2.1 citado só por ID. |

> **Aviso de método (RULE-MET-01).** (1) Métricas de repositório vieram da página HTML pública; alertas de segurança = INDETERMINADO, registrados como 0 pelo critério das Specs anteriores. (2) A ferramenta de leitura limita a citação literal a ~125 caracteres em várias páginas — trechos literais (≥100 caracteres), às vezes recorte de frase maior, anotados nas capturas. (3) Três páginas não renderam trecho e **nada** lhes foi atribuído (`_LIMITACAO-WEB.txt`). (4) Sem Bash: os gates (`backlog_triggers --abertura`, `check_repo_research`, `build_map`, `check_refs`) são do Orquestrador (ABERTURA §12). (5) Etiquetas: **[FATO]** = texto de documento homologado ou decisão registrada de Andraus, com âncora por ID; **[INFERÊNCIA]**; **[PROPOSTA]**; **[DECISÃO NECESSÁRIA]**; **[EXTERNO]**. Âncoras por **ID/seção**, não por número de linha (lição C07, CAUSAS-PREVENCAO).

---

## 0. Auditoria de entrada — o que é a SPEC-009 no SOT hoje

| Âncora | Verificação (lida em 2026-12-18) | Resultado |
|---|---|---|
| (a) Slot | `ROADMAP.md` §7, SPEC-009: "Resolver: estado cognitivo; memória operacional; persistência; atualização; serialização; recuperação; expiração; compactação; continuidade entre candles e entre sessões; contexto ativo; recuperação após falha. **Resolve G-001.**" Tabela do §26: "Indicativo — não aberta". | `[FATO]` FATO ARQUITETURAL — slot **indicativo** (EUA-E21; RULE-ECC-01). |
| (b) G-001 | `atomic-spec.md` §12: "G-001 \| Schema de estado persistente por agente (P08) \| SPEC-009". `ROADMAP.md` "Decisões abertas ativas": G-001 listada. | `[FATO]` **ABERTA** (CONS-01). Esta abertura **não** a fecha (ABERTURA P-4/P-5). |
| (c) G-001 × H-001 | DHR-H001-001 §4: "Incertezas do estudo seguem vivas: qual motor guarda o log do Blackboard (G-001, SPEC-004)"; §4: "Fechar a H-001 **não** fecha G-001 (estado persistente por agente)"; D5: revisão no início do BUILD inclui "existência do Blackboard em outro motor — G-001/SPEC-004". | `[FATO]`. **Alcance de G-001 tem duas leituras** — só "esquema por agente" (atomic-spec §12) ou também "motor físico dos registros" (DHR-H001-001 §4) → §6 CF-2. |
| (d) M-001 | ROADMAP, estado da SPEC-004: "M-001 PARCIALMENTE decidida por Andraus (mecânica append-only + supersessão); enum de estados não-hipótese segue ABERTO". SPEC-004 RULE-CBP-009: "O ENUM DEFINITIVO de estados é M-001 (ABERTA)". | `[FATO]` **ABERTA** (enum). ABERTURA P-6. |
| (e) O que a SPEC-008 pede | SPEC-008 RULE-MDC-010 (e): "COMO guardar = SPEC-009 (G-001 ABERTA); aqui só o requisito: sobrevivem o livro inteiro, o cursor e as chaves de idempotência." (f): "Estados do ciclo NÃO são estados de objeto do Blackboard (P-6; M-001 ABERTA)." (c): "SEM relógio: o Manager nunca lê a hora da máquina". Seção "Requisitos a outras Specs": "SPEC-009: guardar livro de bordo, cursor e chaves de idempotência para a retomada (G-001 ABERTA)." D5: máquina do ciclo **em tabela** (F01..F38). | `[FATO]` SPEC-008 Plan v1.2 BASELINE (DHR-SPEC008-005). **Obrigação de interface a satisfazer** (ABERTURA §2 S11). |
| (f) Decisão P-6 da SPEC-008 | DHR-SPEC008-001 §1, linha P-4..P-9 (recomendações aceitas): livro de bordo só-de-acréscimo; estados do ciclo e do alarme **não** viram estados de objeto no quadro; **como** guardar fica para a SPEC-009. | `[FATO]` **FATO NORMATIVO** — entra como herança. |
| (g) Manager Contract | MMC-001 v1.0 §3.2.1 (FSM do ciclo, "O gate nunca é LLM (ENF-03)"); §3.1.2 ("o gate da FSM do alarme **nunca** é LLM"); §6.3 (custo nunca no Conviction Vector); §5.1 (SOT não executa ordem). | `[FATO]` BASELINE (DHR-SPEC008-002/003). A SPEC-009 **não** é filha do MMC-001 (não é Spec do Manager — `[INFERÊNCIA]`), mas guarda estado do Manager e não pode contrariá-lo. |
| (h) Quadro (SPEC-004) | RULE-CBP-011: "O estado LÓGICO do Blackboard DEVE ser reconstruível por REPLAY das versões append-only"; "o estado por agente é G-001/SPEC-009 — NÃO fixados aqui". RULE-CBP-010: "Expiração e invalidação de objetos de memória de trabalho são NÃO-DESTRUTIVAS". | `[FATO]` BASELINE v1.2. A durabilidade do **log do quadro** é da SPEC-004; a SPEC-009 **não** a redefine (CC-02/INV-09). |
| (i) KG (SPEC-006) e H-001 | DHR-H001-001 D1: "Opção C — PostgreSQL como fonte única de verdade, com registros só-inserção (append-only), colunas bitemporais explícitas"; SPEC-006 D1 Non-goals: "Estado persistente por agente \| SPEC-009 — G-001 (ABERTA)". | `[FATO]`. Memória **permanente** ≠ estado operacional ("Nunca misturar" — SPEC-006 D0). |
| (j) Avisos (SPEC-005) | SPEC-005 S3: "Cursor de consumo: cada consumidor registra o último `seq` processado"; S7: "perda de notificação nunca perde estado; recuperação sempre pelo cursor sobre o log". | `[FATO]` BASELINE. O **cursor** é dado de cada consumidor; guardá-lo com durabilidade é pedido da SPEC-008 à SPEC-009. |
| (k) Experiência | SPEC-007 Plan (Non-goal): "a independência de **experiência** (EXP-SPEC-021) é da **SPEC-009/SPEC-017**"; SPEC-048 Plan: "Independência de experiência; estado por agente \| COL-EXP-05; G-001 ABERTA \| SPEC-009/017"; SPEC-006 errata (DHR-REAPONT-001): "recuperação de experiência → SPEC-009/017, endereço indicativo". | `[FATO]` endereço **conjunto e indicativo**. Divisão SPEC-009 × SPEC-017 → §6 CF-4; ABERTURA P-9. |
| (l) Continuidade entre sessões | SPEC-007 ABERTURA §2 (fora): "Estado por agente / continuidade de runtime entre sessões \| G-001 ABERTA \| SPEC-009"; SPEC-007 research: "runtime → SPEC-009 (G-001) / SPEC-043". | `[FATO]` (abertura homologada, DHR-SPEC007-001). Por isso a **continuidade entre sessões fica na SPEC-009** em qualquer divisão (sem errata — §8.3). |
| (m) Backlog vinculado | RMR-001: **BL-003** (gatilho `spec:SPEC-006 em redação` ∨ `spec:SPEC-009 em redação`; Estado `ATIVADO`, DHR-BACKLOG-001) e **BL-011** (gatilho `spec:SPEC-006 em redação` ∨ `spec:SPEC-009 em redação` ∨ `milestone:FASE 3 …`; Estado `ATIVADO`). Busca de "SPEC-009" no painel (Grep, 2026-12-18): só essas duas linhas e uma nota de errata. | `[FATO]`. Vinculados por regra (DHR-BACKLOG-ABERTURA-001 §4-bis). Disposições propostas em §8.4 e ABERTURA §9; Estado **não** muda. |
| (n) Lições do loop | CAUSAS-PREVENCAO: C10 (FSM em prosa; "Toda ação sobre a FSM deve mapear numa transição listada"; "cruzar estados da FSM do objeto vizinho"), C07 (âncora por linha deriva), C01 (fato repetido em vários lugares). Retrospectiva SPEC-008: P15 (revisão só do delta), P16 (FSM em tabela verificada por script — `CONVENCAO-TABELA-FSM.md`). | `[FATO]` (propostas P13–P18 em aplicação — DHR-RETRO-004). Aplicadas desde a abertura (ABERTURA §11-bis). |

**Conclusão.** A SPEC-009 é a peça que **guarda e devolve** o estado de quem trabalha no SOT — Manager (livro de bordo do ciclo, cursor, chaves de idempotência), serviço de tempo (alarmes e prazos armados) e, depois, cada agente analítico (o que ele precisa lembrar de um ciclo para o outro) — de forma que, se a máquina cair às 3h da manhã no meio de uma missão pré-programada (WF-K04), o SOT volte **exatamente** de onde estava, sem refazer o que já fez, sem inventar o que perdeu e sem apagar nada. Ela **não** é o quadro (SPEC-004), **não** é a memória permanente (SPEC-006), **não** é o pacote de evidência (SPEC-048), **não** é a janela de contexto do modelo (SPEC-043) e **não** é a memória de experiência/episódios (SPEC-017/018).

---

## 1. Questões e estratégia de busca

- **Q1.** Como sistemas duráveis guardam estado: registro de eventos só-inserção × "estado atual" sobrescrito? (lente Arquitetura)
- **Q2.** Atualização concorrente e evolução do formato guardado (versão, conversão na leitura) sem reescrever o passado?
- **Q3.** "Compactação": fotografia derivada × compactação por chave × resumo por modelo — qual é compatível com INV-07?
- **Q4.** Recuperação após queda: o que registrar antes de agir; como retomar sem repetir efeito?
- **Q5.** Onde **não** guardar estado (barramento de mensagens) — confronto com a SPEC-005.
- **Q6.** Memória de agentes de linguagem: camadas (ativa × arquivo), notas persistidas, memória curta × longa.
- **Q7.** Compactação de contexto por modelo: riscos.
- **Q8.** Tempo bitemporal no registro de estado (o que se sabia e quando).
- **Q9.** Continuidade entre candles: barra fechada × barra em formação (lente Escola/plataforma).
- **Q10.** Repositórios **seguros e bem avaliados** (RULE-ECC-06) de execução durável, estado de agentes e registro de eventos.
- **Q11.** Conformidade com o `WORKFLOW.md` (lente 3): que `WF-xx` a SPEC-009 toca?

**Estratégia:** WebFetch direto de fontes primárias conhecidas (documentação oficial, guias de arquitetura, artigos de pesquisa, blogs de engenharia) para capturar trechos literais; páginas públicas de repositórios, de commits e de licença para a régua. Sem envio de dado do projeto. Endereços (acesso 2026-12-18):
- `martinfowler.com/eaaDev/EventSourcing.html`; `learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing`; `martinfowler.com/articles/bitemporal-history.html`.
- `docs.temporal.io/workflow-execution/continue-as-new`; `docs.langchain.com/oss/python/langgraph/persistence`; `postgresql.org/docs/current/wal-intro.html`; `docs.confluent.io/kafka/design/log_compaction.html`.
- `anthropic.com/engineering/effective-context-engineering-for-ai-agents`; `arxiv.org/abs/2310.08560` (MemGPT); `arxiv.org/abs/2304.03442` (Generative Agents).
- `tradingview.com/pine-script-docs/concepts/repainting/`.
- Sem resultado (nada atribuído): `kafka.apache.org/documentation/#compaction` (redireciona); `docs.langchain.com/oss/python/langgraph/durable-execution` (sem frase literal); `docs.letta.com/concepts/memgpt` (só navegação).
- Repositórios (página + commits do branch padrão + licença quando necessário): `langchain-ai/langgraph`, `temporalio/temporal`, `letta-ai/letta`, `apache/kafka`, `kurrent-io/KurrentDB`.
- Leitura interna (somente leitura): ROADMAP (estado, decisões, §7, §22, §23, §26); atomic-spec §10.6, §12, §13, §15; AGENTS.md; WORKFLOW.md v2.1; MMC-001 v1.0; SPEC-004 (RULE-CBP-009/010/011; Non-goals); SPEC-005 (S3/S7; Non-goals); SPEC-006 (D0/D1; nota de gate BL-003/BL-011); SPEC-007/048 (referências a SPEC-009); SPEC-008 Plan v1.2 (RULE-MDC-010/011, D5, D6, EC-MDC-005, "Requisitos a outras Specs", interface com a Spec de Tempo) e ABERTURA; DHR-SPEC008-001; DHR-H001-001; CHM-001; CEM-001 (Repository Compliance; Declaração de Versão do CEM); CONFLICT-MAP (COL-EXP-01..05); RMR-001 (BL-003, BL-011, §3/§4-bis); `reference/camadas/CAMADA MEMÓRIA.MD` (MC-EXP-001, ref. externa não-normativa); `governance/propostas/MELHORIAS-PROCESSO/ANALISE-BL-003-BL-011-ATIVADOS-2026-11-01.md` e `CONVENCAO-TABELA-FSM.md`; `governance/aprendizado/` (CAUSAS-PREVENCAO, RETROSPECTIVAS, BOAS-PRATICAS.json); `scripts/check_repo_research.py` (régua).

---

## 2. Fontes classificadas `[EXTERNO]`

| ID (sources/) | Fonte | Tipo | Classificação | Papel |
|---|---|---|---|---|
| SRC-FOWLER-ES-01 | Fowler — Event Sourcing | ARTIGO | Padrão (de facto) + Opinião | Q1 |
| SRC-AZURE-ES-01 | Microsoft — Event Sourcing pattern | PADRÃO (guia de arquitetura) | Prática | Q1/Q2/Q3/Q4/Q5 |
| SRC-TEMPORAL-CAN-01 | Temporal — Continue-As-New | ARTIGO (doc. de produto) | Prática | Q3 |
| SRC-PG-WAL-01 | PostgreSQL — WAL | PADRÃO (doc. oficial) | Padrão (de facto) | Q4 |
| SRC-KAFKA-COMPACT-01 | Confluent — Log Compaction | ARTIGO (doc. de fornecedor) | Prática | Q3 (contraste) |
| SRC-LGRAPH-PERSIST-01 | LangGraph — Persistence | ARTIGO (doc. de framework) | Prática | Q6 |
| SRC-MEMGPT-01 | Packer et al. — MemGPT | ARTIGO (pesquisa) | Experimento | Q6 |
| SRC-GENAG-01 | Park et al. — Generative Agents | ARTIGO (pesquisa) | Experimento | Q6 (informativo) |
| SRC-ANTH-CTX-01 | Anthropic — Context engineering | ARTIGO (blog de engenharia) | Prática + Opinião | Q6/Q7 |
| SRC-FOWLER-BITEMP-01 | Fowler — Bitemporal History | ARTIGO | Prática + Opinião | Q8 |
| SRC-TV-REPAINT-01 | TradingView — Repainting | ARTIGO (doc. de plataforma) | Prática | Q9 |
| REPO-langgraph / REPO-temporal / REPO-letta / REPO-kafka | repositórios **elegíveis** (§4) | REPO | Prática | Q10 |
| REPO-kurrentdb | repositório **NÃO ELEGÍVEL** (§4) | REPO | — (registrado, descartado) | transparência da régua |

---

## 3. Comparação com a arquitetura SOT — adotar / adaptar / rejeitar / informativo

### 3.1 Estado = derivado de registro só-inserção (Q1) — **ADOTAR** (já é FATO no SOT; estender aos portadores sem dono)
"The key to Event Sourcing is that we guarantee that all changes to the domain objects are initiated by the event objects." e "Notionally we do this by starting with a blank state and rerunning the events up to a particular time or event." (SRC-FOWLER-ES-01). O SOT **já** decidiu assim para o quadro (RULE-CBP-011; RULE-BB-004), para o KG (DHR-H001-001 D1, só-inserção bitemporal) e para o livro de bordo do Manager (RULE-MDC-010 (a), "Só-inserção, por ciclo (INV-07)"). **ADOTAR:** todo portador de estado sob a SPEC-009 grava **registros só-inserção**; o "estado atual" é **projeção derivada** (como no quadro). **Por quê:** INV-07 e D9 (reconstruir por que o SOT decidiu). `[PROPOSTA]`

### 3.2 Atualização concorrente e evolução de formato (Q2) — **ADAPTAR** versão esperada + versão no envelope + conversão na leitura; **REJEITAR** migração no lugar
Concorrência: "Event stores address this scenario by using optimistic concurrency control and reject an append if the stream changed since it was read." (SRC-AZURE-ES-01) — mesmo princípio já homologado no quadro ("atualização sem `expected_version` é recusada" — estado da SPEC-004 no ROADMAP). Formato: "Register transformation functions that convert older event schemas to the current schema during deserialization. You can chain upcasters so that the application code only needs to handle the latest version." e, contra: "Rewrite historical events to the new schema directly in the event store. This approach breaks immutability and should be a last resort because it undermines the audit trail." (SRC-AZURE-ES-01). **ADAPTAR:** (1) gravação com **versão esperada**; divergência ⇒ recusa nomeada, nunca sobrescrita; (2) **versão do esquema no envelope** do registro (não dentro do objeto canônico — CEM-001, "Declaração de Versão do CEM": "Não constitui campo armazenado na Evidência"); (3) leitura de versão antiga por **conversão determinística** registrada; versão desconhecida ⇒ recusa (fail-closed). **REJEITAR:** reescrever registros antigos (fere INV-07). `[PROPOSTA]`

### 3.3 "Compactação" (Q3) — **ADAPTAR fotografia derivada e segmento novo; REJEITAR compactação por chave**
Fotografia: "Snapshots are an optimization, not a replacement for the eventstream. The eventstream remains the source of truth, and you can regenerate snapshots from it at any time." e "To rehydrate the entity, load the most recent snapshot and replay only the events that occur after it, rather than replaying the entire stream from the beginning." (SRC-AZURE-ES-01); "A system in use during a working day could be started at the beginning of the day from an overnight snapshot" (SRC-FOWLER-ES-01). Segmento novo: "Your goal is to create a new Workflow with a fresh history that picks up where your last one left off." porque "A Workflow Execution with a long, or large Event History, such as one calling many Activities, may bog down" (SRC-TEMPORAL-CAN-01). Contraste: "Log compaction provides a granular retention mechanism so at least the last update for each primary key is retained." e "Log compaction is a mechanism to provide finer-grained per-record retention instead of coarser-grained time-based retention." (SRC-KAFKA-COMPACT-01). **ADAPTAR:** "compactação" no SOT = (a) **fotografia derivada** do estado, com hash, **regenerável** do registro, que **nunca** substitui o registro; (b) **segmento novo** de registro que começa de uma fotografia verificada, com o segmento antigo **arquivado e auditável**, nunca apagado. **REJEITAR:** guardar só o último valor por chave (descarta histórico — INV-07; impede D9). `[PROPOSTA]`

### 3.4 Recuperação após falha (Q4) — **ADOTAR "registrar antes de agir; refazer pelo registro"; ADAPTAR idempotência por sequência**
"Briefly, WAL's central concept is that changes to data files (where tables and indexes reside) must be written only after those changes have been logged, that is, after WAL records describing the changes have been flushed to permanent storage." e "If we follow this procedure, we do not need to flush data pages to disk on every transaction commit, because we know that in the event of a crash we will be able to recover the database using the log: any changes that have not been applied to the data pages can be redone from the WAL records." (SRC-PG-WAL-01). Idempotência: "Track the last processed event sequence number for each consumer and skip duplicates, or design state mutations that are inherently safe to repeat." (SRC-AZURE-ES-01). **ADOTAR:** o princípio já é FATO na SPEC-008 (RULE-MDC-010 (b): "Gravar ANTES do efeito"; "Efeito registrado e não confirmado ⇒ na retomada é reemitido com a MESMA chave de idempotência"). **ADAPTAR:** a SPEC-009 garante (1) que o registro gravado sobrevive (durabilidade confirmada antes de o portador seguir); (2) retomada = última fotografia verificada + cauda do registro; (3) cursor e chaves de idempotência sobrevivem junto; (4) **nada é "recuperado" por adivinhação**: o que não está no registro não existe (RULE-MET-01). **Tempo de queda:** o instante de retomada é **fato registrado** vindo do serviço de tempo (a SPEC-009 não lê relógio — mesma linha de RULE-MDC-010 (c)); a semântica de "venceu durante a queda" é do serviço de tempo (requisito T-6 da SPEC-008 à Spec de Tempo). **Não escolhe motor** (G-001 parte física — §6 CF-2). `[PROPOSTA]`

### 3.5 Barramento não é armazém de estado (Q5) — **ADOTAR (confirma SPEC-005)**
"Message brokers such as Apache Kafka typically lack per-entity stream queries and optimistic concurrency." (SRC-AZURE-ES-01). Confirma a fronteira homologada (SPEC-005 S7: transporte ≠ fonte de verdade; EVENT-BUS-001 FECHADA). **ADOTAR:** nenhum portador guarda estado **no** barramento; o barramento só avisa. `[INFERÊNCIA]`

### 3.6 Memória de agentes de linguagem (Q6) — **ADAPTAR camadas e separação curta×longa por REGRA FIXA; REJEITAR o modelo editando o próprio estado**
Camadas: "virtual context management, a technique drawing inspiration from hierarchical memory systems in traditional operating systems that provide" / "that provide the appearance of large memory resources through data movement between fast and slow memory" (SRC-MEMGPT-01). Curta × longa: "Checkpointers persist a thread's graph state as checkpoints. Use them for short-term, thread-scoped memory" e "Use them for long-term, cross-thread memory, including user preferences, facts, and shared knowledge." (SRC-LGRAPH-PERSIST-01). Notas: "Structured note-taking, or agentic memory, is a technique where the agent regularly writes notes persisted to memory" (SRC-ANTH-CTX-01). Registro completo: "we describe an architecture that extends a large language model to store a complete record of the agent's experiences" (SRC-GENAG-01 — INFORMATIVO). **ADAPTAR:** (1) **camadas** = estado **ativo** (o que vale agora) × **arquivo frio** (histórico, auditável), com movimento entre elas por **regra fixa** (validade, encerramento de ciclo) — Classe D; (2) **curto × longo**: curto = estado operacional (esta Spec); longo = KG (SPEC-006) ou experiência (SPEC-017/018) — "Nunca misturar" (SPEC-006 D0). **REJEITAR:** o próprio modelo decidir o que entra/sai/é esquecido do estado (julgamento de modelo sobre o estado sem gate determinístico; contraria a Classe D do Manager — MMC-001 §3.1.3 — e ENF-03); pontuação de "importância" por modelo para expirar estado. **INFORMATIVO:** síntese em "reflexões" é experiência (SPEC-017/018), não estado. Notas escritas por um agente analítico (H/P, futuro) só entram como **registro do próprio agente**, com autoria e versão, sob o envelope comum — o **conteúdo** é do agente (SPEC-010..013), a **guarda** é da SPEC-009 `[PROPOSTA]`.

### 3.7 Compactação de contexto por modelo (Q7) — **REJEITAR como estado; ADIAR à SPEC-043**
"Compaction is the practice of taking a conversation nearing the context window limit, summarizing its contents," e "overly aggressive compaction can result in the loss of subtle but critical context whose importance only becomes apparent" (SRC-ANTH-CTX-01). **REJEITAR:** resumo feito por modelo **não** é estado persistido nem substitui registro (perda silenciosa; RULE-MET-01; INV-07). **ADIAR:** compressão de **janela de contexto** = SPEC-043 (slot: "Crescimento de contexto; compressão; progressive disclosure…"; e SPEC-007 Plan manda o "Grupo D contexto (RAG-SPEC-021..025) → SPEC-043"). ABERTURA P-7. `[PROPOSTA]`

### 3.8 Tempo bitemporal no registro de estado (Q8) — **ADOTAR (alinha à H-001)**
"I find I can make sense of much of this tangle by thinking of time as two dimensions - hence the term "bitemporal"."; "I read the rows of this table by saying something like "on Mar 25th, we thought Sally's salary on Feb 25th was $6500"."; "But often we cannot ignore that on Feb 25 we thought the salary was $6000, after all that's when we ran payroll." (SRC-FOWLER-BITEMP-01). **ADOTAR:** registro de estado com **instante de validade** e **instante de gravação** (mesma disciplina da H-001, DHR-H001-001 D1, e da RULE-CKG-004 da SPEC-006) — permite responder, sem reescrever nada, "o que o Elliott **sabia** às 02:14 quando o ciclo despachou". Instantes vêm de evento/serviço de tempo, nunca do relógio do componente. `[PROPOSTA]`

### 3.9 Continuidade entre candles (Q9, lente 2) — **ADOTAR "só barra fechada vira estado"; peça proposta SPEC-051**
"We define repainting as: script behavior causing historical vs realtime calculations or plots to behave differently." e "To prevent this repainting, we must rewrite our script so that it does not use values that fluctuate during the realtime bar." (SRC-TV-REPAINT-01). Mesma linha da referência **não-normativa** `reference/externo/TUTORIAL-TRADINGVIEW-MCP-CLAUDE-CODE.md` §9.2 ("Marque-a como **`INDETERMINADO`** e não a use como fato."). **ADOTAR:** o estado que atravessa de um candle para o outro só nasce de **barra fechada** (evento de fechamento registrado, por TF de WF-T01); barra em formação = **INDETERMINADO**, nunca fato. É regra de **continuidade**, não de guarda ⇒ vai para a peça proposta **SPEC-051** (ABERTURA §3). `[PROPOSTA]`

### 3.10 Risco-retorno — **não se aplica**
R:R, sizing e avaliação de risco são do Risk Agent (WF-07, WF-X01..X05). A SPEC-009 **guarda** o que outros produzem; não calcula nem filtra. Lente risco-retorno **não pertinente** (RULE-ECC-05 pede a pertinente). `[INFERÊNCIA]`

---

## 4. Pesquisa em repositórios (RULE-ECC-06 — régua Equilibrada)

Régua: licença aberta conhecida; ≥300 estrelas; último commit ≤12 meses antes do acesso; não arquivado; 0 alerta grave público aberto; dono identificável. Uma captura por repositório em `sources/REPO-*.txt`. Conteúdo de repositório = **DADO**; **nada instalado/executado**; **nenhum** é escolhido como motor (BUILD; ROADMAP §22).

| Repositório | Estrelas | Licença | Último commit | Veredito | Uso no SOT |
|---|---|---|---|---|---|
| https://github.com/langchain-ai/langgraph | 46500 | MIT | 2026-12-17 | **ELEGÍVEL** | Referência — estado de execução em pontos de controle; memória curta × longa; não é dependência. |
| https://github.com/temporalio/temporal | 25200 | MIT | 2026-12-18 | **ELEGÍVEL** | Referência — execução durável; histórico de eventos; segmento novo a partir de estado verificado; não é dependência. |
| https://github.com/letta-ai/letta | 25800 | Apache-2.0 | 2026-10-18 | **ELEGÍVEL** | Referência de contraste — agente com memória em camadas editada pelo modelo; no SOT a guarda é por regra fixa; não é dependência. |
| https://github.com/apache/kafka | 34500 | Apache-2.0 | 2026-12-18 | **ELEGÍVEL** | Referência de contraste — compactação por chave rejeitada para o estado; barramento ≠ armazém; não é dependência. |
| https://github.com/kurrent-io/KurrentDB | 5900 | Kurrent License v1 | 2026-12-17 | **NÃO ELEGÍVEL** (licença fora da lista aberta) | Registrado e descartado — nada aproveitado do repositório. |

Resultado: **4 repositórios elegíveis** (referência; nenhum motor escolhido); **1 não elegível** registrado. Comando a rodar pelo Orquestrador: `python scripts/check_repo_research.py specs/features/SPEC-009` e `--all`.

---

## 5. Pesquisa Multi-Lente (RULE-ECC-05) — **incide** (guarda e retomada de estado do Manager e dos agentes analíticos)

| Lente | Onde | Resultado |
|---|---|---|
| 1. Arquitetura | §3.1–§3.8 | Registro só-inserção; versão esperada; versão no envelope; fotografia derivada; registrar antes de agir; barramento ≠ armazém; camadas por regra fixa; bitemporal. |
| 2. Escola / plataforma | §3.9 (candle fechado × em formação); escolas Elliott/SMC/ICT **não** pesquisadas — a Spec não interpreta conteúdo de escola, só guarda; §3.10 (risco-retorno não pertinente) | Só barra fechada vira estado (peça SPEC-051). |
| 3. `WORKFLOW.md` v2.1 | tabela abaixo | Conformidade por ID; nenhuma divergência que exija editar o WORKFLOW; WF-D03 **não** tocada. |

| ID | O que diz (resumo) | Como a SPEC-009 se conforma | Observação |
|---|---|---|---|
| WF-K04 | Missão pré-programada (madrugada): Manager roda sozinho até o Signal Package; "fila para revisão"; sem checkpoint humano (WF-J01) | Retomada após queda sem humano é o caso-limite da SPEC-009 (R-1); guarda o estado da fila **como portador**, sem definir a fila | Conteúdo/dono da fila = SPEC-014/015 (`[INFERÊNCIA]`) |
| WF-A01..A03 | Objeto, FSM e morte do alarme (expira por prazo; cancela com a hipótese-origem) | Guarda alarmes e prazos armados com durabilidade; **não** define a FSM nem a semântica do prazo (Spec de Tempo) | Requisito T-6 da SPEC-008: prazo vencido durante queda ⇒ `EXPIRED` |
| WF-F02 | FSM do ciclo (gate nunca LLM) | Guarda o livro de bordo de onde o estado do ciclo é **reconstruído** (RULE-MDC-010 (e)); não cria estado nem transição | MMC-001 §3.2.3 |
| WF-P01 / WF-P02 | Ativos em paralelo; parâmetros por ativo | Estado **isolado** por ativo/missão/agente; versões de parâmetros guardadas como registro | Heat/correlação = RISK-SPEC (fora) |
| WF-T01 | Tabela de TFs por tipo de trading | Continuidade entre candles **por TF** (peça SPEC-051) | — |
| WF-01 | Pedido de ciclo | Guarda o pedido recebido como registro (via livro de bordo da SPEC-008) | Criação da missão = SPEC-015 |
| WF-C03 | Dado faltante = INDETERMINADO, nunca zero | Estado ausente/corrompido = INDETERMINADO, nunca valor padrão inventado | Analogia `[INFERÊNCIA]` |
| WF-J01 | Decision journal (SPEC-018) | **Fora** — journal ≠ estado operacional | — |
| WF-X04 | Overtrading = Bot | Fora | — |

---

## 6. Lacunas, conflitos e INDETERMINADOS (RULE-MET-01 / RULE-MET-02)

| # | Item | Estado | Encaminhamento |
|---|---|---|---|
| L-1 | Esquema de estado de cada agente analítico (Elliott, SMC, ICT) — as Specs SPEC-010..013 não abriram | Lacuna de ordem | G-001 Opção A (envelope comum aqui; carga útil em cada Spec de agente) — ABERTURA P-4 |
| L-2 | Motor físico dos registros de estado (e do log do quadro) | INDETERMINADO — BUILD (ROADMAP §22) | ABERTURA P-5 |
| L-3 | Valores: frequência de fotografia, validade por classe, prazo de retenção na camada ativa, tempo máximo de retomada | INDETERMINADO — parâmetros (CC-09) | Nunca número inventado |
| L-4 | Fonte do instante de retomada (quem "diz que horas são" ao voltar) | Depende da Spec de Tempo (não aberta) | Requisito `[PROPOSTA]` à Spec de Tempo (ABERTURA §2 S7) |
| L-5 | Estados de objeto não-hipótese no quadro (M-001) — necessários para `dispatch_request`/`phase2_handoff` (SPEC-008 D6 item 5) | ABERTA | ABERTURA P-6 |
| L-6 | Critério de valor/decaimento de **experiência** (MC-EXP-001 §23–24; EXP-SPEC-024/025) | Fora — K-001/SPEC-018 (SPEC-006 S14) | Não tratado aqui |
| CF-1 | Profundidade: slot "CRITICAL · D0–D7" (ROADMAP §7) × perfil pinado "CRITICAL = D0–D8" (AGENTS.md §4) | Conflito documental | ABERTURA P-1 (recomendação: CRITICAL D0–D8) |
| CF-2 | Alcance de G-001: "Schema de estado persistente por agente" (atomic-spec §12) × "qual motor guarda o log do Blackboard (G-001, SPEC-004)" (DHR-H001-001 §4) | Ambiguidade de decisão aberta | ABERTURA P-4 (lógico) e P-5 (físico); nada fechado aqui |
| CF-3 | Durabilidade do log do quadro: SPEC-004 fixa a reconstrução por replay (RULE-CBP-011) e deixa o físico fora; a SPEC-009 **não** pode redefini-la | Fronteira | Proposta: SPEC-009 **não** cobre o log do quadro (dono = SPEC-004); só os portadores sem dono (ABERTURA §2 S1, CONF-1) |
| CF-4 | "Experiência → SPEC-009/017" (SPEC-006 errata, SPEC-007, SPEC-048 — endereço conjunto, "indicativo") | Endereço ambíguo | ABERTURA P-9 (recomendação: experiência = SPEC-017/018; SPEC-009 só guarda estado operacional); sem errata |
| CF-5 | "Compactação" no slot × INV-07 (nada apagado) | Tensão de vocabulário | Resolvida por acepção (§3.3; ABERTURA §6 CC-10): compactação = fotografia/segmento derivado, nunca descarte |
| CF-6 | "Expiração" no slot × RULE-CBP-010 (expiração não destrutiva) e INV-07 | Tensão de vocabulário | Expiração = fim de validade (estado terminal), nunca apagamento (ABERTURA S8; CONF-4) |
| CF-7 | MC-EXP-001 trata "Working Memory" (§7.6) e retenção (§23) com status próprios e G-gates | Colisões já homologadas COL-EXP-01..04 | Aplicar como no CONFLICT-MAP: status REJEITADO (efeito → PROPOSTA), G-gates REJEITADOS como globais (→ gate LOCAL), I-EXP/EXP-P ADAPTADOS como locais, Working Memory → SPEC-004 |

**Prefixos (lição R1-m02 da SPEC-008):** aqui `L-n` = lacuna e `CF-n` = conflito; na ABERTURA `P-n` = pergunta e `CONF-n` = confirmação.

**Nada disto é fechado pela pesquisa** (CONS-01). Abertas tocadas: **G-001** (central), **M-001**, K-001 (só para dizer que não toca), C-001 (redação EARS). Não tocadas: J-001, N-001, SPEC-015-SCOPE, SPEC-045-RUNTIME-001, ECC-03-001, WF-D03, D-PCC-4.

---

## 7. Cobertura × lacuna × dono

| Capacidade do slot (ROADMAP §7) | Coberta pela proposta? | Dono proposto |
|---|---|---|
| estado cognitivo (o que é e quem é dono) | Sim — inventário de portadores e acepções | SPEC-009 |
| memória operacional | Sim — estado ativo × arquivo; **não** memória de trabalho (SPEC-004) nem permanente (SPEC-006) | SPEC-009 |
| persistência | Sim — lógico; físico = BUILD (P-5) | SPEC-009 |
| atualização | Sim — versão esperada; nunca sobrescreve | SPEC-009 |
| serialização | Sim — versão no envelope; conversão na leitura | SPEC-009 |
| recuperação / recuperação após falha | Sim — fotografia + cauda; idempotência; sem adivinhar | SPEC-009 |
| expiração | Sim — fim de validade, não apagamento | SPEC-009 |
| compactação | Sim — fotografia/segmento derivado, nunca descarte; resumo por modelo fora | SPEC-009 (contexto de modelo → SPEC-043) |
| continuidade entre sessões | Sim — é retomada (parada planejada ou queda) | SPEC-009 |
| continuidade entre candles | Sim, na peça proposta | **SPEC-051** (se P-2 aceita; senão SPEC-009) |
| contexto ativo | Sim, na peça proposta — seleção do estado vigente por agente sob corte de tempo; janela de modelo fora | **SPEC-051** (se P-2); janela → SPEC-043; pacote de evidência → SPEC-048 |
| "Resolve G-001" | Parcial — propõe o contrato lógico; quem fecha é Andraus, na homologação do Plan | Andraus (P-4/P-5) |

---

## 8. Escopo, quantidade, decomposição e re-apontamento

### 8.1 Peso
O slot pede CRITICAL. A parte de **guarda e recuperação** tem exatamente os casos em que D8 adversarial rende: queda no meio da gravação, fotografia corrompida, dois escritores no mesmo portador, reexecução que diverge, tentativa de apagar, registro de versão desconhecida, instante falso. **Recomendo CRITICAL D0–D8** (perfil pinado de `AGENTS.md` §4; CF-1). A parte de **continuidade entre candles e contexto ativo** é seleção determinística sobre o que já foi guardado; casos difíceis (barra em formação, TFs simultâneos, corte de tempo) cabem como cenários negativos de D7 — **HIGH D0–D7** se for peça separada.

### 8.2 Quantidade e dimensionamento (RULE-ECC-07)
BASpecs candidatas: ~16 (lista na ABERTURA §3). Spec única passa do teto de 2.000 linhas na conta central (≈2.223) e na densidade da SPEC-008 medida (≈2.512) ⇒ a RULE-ECC-07 **exige** propor a divisão **antes do Plan**, por fronteira de contrato. Proposta: **duas Specs** — (1) **SPEC-009 — Estado: Guarda e Recuperação** (CRITICAL D0–D8; inclui continuidade entre sessões); (2) **slot novo "Continuidade entre Candles e Contexto Ativo"**, número candidato **SPEC-051** (o próximo livre: SPEC-050 já é a candidata da Spec de Tempo — DHR-SPEC008-001; busca de 2026-12-18 por "SPEC-051": só aparece com prefixo de outro espaço de nomes — COG-/LRN-/GOV-/EXP-SPEC-051). Derivação na ABERTURA §3.

### 8.3 Re-apontamento em Specs baselined (atomic-spec §15 item 6)
**Varredura exaustiva** — Grep de `SPEC-009` em `specs/` (2026-12-18): **89 linhas** com ocorrência em 19 arquivos (SPEC-004/005/006/007/008/048 — plan, research, checks e ABERTURA), todas lidas por Grep com contexto. Classificação por **assunto da própria ocorrência**:

| Grupo | Onde (por ID de Spec e seção) | Assunto | Disposição |
|---|---|---|---|
| G1 | SPEC-004 plan (fronteira BL-003; Non-goals; RULE-CBP-011; BASpec-CBP-011; ADV; §7-bis; Decisões abertas), research, checks (D9 por referência; CC; BL-003), ABERTURA; SPEC-005 plan (Non-goals; ADV; §7-bis), research, ABERTURA; SPEC-006 plan (D0/D1 Non-goals; ADV de escopo; tabela de abertas), research, ABERTURA | "estado persistente por agente = SPEC-009 / G-001"; reconstrução D9 "por referência" ao estado por agente | **FICA** (o assunto fica na SPEC-009) |
| G2 | SPEC-006 plan (nota de gate BL-003/BL-011), research e ABERTURA (BL-003/BL-011) | gatilho `spec:SPEC-009 em redação` | **FICA** (o gatilho fica na SPEC-009) |
| G3 | SPEC-006 errata DHR-REAPONT-001 (N-G); SPEC-007 plan (Non-goal EXP-SPEC-021; tabela COL-EXP-05; nota de gate BL-011; Perguntas), ABERTURA ("Episódios/experiência — SPEC-017 (+SPEC-009)"), research ("SPEC-017 (Pattern Memory) + SPEC-009"; grupo E); SPEC-048 plan e ABERTURA | "experiência / independência de experiência → SPEC-009/017" | **FICA** como texto (endereço já declarado "indicativo"); leitura proposta na ata: modelo de episódio e independência de experiência = SPEC-017 (aprendizado = SPEC-018); a SPEC-009 só **guarda**, se a SPEC-017 pedir (P-9) — **sem errata** |
| G4 | SPEC-007 ABERTURA (fronteira "continuidade de runtime entre sessões"; "memória entre sessões … SPEC-009/043 (runtime)") e research | "continuidade de runtime entre sessões → SPEC-009" | **FICA** (continuidade entre sessões permanece na SPEC-009 em qualquer divisão; janela de contexto = SPEC-043) |
| G5 | SPEC-008 plan (P-6; RULE-MDC-010 (e); Non-goals; "Requisitos a outras Specs"; Dependências; R-11; Decisões abertas), ABERTURA, research (§3.4, L-3, §7, validade do Dossiê), `sources/SRC-ANTH-MULTI-01.txt` | "COMO guardar livro/cursor/chaves = SPEC-009" | **FICA** |
| G6 | SPEC-007 research (F1 — "MC-RAG-001 RAG-SPEC-009") | outro espaço de nomes (RAG-SPEC-009 do MC-RAG-001), **não** este slot | fora da regra (falso positivo de busca) |

**Resultado:** nenhuma ocorrência fala de "continuidade entre candles" ou "contexto ativo" ligada a SPEC-009 (busca casando `SPEC-009` com continuidade/contexto/sessão/candle/expira/compacta/recupera, 2026-12-18: só G3/G4/G5). **Nenhuma errata de re-apontamento é necessária** com a divisão proposta. Se Andraus recusar P-9 e mandar a experiência para a SPEC-009, também não há errata (G3 já diz "SPEC-009/017"); muda só o escopo da SPEC-009 (e o dimensionamento — ver ABERTURA §3). **Regra de busca para a ata** `[PROPOSTA]` (padrão DHR-SPEC048-001 Q-7, adaptado): "julgar cada ocorrência de `SPEC-009` pelo assunto da própria oração; re-apontar à SPEC-051 só ocorrência ligada a **continuidade entre candles** ou **contexto ativo**; todas as demais ficam; histórico de versões/rodadas não é editado (INV-07)". Contagem por arquivo: SPEC-004 21 · SPEC-005 8 · SPEC-006 13 · SPEC-007 19 · SPEC-008 24 · SPEC-048 4 (= 89). A busca é refeita quando a ata for escrita.

### 8.4 Itens do RMR-001 e gatilhos (DHR-BACKLOG-ABERTURA-001) — **o Especificador não promove**
Vinculados por regra (gatilho `spec:SPEC-009 em redação`): **BL-003** e **BL-011**. Disposições propostas na ABERTURA §9 (declaração final no Plan, `[STRUCT-13]`). **Re-apontamento de gatilho: nenhum** — os dois tratam de persistência/retenção (ficam na SPEC-009); nenhum item tem gatilho ligado a continuidade entre candles ou contexto ativo (Grep de "candle" e "contexto ativo" no painel, 2026-12-18: nenhuma ocorrência). Estados **inalterados** (`ATIVADO`).

---

## 9. Incidência de RULE-ECC-05 (Multi-Lente) e de CC-12

- **RULE-ECC-05: incide** — a Spec guarda e devolve o estado do Manager e dos agentes analíticos (retomada após queda muda o que o Manager faz). Três lentes em §5.
- **CC-12 / RULE-PD-01: não incide.** A SPEC-009 não é Spec de especialidade de escola (não interpreta Elliott/SMC/ICT; só guarda). Nenhum `PD-xx` proposto. A regra "só barra fechada vira estado" é de plataforma/dado, não princípio de escola. `[INFERÊNCIA]` — o Revisor pode contestar.

---

## Sources (fontes `[EXTERNO]` — acesso 2026-12-18; capturas em `sources/`)

- [Event Sourcing — Martin Fowler](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Event Sourcing pattern — Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [Continue-As-New — Temporal](https://docs.temporal.io/workflow-execution/continue-as-new)
- [Write-Ahead Logging — PostgreSQL](https://www.postgresql.org/docs/current/wal-intro.html)
- [Log Compaction — Confluent](https://docs.confluent.io/kafka/design/log_compaction.html)
- [Persistence — LangGraph](https://docs.langchain.com/oss/python/langgraph/persistence)
- [MemGPT: Towards LLMs as Operating Systems — arXiv](https://arxiv.org/abs/2310.08560)
- [Generative Agents — arXiv](https://arxiv.org/abs/2304.03442)
- [Effective context engineering for AI agents — Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Bitemporal History — Martin Fowler](https://martinfowler.com/articles/bitemporal-history.html)
- [Repainting — TradingView Pine Script docs](https://www.tradingview.com/pine-script-docs/concepts/repainting/)
- Repositórios: ver §4.
