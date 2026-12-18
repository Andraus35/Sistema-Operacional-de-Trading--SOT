# Proposta de Abertura — SPEC-009: Cognitive State & Persistence Model (slot ROADMAP §7, FASE 4)

**Método:** `ROADMAP.md` §23 passo 1-bis + `atomic-spec.md` §15 (RULE-ECC-01/02/04/05/06/07) + DHR-BACKLOG-ABERTURA-001
**Autor:** Especificador Principal SOT (Claude Code, Opus 5.5)
**Data:** 2026-12-18
**Status:** **PROPOSTA DE ABERTURA** — aguarda parecer do Revisor (sobre o processo do Dossiê) e **homologação de Andraus** da definição da Spec. **NÃO** é baseline. `plan.md`/`checks.md` **não** foram escritos e só começam após a homologação desta abertura e por ordem expressa de Andraus. Tudo aqui é `[PROPOSTA]` salvo quando marcado `[FATO]` (texto homologado ou decisão registrada de Andraus, com âncora por ID). Nenhuma decisão aberta é fechada; nenhum baseline é tocado; nenhuma regra, campo, estado, transição ou ID normativo novo é criado.
**Depende de:** `research.md` (mesmo diretório — ler primeiro: §0 auditoria, §3 comparação, §4 repositórios, §5 lentes/WORKFLOW, §6 lacunas e conflitos, §8 escopo e re-apontamento) e `sources/`.
**Autorização:** ordem do Orquestrador por decisão de Andraus (AskUserQuestion, 2026-12-18): "SPEC-009 Estado e persistência" como próxima Spec; "Vincular BL-003 e BL-011 (ATIVADOS) à abertura" (vincular ≠ promover ≠ absorver — o Estado no painel **não** muda).
**Rodada:** R1 (1ª entrega).
**Prefixos de ID:** `P-n` = pergunta a Andraus · `CONF-n` = confirmação a Andraus · `CF-n` = conflito e `L-n` = lacuna (research §6) · `S-n`/`C-n` = itens de escopo desta proposta (índice de leitura, **não** IDs normativos).

> **Em uma frase (para o trader):** a SPEC-009 é o **cofre com caderno de bordo** do SOT — tudo o que o Manager, o relógio dos alarmes e, depois, cada analista precisam lembrar fica anotado em ordem, **sem apagar nada**; se a máquina cair às 3h no meio de uma missão de madrugada, o SOT volta **exatamente** de onde parou, sem repetir o que já fez, sem inventar o que perdeu e sem disparar alarme vencido. O cofre **não** opina sobre o mercado, **não** mexe na convicção e **nunca** manda ordem.

---

## 1. Número, nome, complexidade, profundidade

| Campo | Proposta | Justificativa |
|---|---|---|
| **Número** | **SPEC-009** (mantido) + uma 2ª Spec, **se** a divisão for aceita (P-2); número candidato **SPEC-051** | SPEC-009 é o slot (`ROADMAP.md` §7). SPEC-051 é o próximo livre: SPEC-050 já é a candidata da Spec de Tempo (DHR-SPEC008-001, linha P-2); busca de 2026-12-18 por "SPEC-051" só achou outros espaços de nomes com prefixo (COG-/LRN-/GOV-/EXP-SPEC-051). Número = Andraus decide. |
| **Nome** | **SPEC-009 — Estado: Guarda e Recuperação**; **SPEC-051 — Continuidade entre Candles e Contexto Ativo** | Se a divisão for **recusada**: mantém-se "Cognitive State & Persistence Model" (`[FATO]` ROADMAP §7). |
| **Complexidade** | **SPEC-009: CRITICAL — recomendado**. SPEC-051: **HIGH — recomendado**. | Guarda e retomada: queda no meio da gravação, fotografia corrompida, dois escritores, reexecução que diverge, tentativa de apagar, versão desconhecida, instante falso — terreno de D8. Continuidade/contexto: seleção determinística sobre o que já foi guardado; casos difíceis cabem em D7 (research §8.1). |
| **Profundidade-alvo** | SPEC-009 **D0–D8** (standard + adversarial); SPEC-051 **D0–D7** (standard) | `AGENTS.md` §4 (perfil **pinado**: CRITICAL = D0–D8). O slot diz "CRITICAL · D0–D7" ⇒ divergência **CF-1**, levada a Andraus (P-1); não elevo nem rebaixo em silêncio. D6 (protocolo do quadro): **não aplicável como dono** — a SPEC-009 não publica no quadro; só guarda portadores fora dele (§2). |
| **Maturidade-alvo** | L3 (Testável) na baseline; gate E3 por-Spec (RULE-MM-05, SPEC-021) | Mesmo regime das Specs anteriores. |
| **Classe predominante** (orientação, não vinculante — CC-11 por BASpec) | **D** em tudo + **C** na trava constitutiva · **H/P: nenhuma** | §4. |

**Natureza:** Spec de **infraestrutura cognitiva de runtime** (Trilha B), que guarda estado do Manager e dos agentes analíticos. **RULE-ECC-05 incide** (research §5/§9). **CC-12 não incide** (research §9).

**Validade do Dossiê (ECC-VAL-001):** acesso 2026-12-18 → **2027-03-18** (CRITICAL/HIGH, 90 dias), para as duas peças. Se a SPEC-051 abrir depois dessa data, refaz-se a pesquisa (fail-closed).

---

## 2. Fronteira e escopo

### 2.0 Acepções (CC-10 / RULE-SEM — evitar o mesmo nome para coisas diferentes)
| Palavra | Nesta Spec significa | **Não** significa |
|---|---|---|
| **estado** | o dado guardado de um **portador** (ex.: livro de bordo do ciclo, alarme armado, o que um agente precisa lembrar) | estado epistêmico da hipótese (CHM-001); estado de objeto do quadro (`publication_state`/`domain_state` — SPEC-004, M-001); estado de FSM (WF-A02/WF-F02), que é **reconstruído** a partir do que se guarda |
| **memória operacional** | estado **ativo** (vale agora) + **arquivo** (histórico auditável) do portador | memória de trabalho (quadro — SPEC-004); memória permanente (KG — SPEC-006); experiência/episódios (SPEC-017/018) |
| **compactação** | **fotografia derivada** (com hash, regenerável do registro) e **segmento novo** de registro que começa de uma fotografia verificada; o antigo fica arquivado | compactação por chave (guarda só o último valor — REJEITADA, research §3.3); resumo feito por modelo (REJEITADO como estado; janela de contexto = SPEC-043) |
| **expiração** | fim de **validade** do registro (estado terminal, com histórico) | apagamento (INV-07; RULE-CBP-010) |
| **sessão** | período em que o SOT está ligado e rodando (entre ligar/desligar ou queda/volta) | sessão de pregão; Killzone (WF-K01); "thread" de um modelo de linguagem |
| **recuperação** | voltar ao último estado **gravado e verificado** e continuar | adivinhar o que se perdeu; repetir efeito já feito |

### 2.1 Dentro do escopo — SPEC-009 (Estado: Guarda e Recuperação)
- **S1 Inventário de portadores de estado (quem guarda o quê, quem é dono).** Tabela fechada: cada portador com **dono do conteúdo**, **quem escreve**, **quem lê**, classe de validade e de retenção. Portadores **sob** a SPEC-009: livro de bordo do ciclo, cursor de consumo e chaves de idempotência do Manager-Fase-1 (pedido `[FATO]` da SPEC-008 — RULE-MDC-010 (e); "Requisitos a outras Specs"); alarmes e prazos armados (pedido a confirmar na abertura da Spec de Tempo); estado de cada agente analítico (G-001 — **envelope** aqui, **carga útil** na Spec de cada agente, P-4). Portadores **fora**: log do quadro (SPEC-004 — RULE-CBP-011), KG (SPEC-006/H-001), notificações (SPEC-005; o cursor é **dado do consumidor**, guardado aqui só a pedido dele). Portador não listado ⇒ gravação recusada e registrada. *(Lição C01/C10: o inventário é **uma** tabela, citada pelas demais seções, não repetida.)*
- **S2 Envelope comum do registro de estado (lado lógico de G-001, se P-4 = A).** Identidade do portador e do registro; espaço (ativo / missão / ciclo / agente); **versão do esquema no envelope** (nunca dentro do objeto canônico — CEM-001, "Declaração de Versão do CEM"); autoria **autenticada pelo runtime** (mesma linha de RULE-CBP-014 da SPEC-004); instante de **validade** e instante de **gravação** (bitemporal — DHR-H001-001 D1; research §3.8); hash do conteúdo; **referências** a objetos canônicos (hipótese, evidência, convicção), **nunca cópia** deles. Propriedades derivadas não entram no registro (CHM-001: "As propriedades derivadas não integram o contrato persistido."). Campos exatos: no Plan, **sem** ID normativo novo nesta abertura.
- **S3 Gravação só-inserção e atualização.** Registro nunca alterado nem apagado (INV-07); "atualizar" = gravar nova versão com **versão esperada**; divergência ⇒ recusa nomeada, nunca sobrescrita (research §3.2); gravação idempotente pela chave do portador; a gravação só se dá por **confirmada** depois de durável (o portador não segue antes — RULE-MDC-010 (b) do lado da SPEC-008).
- **S4 Serialização e evolução de formato.** Forma canônica do conteúdo; leitura de versão antiga por **conversão determinística** registrada; **versão desconhecida ⇒ recusa** (fail-closed); reescrever registro antigo para o formato novo é **proibido** (research §3.2).
- **S5 Integridade.** Hash por registro e encadeamento por portador; na carga, hash divergente ou elo quebrado ⇒ o portador **não** é carregado como verdade: estado = **INDETERMINADO**, registro do achado, aviso e escalada a Andraus (nunca "consertar" por palpite — RULE-MET-01).
- **S6 Compactação não destrutiva.** Fotografia derivada a cada N registros ou por evento (N = parâmetro, CC-09), com hash, **regenerável** do registro, que **nunca** substitui o registro; segmento novo a partir de fotografia **verificada**; o segmento antigo vai para o **arquivo**, auditável (research §3.3).
- **S7 Recuperação após falha e continuidade entre sessões.** Retomada = última fotografia **verificada** + cauda do registro; cursor e chaves de idempotência retomados juntos; efeito gravado e não confirmado é refeito **com a mesma chave** (quem refaz é o portador — RULE-MDC-010 (b)); o instante de retomada é **fato registrado** vindo do serviço de tempo (a SPEC-009 **nunca** lê relógio); o que não está no registro não existe. Parada **planejada** (desligar) = mesmo caminho, com marca de encerramento limpo. "Venceu durante a queda" é semântica do serviço de tempo (requisito T-6 da SPEC-008 à Spec de Tempo), não daqui.
- **S8 Expiração não destrutiva.** Validade por **classe de portador** (valores = parâmetros, CC-09); vencido ⇒ estado terminal com histórico, nunca apagado (mesma linha de RULE-CBP-010 da SPEC-004, sem redefini-la); instante de referência sempre registrado.
- **S9 Retenção e arquivo.** Duas camadas — **ativa** (o que vale agora) e **arquivo** (histórico); movimento por **regra fixa** (validade vencida, ciclo encerrado), só depois de conferido o hash na camada de destino; **nada é apagado** (INV-07). Prazos = parâmetros. Fonte de requisitos: MC-EXP-001 §23–24 e EXP-SPEC-023..030 (ref. externa, **não-normativa**), com COL-EXP-01..04 aplicadas (BL-011).
- **S10 Isolamento e escrita só pelo dono.** Espaço por ativo/missão/agente (WF-P01); só o dono escreve no próprio portador; leitura do estado de outro agente **não** é canal de conversa — coordenação continua **exclusivamente** via quadro (RULE-BB-001) (CONF-2).
- **S11 Serviço às consumidoras (requisitos de interface).** Atende, sem redefinir: SPEC-008 — guardar livro de bordo, cursor e chaves de idempotência (`[FATO]` "Requisitos a outras Specs"; RULE-MDC-010 (e)); Spec de Tempo (não aberta) — guardar alarmes e prazos armados com o mesmo regime (requisito `[PROPOSTA]`, confirmado só na abertura dela); agentes SPEC-010..013 — envelope comum para o que cada um decidir guardar (P-4).
- **S12 Trava constitutiva (Classe C, E3).** O serviço de estado **não** cria nem edita hipótese, evidência ou convicção (só guarda **referência**); **não** reinterpreta conteúdo (CEM-001: "Nenhum componente do sistema possui autoridade para reinterpretar ou modificar uma Evidência publicada."); **não** grava custo em lugar algum ligado ao Conviction Vector (INV-04); **não** apaga (INV-07); **não** monta TMP/Signal Package nem emite ordem (INV-05); **não** usa modelo de linguagem para decidir o que guardar, resumir ou esquecer (Classe D; ENF-03). Tentativa ⇒ recusada e registrada.

### 2.2 Dentro do escopo — SPEC-051 (Continuidade entre Candles e Contexto Ativo) — **se** a divisão for aceita; senão, volta à SPEC-009
- **C1 Fechamento de candle como evento registrado**, por TF da tripla de WF-T01; **barra em formação = INDETERMINADO**, nunca fato (research §3.9). Quem emite o evento (serviço de tempo × fonte de dados) = lacuna a fechar na abertura da SPEC-051 (L-4).
- **C2 O que atravessa de um candle para o outro:** só **referências** a estado vigente (hipóteses `ACTIVE`/`DOMINANT` por CHM-001, alarmes armados, ciclos abertos), lidas sob **corte de tempo**; nada copiado, nada recalculado.
- **C3 Contexto ativo por despacho:** seleção **determinística** do estado vigente de um agente para um ciclo, sob corte bitemporal ("o que valia e o que se sabia neste instante") — registrada, reproduzível. **Fora:** montar o pacote de evidência (SPEC-048) e caber na janela do modelo (SPEC-043).
- **C4 Envelhecimento:** referência que perdeu validade sai do contexto ativo **com registro** (sem apagar).
- **C5 Contexto ausente ou inconsistente ⇒ INDETERMINADO** com abstenção produtiva (RULE-MET-02: o que falta, o que mudaria a conclusão).

### 2.3 Fora do escopo (Non-goals)
| Item | Motivo | Dono |
|---|---|---|
| Durabilidade e reconstrução do **log do quadro** | BASELINE (RULE-CBP-011) | **SPEC-004** |
| Enum de estados de objeto não-hipótese no quadro | **M-001 ABERTA** (enum) | SPEC-004 / Andraus (P-6) |
| Memória permanente, conhecimento, grafo | BASELINE; H-001 FECHADA | **SPEC-006** |
| Transporte de avisos; o cursor como conceito | BASELINE | **SPEC-005** (a SPEC-009 só **guarda** o cursor a pedido) |
| Conteúdo do livro de bordo, FSM do ciclo, retomada do ciclo | BASELINE | **SPEC-008** |
| Semântica de tempo: Killzone, alarme, prazo vencido na queda | slot candidato | **Spec de Tempo** (candidata SPEC-050) |
| Experiência/episódios, independência de experiência, valor/decaimento de experiência | COL-EXP-05; K-001 ABERTA | **SPEC-017** / **SPEC-018** (P-9) |
| Pacote de evidência entregue ao analista | BASELINE | **SPEC-048** |
| Janela de contexto do modelo, compressão por resumo | slot | **SPEC-043** |
| Missão (objeto, portfólio) e fila de revisão de WF-K04 (conteúdo) | slots | **SPEC-015** / **SPEC-014** |
| Journal de decisão / checkpoint humano | WF-J01 | **SPEC-018** |
| Rastreamento, custo, tokens; reconstrução de decisão D9 | slots | **SPEC-040** / **SPEC-041** (consomem o que se guarda aqui) |
| Motor físico (banco, formato binário, réplica) | ROADMAP §22; G-001 parte física | **BUILD** (P-5) |
| Cálculo de convicção; R:R; ordem | INV-03/04/05 | SPEC-003 / RISK-SPEC / Bot Trade Finance |

### 2.4 Anti-dupla-posse (anti-double-ownership)
| Vizinha | A SPEC-009 faz | A vizinha faz | Linha de corte |
|---|---|---|---|
| **SPEC-004** (BASELINE) | guarda portadores **fora** do quadro | guarda e reconstrói o quadro | O que é publicado no quadro é da SPEC-004; a SPEC-009 nunca regrava objeto do quadro (CF-3) |
| **SPEC-005** (BASELINE) | guarda o cursor **do consumidor** que pedir | define cursor, entrega, dead-letter | transporte ≠ fonte de verdade (S7 da SPEC-005) |
| **SPEC-006** (BASELINE) | estado **operacional**, curto, por portador | memória **permanente** | "Nunca misturar" (SPEC-006 D0); promoção estado→conhecimento = SPEC-006/007 |
| **SPEC-008** (BASELINE) | **como** guardar e retomar o livro, cursor e chaves | **o quê** guardar e como o ciclo usa | RULE-MDC-010 (e): "COMO guardar = SPEC-009" |
| **Spec de Tempo** (não aberta) | guarda alarmes/prazos com durabilidade | FSM do alarme, Killzone, prazo, instante | requisito `[PROPOSTA]`; vira obrigação só na abertura dela |
| **SPEC-010..013** (não abertas) | envelope comum (G-001 lado lógico) | **carga útil** do próprio estado | P-4 |
| **SPEC-017/018** | guarda, se pedido | modelo de episódio, independência e valor de experiência | P-9 |
| **SPEC-043 / SPEC-048** | (SPEC-051) seleciona **referências** vigentes | caber na janela / montar o pacote | C3 |
| **SPEC-040/041** | registros com autoria, instantes e hash | observar e reconstruir decisões | leitura só; nada redefinido |

---

## 3. Quantidade e dimensionamento (RULE-ECC-07) — **divisão proposta**

**BASpecs candidatas (só títulos; numeração e prefixo no Plan):**
- **SPEC-009 (11):** 1 inventário de portadores e dono · 2 envelope comum (G-001 lógico) · 3 gravação só-inserção com versão esperada e idempotência · 4 serialização e evolução de formato · 5 integridade e carga fail-closed · 6 compactação não destrutiva (fotografia/segmento) · 7 recuperação após falha e continuidade entre sessões · 8 expiração não destrutiva · 9 retenção e arquivo em camadas · 10 isolamento e escrita só pelo dono · 11 trava constitutiva (C/E3). *(S11 — serviço às consumidoras — vira seção de interface, não BASpec.)*
- **SPEC-051 (5):** 1 fechamento de candle registrado / barra em formação · 2 o que atravessa o candle · 3 contexto ativo por despacho · 4 envelhecimento · 5 contexto ausente ⇒ INDETERMINADO.

**Linhas previstas do corpo normativo** `[INFERÊNCIA]` — mesmo método da abertura da SPEC-008 (§3 de lá): fixo **≈839** (sem errata de re-apontamento — research §8.3 não achou nenhuma a fazer), **≈74 por BASpec** em CRITICAL e **≈67,5** em HIGH, **≈20 por Enforcement Contract**. Verificação cruzada por densidade "tudo incluído": baixa ≈95 por BASpec (SPEC-004) e alta **≈157** — **medida** no Plan da SPEC-008 v1.2 (corpo 1.885 linhas / 12 BASpecs — Retrospectiva SPEC-008, item 1).

| Cenário | Central (fixo + BASpecs + ECs) | Faixa (≈95 · ≈157 por BASpec) | Leitura RULE-ECC-07 (alerta 1.900 · teto 2.000) |
|---|---|---|---|
| **Spec única** (16 BASpecs, ~10 ECs, CRITICAL) | 839 + 16×74 + 10×20 = **≈2.223** | 1.520 – 2.512 | Central **acima do teto**; topo da faixa 1,26× o teto ⇒ divisão **deve** ser proposta antes do Plan |
| **SPEC-009** (11 BASpecs, ~8 ECs, CRITICAL) | 839 + 11×74 + 8×20 = **≈1.813** | 1.045 – 1.727 | Abaixo do alerta; **acima de 1.600** ⇒ **Andraus confirma** (P-3) |
| **SPEC-051** (5 BASpecs, ~3 ECs, HIGH) | 839 + 5×67,5 + 3×20 = **≈1.237** | 475 – 785 | Abaixo de 1.600 (em CRITICAL: 839 + 5×74 + 60 ≈ **1.269**) |

**Sensibilidade:** se Andraus **recusar** a P-9 e mandar a experiência para a SPEC-009 (+~2 BASpecs, +~2 ECs), a SPEC-009 vai a ≈2.001 — **acima do teto** ⇒ seria preciso nova divisão antes do Plan. **Incertezas:** base n=2 Plans medidos; densidade varia ~1,7× entre Specs; histórico de rodadas fica **fora** do corpo (BP-06 / `HISTORICO.md`, como na SPEC-008).

**Proposta de decomposição (recomendada): duas Specs por fronteira de contrato.** A SPEC-009 **produz** guarda e retomada (gravar, ler, verificar, arquivar, retomar) e **consome** pedidos dos portadores; a SPEC-051 **consome** o que está guardado e **produz** a seleção do que vale agora (por candle, por despacho). O que muda junto fica junto: mudar o regime de durabilidade (fotografia, integridade, arquivo) não mexe em qual candle conta; mudar a tripla de TFs (WF-T01) ou a regra de barra fechada não mexe no cofre. Não é divisão por fase nem por tipo de tarefa (RULE-ECC-07).

**Alternativas registradas:** (B) **Spec única** — passa do teto; só se Andraus mandar. (C) **SPEC-009 sem continuidade/contexto**, deixando essas regras dentro de cada Spec de agente (SPEC-010..013) e da SPEC-043 — a regra "só barra fechada vira estado" seria escrita 4 vezes (risco C01 de contradição interna). (D) **Três peças** (guarda · recuperação · continuidade) — corta guarda de recuperação, que mudam juntas (a recuperação lê exatamente o que a guarda grava); fixo de ~840 linhas repetido.

**Ordem proposta:** Plan da **SPEC-009 primeiro** (a SPEC-008 já espera por ela); a abertura da **SPEC-051** fica para **depois** da abertura da Spec de Tempo (o evento de fechamento de candle provavelmente nasce lá — L-4) e, de preferência, da SPEC-010 (que diz o que o Elliott carrega de um candle ao outro). Se ela abrir dentro da validade deste Dossiê (até 2027-03-18), pode usá-lo; senão, Dossiê novo.

---

## 4. Classe RULE-MECH-01 (CC-11) — orientação por tipo de BASpec

- **Classe D (regra fixa, sem modelo):** inventário; envelope; gravação com versão esperada; serialização e conversão; integridade (comparação de hash); fotografia e segmento; recuperação; expiração; retenção e arquivo; isolamento; toda a SPEC-051 (seleção por corte de tempo, evento de candle, envelhecimento).
- **Classe C (E3, fail-closed):** a trava S12 — tentativa de apagar, de reescrever registro, de gravar conteúdo canônico (em vez de referência), de gravar custo ligado à convicção, de usar modelo para decidir o que guardar/resumir/esquecer, de montar TMP/Signal Package ou emitir ordem ⇒ **recusada** e registrada. **Justificativa CC-11** `[INFERÊNCIA]`: o risco negado é alto e irreversível (apagar história fere INV-07 e destrói a reconstrução D9; custo na convicção fere INV-04); a trava não chama modelo (Economicidade preservada).
- **Classe H/P: nenhuma.** Se o Plan precisar de julgamento (ex.: "o que vale a pena guardar"), o escopo está errado ⇒ volta a Andraus. Notas que um agente H/P quiser guardar são **conteúdo dele** (SPEC-010..013), guardado aqui por regra fixa (research §3.6).
- **Pisos de nível (D2) propostos:** gravação de registro **E2** (estado usado em decisão de despacho); recuperação **E2**; carga com verificação de integridade **E3 fail-closed** (estado corrompido nunca carregado como verdade); movimento para o arquivo **E2** com conferência de hash antes; expiração **E1**; trava **E3**. Economicidade nunca rebaixa nível. ENF-07: cada E3 declara método de falso-DENY (carga legítima recusada), limiar = lacuna aberta.

**Critério 4Es:** Eficácia — um cofre que apaga, adivinha ou deixa dois escritores sobrescreverem cria estado falso que leva a despacho errado; por isso tudo é D e a trava é C. Efetividade — mesma sequência de registros ⇒ mesmo estado reconstruído. Eficiência — fotografia evita reexecutar o registro inteiro na volta. Economicidade — zero chamada de modelo.

---

## 5. Princípios de Domínio (RULE-PD-01 / CC-12) — **NÃO incide**
A SPEC-009 (e a SPEC-051) não são Specs de especialidade de escola; não interpretam Elliott/SMC/ICT. Nenhum `PD-xx`. `[INFERÊNCIA]` (research §9).

---

## 6. Constitution Check preliminar (CC-01..CC-12) — a completar no Plan

| ID | Situação | Nota |
|---|---|---|
| CC-01 | Aplica (indireto) | Não ordena agentes nem cria hipótese; guarda referências; ICT não ganha caminho para criar hipótese via estado (só guarda o que o dono publica). |
| CC-02 | **Aplica — foco** | Não redefine CHM-001/CEM-001/CCM-001/CEE-001 nem SPEC-004/005/006/008: guarda **referência**, não cópia; versão no envelope, não no objeto canônico (CEM-001 "Declaração de Versão do CEM"); propriedades derivadas fora (CHM-001). Se algum portador guardar cópia de Evidência, vale CEM-001 "Nível 3 — Repository Compliance" ("Preservar histórico, estados, versões e linhagem"). |
| CC-03 | Aplica (negativo) | Não calcula nem guarda convicção calculada como fonte; J-001/N-001 intocadas; 8 dimensões intocadas. |
| CC-04 | **Aplica** | CEE-001 §10 S4 (custo fora da convicção) na trava; nenhum sinal sai daqui (§11). |
| CC-05 | Aplica | SPEC-009 CRITICAL / SPEC-051 HIGH propostos — P-1/P-2 (CF-1). |
| CC-06/07 | Diferido ao Plan | Engineering Cards no BUILD. |
| CC-08 | **Aplica — foco** | Pais por referência (não é filha do MMC-001 — `[INFERÊNCIA]`): INHERITS candidatos — INV-07; RULE-BB-001/004; CHM-001 (contrato persistido); CEM-001 (princípio fundamental; Repository Compliance; Declaração de Versão); SPEC-004 RULE-CBP-010/011/014 (por leitura, sem redefinir); SPEC-005 S3/S7; SPEC-008 RULE-MDC-010 (requisito a satisfazer); DHR-SPEC008-001 P-6; DHR-H001-001 D1 (bitemporal; físico do KG). REMOVED vazio (proposta). |
| CC-09 | **Aplica** | Nenhum número (frequência de fotografia, validades, prazos de retenção, tempo de retomada = INDETERMINADOS); estado corrompido/ausente = INDETERMINADO. |
| CC-10 | **Aplica — foco** | Acepções em §2.0 (estado, memória operacional, compactação, expiração, sessão, recuperação). |
| CC-11 | Aplica (§4) | Por BASpec; D + C; zero H/P. |
| CC-12 | **NÃO incide** (§5) | — |

---

## 7. Decisões de Andraus que entram nesta Spec — disposição proposta

| Decisão | Fonte | Disposição |
|---|---|---|
| Livro de bordo só-de-acréscimo; estados do ciclo/alarme **não** viram estado de objeto do quadro; **como** guardar = SPEC-009 | DHR-SPEC008-001 §1 (P-6, recomendação aceita); SPEC-008 RULE-MDC-010 (e)(f) | **Incorporar** como requisito a satisfazer (S1, S7, S11). |
| SPEC-008 Plan v1.2 BASELINE (livro, cursor, chaves; sem relógio) | DHR-SPEC008-005 | **Atender** sem redefinir (S11; S7 "nunca lê relógio"). |
| Mecanismo físico do KG = só-inserção bitemporal (Opção C); G-001 **não** fechada | DHR-H001-001 D1, §4 | **Adotar a disciplina** bitemporal no registro (S2); físico de estado = P-5. |
| Mecânica append-only + supersessão (M-001 parcial) | ROADMAP, estado da SPEC-004 (DHR-SPEC004-002) | **Respeitar**; enum segue aberto (P-6). |
| Event Bus = camada fina; transporte ≠ fonte de verdade | EVENT-BUS-001 FECHADA (DHR-SPEC005-002) | **Respeitar** (research §3.5). |
| Validade do Dossiê por complexidade | ECC-VAL-001 (DHR-DEC-003) | Aplicada (90 dias). |
| Vincular BL-003 e BL-011 à abertura | Andraus, AskUserQuestion 2026-12-18 | Aplicado (§9); Estado no painel inalterado. |

---

## 8. Re-apontamento — errata e gatilhos (só proposta; nada executado)

- **Errata em Spec baselined: nenhuma.** Varredura exaustiva (research §8.3: 89 linhas em 19 arquivos, classificadas G1–G6) não achou ocorrência de `SPEC-009` ligada a continuidade entre candles ou contexto ativo; "continuidade entre sessões" (SPEC-007) **fica** na SPEC-009; "experiência → SPEC-009/017" **fica** como texto (endereço já "indicativo"). **Regra de busca para a ata** `[PROPOSTA]`: research §8.3 (refeita no ato).
- **Gatilhos do RMR-001: nenhum re-apontamento.** BL-003 e BL-011 ficam com `spec:SPEC-009 em redação` (assunto = guarda/retenção, que fica aqui); nenhum item cita candle ou contexto ativo.
- **ROADMAP §7/§26:** registrar a abertura e, se aceita, o slot SPEC-051 (FASE 4, indicativo) — só Orquestrador/Andraus (§12).
- **Leitura de "experiência → SPEC-009/017"** (P-9): registrar na ata, sem errata.

---

## 9. Itens do backlog vinculados por regra — disposições PROPOSTAS (declaradas no Plan; o Especificador não promove)

- **BL-003** (persistência física de hipótese/estado; `ATIVADO`, DHR-BACKLOG-001) — `Disposição: PARCIAL` — motivo: **entra** o estado persistente por agente (lado lógico de G-001 — S2) e a guarda/retomada do estado operacional (livro de bordo, cursor, chaves, alarmes — S1/S7/S11); **fora**: a persistência da **hipótese** em si (vive no quadro — SPEC-004 — e no KG — SPEC-006, que já declarou `PARCIAL` e incorporou o contrato lógico do KG), o motor físico do KG (H-001 FECHADA) e o motor físico dos registros de estado (G-001 parte física — P-5, BUILD). Estado no painel **não muda** (`Absorvido` é de Andraus — `ANALISE-BL-003-BL-011-ATIVADOS-2026-11-01.md` §3).
- **BL-011** (MC-EXP-001; `ATIVADO`) — `Disposição: REFERÊNCIA` — motivo: fonte de requisitos para retenção, decaimento (só como **validade**, não como valor de experiência), arquivo, compressão e integridade (MC-EXP-001 §7.6, §23–24; EXP-P10/P11; EXP-SPEC-023..030), aplicando as colisões homologadas COL-EXP-01 (status: REJEITAR efeito → PROPOSTA), COL-EXP-02 (G-gates: REJEITAR global → gate LOCAL), COL-EXP-03 (I-EXP/EXP-P → ADAPTAR como locais), COL-EXP-04 (Working Memory → SPEC-004); **fora**: modelo de Experiência/episódios e independência de experiência (SPEC-017/018 — P-9; COL-EXP-05 lado evidência já re-apontado à SPEC-007 — DHR-BENCH-INTEL-001 D8). Estado **não muda**.
- **Varredura `ATIVADO` (passo 11-bis):** a conferência por script (`backlog_triggers.py --abertura SPEC-009`; esperado: BL-003 e BL-011, alcance TOTAL) e a lista de outros `ATIVADO` são do Orquestrador (§12).
- **Só visibilidade (não vinculados):** BL-044/045/046 (processo dos Construtores — proposta de encaminhamento de 2026-12-18 em `governance/propostas/MELHORIAS-PROCESSO/`); BL-033 (provedor de dados — pode emitir o fechamento de candle, SPEC-051/L-4); BL-036 (telemetria de custo — SPEC-040).

---

## 10. Dependências e decisões abertas (CONS-01 — não fechar)

**Montante homologado:** SPEC-001, SPEC-002, SPEC-003, SPEC-004 v1.2, SPEC-005 v1.0, SPEC-006 (v1.7 + erratas), SPEC-007 v2.3, SPEC-048 v1.4, SPEC-008 Plan v1.2, MMC-001 v1.0, SPEC-019/020/021, CHM-001, CEM-001, CCM-001, CEE-001 v2.0, `WORKFLOW.md` v2.1. **A jusante (pedem algo à SPEC-009 ou a usarão):** Spec de Tempo (candidata SPEC-050, não aberta), SPEC-010..015, SPEC-017/018, SPEC-040/041, SPEC-043. **Pendência registrada do montante:** errata das 4 condições do Plan da SPEC-008 **mesclada como proposta**, homologação pendente de Andraus (handoff de 2026-12-18) — **não lida** nesta abertura; o Plan confere se ela toca RULE-MDC-010 ou os "Requisitos a outras Specs" antes de citar a SPEC-008 (`[DECISÃO NECESSÁRIA]` só se tocar).

**Abertas que esta Spec toca e não fecha:**

- **G-001 (ABERTA) — `[DECISÃO NECESSÁRIA]` — o "formato do caderno" de cada agente.** Duas leituras do alcance (research §6 CF-2). Proposta: separar o lado **lógico** (P-4) do **físico** (P-5).
  - **P-4 Opção A (recomendada):** a SPEC-009 escreve o **envelope comum** (identidade, espaço, versão do esquema, autoria, dois instantes, hash, referências) e a regra de gravar/ler/retomar; **cada Spec de agente** (SPEC-010..015) escreve a **carga útil** do próprio estado, citando o envelope. G-001 fica fechada **quanto ao envelope** só quando Andraus homologar o Plan da SPEC-009; a carga útil fecha agente a agente.
  - **Opção B:** a SPEC-009 escreve agora o esquema completo de cada agente — **não recomendada**: os agentes não estão especificados (inventaria campos — RULE-MET-01) e cria dupla posse com SPEC-010..015.
  - **Opção C:** a SPEC-009 só declara princípios e G-001 fica aberta até a SPEC-010 — **não recomendada**: a SPEC-008 (BASELINE) já precisa da guarda do livro, do cursor e das chaves.
  - **P-5 (lado físico) Opção A (recomendada):** motor físico decidido **no BUILD** (ROADMAP §22: "Não iniciar: … banco de dados"), junto da revisão da H-001 (DHR-H001-001 D5); registrar a H-001 (PostgreSQL só-inserção, bitemporal) como **candidato natural**, sem fixar. **Opção B:** fixar agora o mesmo motor da H-001 (é decisão física fora do momento — só por ato expresso de Andraus, como foi a H-001). **Opção C:** motor dedicado a fluxos de eventos — **não recomendada** (o repositório pesquisado é NÃO ELEGÍVEL pela licença — research §4; mais uma peça para manter).
- **M-001 (ABERTA — enum) — `[DECISÃO NECESSÁRIA]` — estados de objetos que não são hipótese no quadro.** A SPEC-008 já publica `dispatch_request`/`phase2_handoff` sem `domain_state` definido (SPEC-008 D6 item 5).
  - **P-6 Opção A (recomendada):** a SPEC-009 **não** toca M-001: o estado do ciclo/alarme/agente vive nos portadores **fora** do quadro (coerente com P-6 da SPEC-008); o enum fica com quem precisar dele primeiro (provável SPEC-015 — objeto Missão) ou numa errata da SPEC-004 por ordem de Andraus.
  - **Opção B:** a SPEC-009 propõe o enum — **não recomendada**: amplia o escopo (estoura o teto — §3) e invade a SPEC-004 (CC-02/INV-09).
  - **Opção C:** errata da SPEC-004 já agora, antes do Plan da SPEC-009 — possível, mas sem consumidor imediato que trave.
- **K-001 (ABERTA):** só para registrar que critério de **valor/decaimento de experiência** não é tratado aqui (validade ≠ valor).
- **C-001 (ABERTA):** redação EARS multi-condição — o Plan segue o padrão vigente.
- **Não tocadas:** J-001, N-001, SPEC-015-SCOPE, SPEC-045-RUNTIME-001, ECC-03-001, WF-D03, D-PCC-4.

---

## 11. Riscos (com contenção)

- **R-1 Queda na madrugada (WF-K04) sem ninguém olhando** — S7 retomada de fotografia verificada + cauda; S5 integridade fail-closed; aviso e escalada a Andraus; nunca "consertar" por palpite.
- **R-2 Estado corrompido carregado como verdade** — S5 E3 fail-closed ⇒ INDETERMINADO; cenários D8 (hash divergente, elo quebrado, fotografia que não bate com o registro).
- **R-3 Dois escritores sobrescrevendo** — S3 versão esperada; S10 escrita só pelo dono.
- **R-4 Efeito repetido na volta (despacho duplo, alarme armado duas vezes)** — chaves de idempotência retomadas junto (S7); quem refaz o efeito é o portador, com a mesma chave (RULE-MDC-010 (b)).
- **R-5 Apagar história por "limpeza"** — S8/S9 sem apagamento; trava S12 (C/E3).
- **R-6 Resumo de modelo virando "estado" e perdendo detalhe crítico** — REJEITADO (research §3.7); trava S12; P-7.
- **R-7 Cofre virando canal de conversa entre agentes** — S10 + RULE-BB-001 (CONF-2).
- **R-8 Custo vazando para a convicção** — trava S12 (INV-04).
- **R-9 Formato mudou e o estado antigo não lê** — S4 conversão determinística; versão desconhecida ⇒ recusa.
- **R-10 Relógio da máquina errado na volta** — S7 instante de retomada vindo do serviço de tempo, registrado; a SPEC-009 nunca lê relógio.
- **R-11 Dupla posse com SPEC-004/005/006/008/043/048/017** — §2.3/§2.4; CONF-1.
- **R-12 Plan grande demais** — §3 divisão; P-3; sensibilidade à P-9.
- **R-13 Barra em formação tratada como fato** (SPEC-051) — C1 INDETERMINADO.
- **R-14 Ordem: Spec de Tempo ainda não aberta** — S11 requisito `[PROPOSTA]`; SPEC-051 só depois dela (L-4).

### 11-bis. Lições do loop aplicadas já na abertura
- **C10 (FSM em prosa):** se o Plan tiver máquina de estados (ex.: vida do registro, da fotografia ou da retomada), ela vai **em tabela** no formato de `governance/propostas/MELHORIAS-PROCESSO/CONVENCAO-TABELA-FSM.md`, com linha de falha para cada efeito com falha possível, e **cruzada** com as FSMs vizinhas (WF-A02, WF-F02 reconstruída do livro); nenhum estado/transição dos vizinhos é criado aqui.
- **C07 (âncora por linha):** esta abertura cita por **ID/seção**; números de linha só na contagem da varredura (research §8.3), refeita no ato da ata.
- **C01 (fato em vários lugares):** inventário de portadores e acepções são **uma** tabela cada, citadas pelo resto; no Plan, tabela fato→locais (P13/BP-04) antes de cada entrega.
- **P15 / BP-03 (revisão por delta):** a partir da R2, entrega com versão intermediária commitada e pacote de delta para o Revisor.
- **H2 (medir detectores):** o Orquestrador roda e **registra o resultado** de `fsm_check.py`, `cenario_precondicao.py` e do pré-gate no Plan (BL-044), para medir o ganho antes de qualquer promoção a bloqueante.

---

## 12. Edições a documentos de governança — NÃO executadas

O Especificador **não** edita ROADMAP, CATALOGO, RMR-001, CONFLICT-MAP, WORKFLOW, RULES, atas, AGENTS.md, agentes, canon nem Specs baselined. Após a homologação, cabe ao Orquestrador/Andraus: ata de abertura (com a regra de busca de research §8.3 e a leitura da P-9); ROADMAP §7 (e slot SPEC-051 + §26, se aceito); CATALOGO; RMR-001 — **nada a re-apontar** (só nota de vínculo, se for o costume); WORKFLOW — **nada** (nenhuma divergência encontrada); regenerar `docs/MATRIZ-WORKFLOW-SPEC.md` (não-normativa) se Andraus quiser incluir WF-K04/WF-A03/WF-P01 com a SPEC-009 como coadjuvante.

**Comandos a rodar (não tenho Bash — para o Orquestrador):**
- `python scripts/loop_ledger.py --retro-check SPEC-008` (retrospectiva `FEITA` exigida antes de abrir outra Spec — AGENTS §12 passo 5)
- `python scripts/backlog_triggers.py --abertura SPEC-009` (esperado: BL-003 e BL-011)
- `python scripts/check_repo_research.py specs/features/SPEC-009` e `--all` (esperado OK: 4 elegíveis, 1 não elegível coerente)
- `python scripts/build_map.py` e `--check` (BL-019)
- `python scripts/check_refs.py` · `python scripts/check_doc_sync.py` · `python scripts/check_invariants.py` (informativos)
- `python scripts/pre_entrega.py specs/features/SPEC-009`, se aplicável à abertura (protocolo do BL-044)

---

## 13. Perguntas a Andraus (linguagem de trader)

1. **P-1 (peso do cofre).** *Recomendação: tratar a guarda e a volta do estado como peça **crítica** (CRITICAL), com testes de ataque (queda no meio da gravação, arquivo corrompido, dois gravando ao mesmo tempo).* Se o cofre devolver um estado errado, o Manager despacha errado sem saber. O ROADMAP diz "crítica, profundidade até D7", mas a regra fixa do projeto diz que crítica vai até D8 (testes de ataque) — os dois textos não batem. **Confirma crítica com testes de ataque (D8)?**
   > *Nota técnica:* CF-1; `AGENTS.md` §4 × ROADMAP §7; alternativa HIGH D0–D7.
2. **P-2 (dividir em duas).** *Recomendação: separar em **duas** Specs — "Guarda e Recuperação" (SPEC-009, agora) e "Continuidade entre Candles e Contexto Ativo" (número novo, candidato SPEC-051, peso alto/HIGH), que abre **depois** da Spec de Tempo.* Numa só, o plano passa do tamanho máximo revisável. O cofre muda por motivos de engenharia (fotografia, integridade, arquivo); "qual candle conta e o que o analista enxerga agora" muda por motivos de trading (tempos gráficos, barra fechada). **Aceita a divisão, o número SPEC-051 e a ordem?**
   > *Nota técnica:* §3; RULE-ECC-07 (única ≈2.223 > 2.000); alternativas única, sem continuidade (C01) e três peças.
3. **P-3 (tamanho da SPEC-009).** *Recomendação: manter "Guarda e Recuperação" como **um documento só**.* A conta dá cerca de **1.813 linhas** (faixa 1.045–1.727): abaixo do alerta de 1.900, mas acima de 1.600, e por isso a regra pede sua confirmação. **Aviso:** se a experiência vier para cá (P-9), a conta passa de 2.000 e seria preciso dividir de novo. **Confirma um documento só?**
   > *Nota técnica:* RULE-ECC-07 (alerta 1.900, teto 2.000, >1.600 confirma; dividir depois de o Plan começar = nova abertura).
4. **P-4 (G-001 — o "formato do caderno" de cada agente) — DECISÃO NECESSÁRIA.** Cada analista vai precisar lembrar coisas de um ciclo para o outro, mas os analistas ainda não foram especificados. *Recomendação: **Opção A** — a SPEC-009 define a **capa comum** de toda anotação (quem anotou, quando valia, quando foi gravado, versão do formato, selo de integridade, referências) e as regras de gravar/ler/voltar; **o miolo** de cada caderno é escrito na Spec de cada agente.* B = escrever agora o caderno inteiro de cada agente (inventaria o que não sabemos); C = deixar tudo em aberto até a SPEC-010 (a SPEC-008 já precisa do cofre). G-001 só fecha, quanto à capa, quando você homologar o Plan. **Qual opção?**
   > *Nota técnica:* §10; research §6 L-1/CF-2; G-001 segue ABERTA até lá.
5. **P-5 (G-001 — onde fisicamente fica o cofre).** *Recomendação: **decidir o banco só na construção (BUILD)**, junto da revisão que você já marcou para o KG; anotar o PostgreSQL só-inserção que você escolheu para o KG como candidato natural, sem fixar.* B = fixar agora o mesmo banco do KG; C = um banco especial de eventos (o que pesquisei tem licença fechada). **Decidir no BUILD (recomendado), fixar agora, ou outra?**
   > *Nota técnica:* ROADMAP §22; DHR-H001-001 D5 e §4; research §4 (REPO-kurrentdb NÃO ELEGÍVEL).
6. **P-6 (M-001 — "estados" dos papéis que não são hipótese no quadro) — DECISÃO NECESSÁRIA.** *Recomendação: **Opção A** — a SPEC-009 não mexe nisso; o estado do ciclo, do alarme e de cada agente fica no cofre, **fora** do quadro (como você já decidiu para o ciclo); a lista de estados desses papéis fica para quem precisar primeiro (provavelmente a Spec da Missão, SPEC-015) ou para uma errata da SPEC-004 quando você mandar.* B = a SPEC-009 escreve essa lista (estoura o tamanho e invade a SPEC-004); C = errata da SPEC-004 agora. **Qual opção?**
   > *Nota técnica:* SPEC-004 RULE-CBP-009; SPEC-008 D6 item 5; M-001 segue ABERTA.
7. **P-7 ("compactar" = tirar fotografia, nunca resumir com IA).** *Recomendação: no cofre, "compactar" é só **tirar uma fotografia exata** do estado (que pode ser refeita a partir do caderno) e começar um caderno novo a partir dela, guardando o velho no arquivo; **resumo escrito por modelo de IA nunca vira estado** — se um dia precisar resumir para caber na cabeça do modelo, isso é da SPEC-043 (janela de contexto).* Resumo de IA perde detalhe que só se mostra importante depois. **Confirma?**
   > *Nota técnica:* research §3.3/§3.7; SRC-ANTH-CTX-01; SRC-KAFKA-COMPACT-01 (rejeitado); INV-07.
8. **P-8 (o que acontece ao voltar de uma queda).** *Recomendação: o SOT volta do **último ponto gravado e conferido**; o que estava a meio caminho é refeito com a **mesma etiqueta** (sem duplicar despacho nem alarme); alarme que venceu durante a queda fica **vencido** (nunca dispara atrasado — regra da Spec de Tempo); se o caderno de um ciclo estiver danificado, **aquele ciclo não é retomado**: fica "indeterminado", registrado, e você é avisado — nada é reconstruído por palpite.* **Confirma?**
   > *Nota técnica:* S5/S7; RULE-MDC-010 (b)(e); requisito T-6 da SPEC-008 à Spec de Tempo; RULE-MET-01.
9. **P-9 (memória de experiência — "o que aconteceu nas operações passadas").** Três Specs homologadas apontam a experiência para "SPEC-009/017". *Recomendação: a **experiência** (episódios, independência entre experiências, quanto vale uma experiência antiga) fica com a **SPEC-017** (memória de padrões) e o aprendizado com a SPEC-018; a SPEC-009 só **guarda** esses registros se a SPEC-017 pedir, com as mesmas regras do cofre. Sem errata: a ata registra essa leitura.* Trazer a experiência para cá estoura o tamanho (P-3). **Confirma?**
   > *Nota técnica:* research §0 (k), §6 CF-4, §8.3 G3; COL-EXP-05; K-001 segue ABERTA.

**Confirmações (na homologação):**
- **CONF-1 — quem faz o quê com a "memória".** *Recomendação:* quadro = SPEC-004 (inclusive guardar e refazer o próprio quadro); memória permanente = SPEC-006; avisos = SPEC-005; o **conteúdo** do caderno do ciclo = SPEC-008; relógio, Killzone e alarme = Spec de Tempo; janela do modelo = SPEC-043; pacote de evidência = SPEC-048; experiência = SPEC-017/018; **guardar e devolver** o que não tem dono = SPEC-009. **Confirma?** *(§2.3/§2.4; research §6 CF-3)*
- **CONF-2 — o cofre não é canal de conversa.** Cada agente só grava no próprio caderno; conversar com outro agente continua sendo **só pelo quadro**. **Confirma?** *(S10; RULE-BB-001)*
- **CONF-3 — o cofre não olha o relógio.** Todo horário anotado vem do serviço de tempo e fica registrado; assim, rever o passado dá sempre o mesmo resultado. **Confirma?** *(S7; mesma linha de RULE-MDC-010 (c))*
- **CONF-4 — nada se apaga.** "Vencer" é perder a validade (fica no histórico); "arquivar" é mudar de gaveta depois de conferir o selo; **não há limpeza física**. **Confirma?** *(S8/S9; INV-07; RULE-CBP-010)*
- **CONF-5 — backlog.** BL-003 entra **em parte** (estado por agente e guarda do estado operacional; o banco físico fica para o BUILD); BL-011 entra **como consulta** (regras de retenção/arquivo/integridade, sem o modelo de experiência). Os dois continuam `ATIVADO` no painel. **Confirma?** *(§9)*

> Nenhuma decisão aberta é fechada (CONS-01): G-001, M-001, J-001, K-001, C-001, N-001, SPEC-015-SCOPE, SPEC-045-RUNTIME-001, ECC-03-001, WF-D03 e D-PCC-4 seguem abertas. P-4/P-5/P-6 apresentam opções; a escolha é só de Andraus.

---

## 14. Próximo passo
`research.md` + `sources/` + esta Proposta seguem para **parecer do Revisor** sobre o processo do Dossiê (RULE-ECC-02/04/05/06/07; não incidência de CC-12; disposições do backlog; conflitos registrados; varredura de re-apontamento) e, depois, **homologação de Andraus** (P-1..P-9, CONF-1..CONF-5, fronteira, divisão e Classe orientativa) — **antes** de qualquer `plan.md`/`checks.md`.

---

## 15. Autopré-check (PEP-001 §7) — resumo

- [x] ROADMAP lido (estado, decisões abertas/fechadas, §7 SPEC-008/009, §22, §23 passo 1-bis, §26); slot **indicativo, não aberto**; abertura ordenada por Andraus (2026-12-18).
- [x] atomic-spec lido (§10.6 Classe, §12 decisões, §13 invariantes, §15 Dossiê/verbatim/multi-lente/repositórios/dimensionamento).
- [x] Dossiê presente e completo — RULE-ECC-02 (questões, fontes classificadas `[EXTERNO]`, adotar/adaptar/rejeitar/informativo com porquê, lacunas e conflitos, escopo/quantidade, re-apontamento).
- [x] Captura verbatim por fonte carregada (11 SRC) — RULE-ECC-04; citações do Dossiê copiadas das capturas.
- [x] "Pesquisa em repositórios" com régua Equilibrada (4 elegíveis, 1 não elegível; nenhum escolhido como motor) — RULE-ECC-06.
- [x] Multi-Lente (RULE-ECC-05): Arquitetura + plataforma/candle (escolas não pertinentes, declarado) + WORKFLOW por ID, sem divergência.
- [x] Estimativa de tamanho com derivação; Spec única acima do teto ⇒ divisão proposta antes do Plan — RULE-ECC-07.
- [x] Classe orientativa (D + C; zero H/P); pisos E1/E2/E3; fail-closed nos E3.
- [x] Nenhum invariante violado (INV-01/02/04/05/06/07/09/10; Conviction Vector intocado; SOT não executa).
- [x] CONS-01: G-001 e M-001 apresentadas como `[DECISÃO NECESSÁRIA]` com opções e recomendação; nenhuma aberta usada como fechada.
- [x] Backlog: BL-003 e BL-011 vinculados com disposição proposta; nada promovido; Estado inalterado.
- [x] Varredura exaustiva de `SPEC-009` em Specs baselined (89 linhas); nenhuma errata necessária; regra de busca proposta.
- [x] Nada editado fora de `specs/features/SPEC-009/`; nenhum Plan/checks escrito; nenhum ID normativo criado (SPEC-051 é só número **candidato**).
- [ ] Gates do Orquestrador (`loop_ledger --retro-check SPEC-008`, `backlog_triggers --abertura`, `check_repo_research`, `build_map`, `check_refs`, `check_doc_sync`) — pendentes (sem Bash).
- [x] "VERIFY" não apresentado como CONFORME nem homologação.

**Pronto para revisão.**
