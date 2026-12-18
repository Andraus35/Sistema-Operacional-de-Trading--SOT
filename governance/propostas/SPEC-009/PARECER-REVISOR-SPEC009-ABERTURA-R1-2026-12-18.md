# Parecer do Revisor SOT — R1 (integral) — proposta de abertura da SPEC-009 (+ Dossiê)

> **Transcrição pelo Orquestrador** do relatório do Revisor (somente leitura; subagente `a99439a684d46203b`, 2026-12-18), preservando veredicto, achados e os blocos `ACHADOS-ESTRUTURADOS` e `FICHA-M`. Não é homologação.

- **Objeto:** `specs/features/SPEC-009/ABERTURA.md` (commit `4f4def7`, sha256 `beb3b64004ce2ddd7236bf0ca59828a29199fd170cad8cf7b10a6564b2368d75`), `research.md` e `sources/` (11 SRC, 5 REPO, `_LIMITACAO-WEB.txt`). CRITICAL D0–D8 (SPEC-009) e HIGH D0–D7 (SPEC-051 candidata). **Modo:** integral, R1. **TOKENS:** INDETERMINADO. Gate NÃO VERIFICADO (não se aplica a abertura) ⇒ teto CONFORME condicional.
- **Veredicto: NÃO CONFORME** — 4 Médias, 0 Críticas, 7 Menores (2 mecânicos na FICHA-M). Volta ao Especificador; na R2 a revisão por delta é cabível.
- **Passo 0:** ROADMAP (slot l.206–209 "CRITICAL · D0–D7"; l.525 "Indicativo — não aberta") e atomic-spec (RULE-ECC-07/05, G-001 §12) conferem; o conflito D0–D7 × D0–D8 (AGENTS.md §4) foi declarado e levado a Andraus (P-1), nada elevado em silêncio.
- **Passo 4-bis (Dossiê):** RULE-ECC-02 PASS com ressalvas (M03, M04); RULE-ECC-04 PASS (todas as citações do research §3.1–§3.9 conferidas por string contra as 11 capturas SRC); RULE-ECC-06 PASS (4 repositórios elegíveis — langgraph, temporal, letta, kafka; KurrentDB inelegível por licença, descartado; nenhum adotado como motor); validade 2026-12-18 + 90 dias = 2027-03-18 confere; `_LIMITACAO-WEB.txt` honesto. Risco residual: fonte fabricada/mal citada não é detectável sem web.
- **Re-apontamento (89 linhas citando SPEC-009):** contagem bate (SPEC-004=21, 005=8, 006=13, 007=19, 008=24, 048=4; 19 arquivos); amostra em SPEC-005/007/048 sem ligação a "continuidade entre candles"/"contexto ativo"; "nenhuma errata, nenhum re-apontamento" é sustentável.
- **Backlog:** BL-003/BL-011 `ATIVADO` com gatilho `spec:SPEC-009 em redação`; "REFERÊNCIA" é disposição válida; estado no painel declarado inalterado (git não auditado).
- **Passo 2/3:** invariantes PASS (nada cruza SOT→execução; custo fora do Conviction Vector; nada apagado; ICT sem caminho de criar hipótese; 8D e J-001 não tocadas); CC-02 literais; CC-08 com defeito (M01); CC-12 "não incide" fundamentado. **CONS-01:** G-001 e M-001 como DECISÃO NECESSÁRIA, nenhuma fechada. SPEC-051 livre (só candidata).
- **Dimensionamento (RULE-ECC-07):** contas refeitas e conferem (2.223 / 1.813 / 1.237 / 1.269 / 2.001; faixas 1.520–2.512, 1.045–1.727, 475–785); método igual ao da abertura da SPEC-008 (previu 1.895, mediu 1.885); P-3 correta (acima de 1.600 exige confirmação).
- **Lente 3 (WORKFLOW):** PASS (IDs existem; nenhuma WF-Dxx fechada).
- **Risco residual:** git não conferido; veracidade das páginas não atestada.

## Achados
- **R1-M01 [Média, C04]:** H-001 estendida além do escopo — `DHR-H001-001` D1 (bitemporal; físico do KG) listada como INHERITS (§6 CC-08) e como "decisão que entra" (§7); a D1 decide só o mecanismo físico do KG. Dono do motor do log do quadro atribuído de 3 formas (RULE-CBP-011 → H-001/SPEC-006; DHR-H001-001 §4 → G-001/SPEC-004; research L-2 → P-5), CF-2 não cita a RULE-CBP-011. **Ação:** bitemporal vira `[PROPOSTA]` por analogia fora de INHERITS; declarar que a P-5 não decide nem absorve o motor do log do quadro; registrar a tripla atribuição como conflito para Andraus.
- **R1-M02 [Média, C04]:** a errata pendente da SPEC-008 (§2.1-bis) acrescenta exceção à RULE-MDC-010 (b) (`MARK_CONSUMED` de ENC/F16 com recusa gravada não é reemitido); a abertura reafirma a (b) sem condição em S7, R-4 e P-8 e pede confirmação a Andraus. **Ação:** registrar que a errata toca a (b), sem tratá-la como vigente; redigir P-8 e S7 deixando a semântica da reemissão com o portador (SPEC-008 homologada + qualquer errata que Andraus homologar).
- **R1-M03 [Média, C08]:** lente 2 ("plataforma/candle") não cobre a SPEC-051, cujo escopo (o que o estado de agentes analíticos leva de um candle ao outro) é específico de escola (RULE-ECC-05). **Ação:** condicionar o reuso do Dossiê a pesquisa complementar da lente 2 (Elliott/SMC/ICT) ou declarar que a SPEC-051 exige lente 2 própria.
- **R1-M04 [Média, C01]:** motivo do BL-011 incoerente: disposição `REFERÊNCIA` × S9 usa a MC-EXP-001 como "Fonte de requisitos"; cita o §7.6 (Working Memory), que a COL-EXP-04 (CONFLICT-MAP) manda para a SPEC-004; §23 baseia retenção em "valor"/"custo" contra o "só validade, não valor" da própria abertura. **Ação:** escolher PARCIAL (listando o que entra) ou REFERÊNCIA (só consultada) e tirar o §7.6 do motivo.
- **R1-m01 [C07, M]:** remissões trocadas no research (§0(e) S10→S11; L-4 S10→S7; CF-6 P-8→S8/CONF-4).
- **R1-m02 [C07, M]:** COL-EXP-01/02 transcritas de forma imprecisa (abertura §9 e research CF-7).
- **R1-m03 [C02]:** "L-4" com dois sentidos (fonte do instante de retomada × emissor do fechamento de candle) → lacuna própria.
- **R1-m04 [C07]:** `[FATO]` dado a seção que no original é `[INFERÊNCIA]` (SPEC-008 plan "Requisitos a outras Specs"; âncora normativa RULE-MDC-010 (e)); duas analogias sem `[INFERÊNCIA]` (CEM-001 "Declaração de Versão" l.892; WF-P01 para "isolamento").
- **R1-m05 [C05]:** expiração em E1 × gravação em E2 pelo mesmo estado; justificar ou alinhar.
- **R1-m06 [C99, sistêmico]:** "alertas de segurança" INDETERMINADO registrado como 0 (precedente SPEC-004→008); não bloqueia; sugerido proposta em `MELHORIAS-PROCESSO/`.
- **R1-m07 [C06]:** estimativa central fora da faixa declarada (SPEC-009 1.813 > 1.727; SPEC-051 1.237 > 785); P-3 deve dizer que o gatilho de 1.600 depende do método.

## Condições para a nova revisão (Anexo A)
R1-M01: D1 fora de INHERITS; bitemporal `[PROPOSTA]`; conflito RULE-CBP-011 × DHR-H001-001 §4 × L-2 registrado e não absorvido pela P-5. R1-M02: abertura registra que a errata toca a (b); P-8, S7 e R-4 sem afirmação incondicional. R1-M03: cláusula sobre a lente 2 da SPEC-051. R1-M04: disposição do BL-011 coerente com S9 e COL-EXP; §7.6 fora.

<!-- ACHADOS-ESTRUTURADOS
R1-M01|MEDIA|C04|Decisão fechada de escopo KG (DHR-H001-001 D1) listada como herança e "decisão que entra"; dono do motor do log do quadro atribuído de 3 formas sem conflito registrado|Herança só de obrigação cujo escopo textual inclui a Spec; analogia com precedente vai como [PROPOSTA]; grep do ID do item em todos os baselines antes de declarar dono
R1-M02|MEDIA|C04|Abertura deixou de ler errata pendente conhecida que toca a regra reafirmada a Andraus|Na abertura, conferir por grep se propostas pendentes do montante tocam as RULEs citadas; registrar sem tratar como vigente
R1-M03|MEDIA|C08|Reuso do Dossiê para peça dividida sem verificar se a lente 2 cobre o escopo dela|Ao propor divisão com Dossiê compartilhado, conferir RULE-ECC-05 por peça
R1-M04|MEDIA|C01|Motivo da disposição de BL cita seção relocada por COL e critério (valor) excluído pelo próprio escopo|Conferir cada seção citada no motivo contra o CONFLICT-MAP e as exclusões do escopo
R1-m01|MENOR|C07|Remissões S-n/P-n desalinhadas após renumeração da ABERTURA|Varredura de remissões cruzadas research↔ABERTURA após renumerar
R1-m02|MENOR|C07|Transcrição resumida de tratamento COL-EXP|Transcrever a coluna de tratamento do CONFLICT-MAP literalmente
R1-m03|MENOR|C02|ID L-4 usado com dois sentidos em dois arquivos|Tabela única de IDs de lacuna; grep do ID antes de citar
R1-m04|MENOR|C07|[FATO] dado a texto [INFERÊNCIA]; analogias sem etiqueta|Herdar a etiqueta epistêmica da fonte; analogia = [INFERÊNCIA]
R1-m05|MENOR|C05|Piso de enforcement com justificativa não aplicada a efeito irmão|Justificativa de piso por efeito, cruzada entre efeitos sobre o mesmo estado
R1-m06|MENOR|C99|INDETERMINADO registrado como 0 na régua de repositórios (precedente)|Proposta de processo: campo INDETERMINADO explícito na régua ECC-06
R1-m07|MENOR|C06|Estimativa central fora da faixa declarada sem explicação|Declarar a divergência entre métodos quando o central sai da faixa
-->

<!-- FICHA-M {"achados":[
{"id":"R1-m01a","sev":"MENOR","arquivo":"specs/features/SPEC-009/research.md","antigo":"**Obrigação de interface a satisfazer** (ABERTURA §2 S10)","novo":"**Obrigação de interface a satisfazer** (ABERTURA §2 S11)","condicao":"ABERTURA §2.1 S11 = 'Serviço às consumidoras'; S10 = isolamento"},
{"id":"R1-m01b","sev":"MENOR","arquivo":"specs/features/SPEC-009/research.md","antigo":"Requisito `[PROPOSTA]` à Spec de Tempo (ABERTURA §2 S10)","novo":"Requisito `[PROPOSTA]` à Spec de Tempo (ABERTURA §2 S7)","condicao":"ABERTURA S7 trata o instante de retomada vindo do serviço de tempo"},
{"id":"R1-m01c","sev":"MENOR","arquivo":"specs/features/SPEC-009/research.md","antigo":"nunca apagamento (ABERTURA P-8)","novo":"nunca apagamento (ABERTURA S8; CONF-4)","condicao":"Expiração não destrutiva está em ABERTURA S8 e CONF-4; P-8 trata retomada"},
{"id":"R1-m02a","sev":"MENOR","arquivo":"specs/features/SPEC-009/ABERTURA.md","antigo":"COL-EXP-01 (status → REJEITAR), COL-EXP-02 (G-gates → REJEITAR)","novo":"COL-EXP-01 (status: REJEITAR efeito → PROPOSTA), COL-EXP-02 (G-gates: REJEITAR global → gate LOCAL)","condicao":"CONFLICT-MAP l.143-144, coluna de tratamento literal"},
{"id":"R1-m02b","sev":"MENOR","arquivo":"specs/features/SPEC-009/research.md","antigo":"status REJEITADO, G-gates REJEITADOS,","novo":"status REJEITADO (efeito → PROPOSTA), G-gates REJEITADOS como globais (→ gate LOCAL),","condicao":"CONFLICT-MAP l.143-144, coluna de tratamento literal"}
]} -->

## Adendo do Orquestrador — guarda G1 pós-Revisor (DHR-AUDITOR-EXTERNO-018), 2026-12-18
O relatório do Revisor declara ter aberto nesta sessão `ROADMAP.md` (l.36, 206–209, 525), `atomic-spec.md` (l.377, 453, 455), `backlog/RMR-001_Painel_Backlog.md` (l.64, 110), `CONFLICT-MAP` (l.143–147) e os planos/atas citados. O Orquestrador **não reabriu** esses arquivos nesta rodada para reconferir as linhas; as verificações de processo que ele mesmo rodou foram só as Classe D (`check_repo_research`, `check_doc_sync`, `backlog_triggers --abertura SPEC-009`, `loop_ledger --retro-check SPEC-008`). Sem contradição conhecida.

### Adendo G1 (complemento) — `governance/RULES.md`
Aberto agora por Grep: existem `RULE-ECC-01` (l.435), `RULE-ECC-02` (l.451), `RULE-ECC-03` RESERVADA (l.463), `RULE-ECC-04` (l.467), `RULE-ECC-05` (l.480), `RULE-ECC-06` (l.499) e `RULE-ECC-07` (l.518), além de `RULE-SEM-01..03` (l.687–689) e `RULE-HV-01..04` (l.412–427) — as regras que o parecer invoca existem com a numeração citada. O texto de cada uma não foi relido inteiro pelo Orquestrador; sem contradição com o parecer.
