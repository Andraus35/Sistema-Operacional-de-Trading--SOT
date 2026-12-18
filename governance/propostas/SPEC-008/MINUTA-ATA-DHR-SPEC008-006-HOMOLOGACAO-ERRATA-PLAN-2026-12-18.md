# MINUTA — Ata de Homologação — Errata aditiva v1.3 ao Plan da SPEC-008 (4 condições da DHR-SPEC008-005 §3)

> **MINUTA, NÃO É ATA. Não vigora, não homologa, não fecha decisão aberta (CONS-01).** Preparada pelo Orquestrador a pedido de Andraus (AskUserQuestion 2026-12-18: "Minuta de homologação da errata"). Só vira ata em `governance/` — com o número de DHR que ele definir (a sequência livre mais próxima é `DHR-SPEC008-006`; **não** foi criado arquivo com esse nome) — com a ordem expressa dele (AGENTS.md §10). Campos `‹…›` são dele. **Por que ata completa:** a homologação toca `ROADMAP.md` e `CATALOGO-OFICIAL.md` e muda o estado de um Plan baseline (MODELO-ATA-OPERACIONAL-CURTA, "Não vale").

---

# Ata de Homologação — Errata aditiva v1.3 ao Plan da SPEC-008

| Campo | Valor |
|---|---|
| De | Andraus — Decisor Final / Consensus Authority (registro pelo Orquestrador) |
| Para | Especificador SOT / Revisor SOT / Controlador |
| Ref | Baseline: `DHR-SPEC008-005` (Plan v1.2; condições §3). Artefato: `governance/propostas/SPEC-008/ERRATA-PLAN-SPEC008-4-CONDICOES-PROPOSTA-2026-11-27.md` (proposta; ao homologar vira `specs/features/SPEC-008/errata-v1.3.md`). Pareceres do Revisor na mesma pasta: R1 (CONFORME condicional, 7 Menores), R2 (NÃO CONFORME, 1 Média — ordem de gravação da abertura), R3 (**CONFORME**, 3 Menores; R3-m02 aplicado por ficha M; R3-m01 e R3-m03 corrigidos depois do R3 pelo Especificador e conferidos por diff pelo Orquestrador, **sem nova rodada do Revisor**) |
| Data | ‹data da homologação› |
| Status | **‹HOMOLOGADA — ERRATA v1.3, Minor, aditiva›** — ‹decisão de Andraus; assinatura = decisão registrada e citada nesta ata (AGENTS.md §10)› |
| Compatibilidade | **Minor — decidida por Andraus em 2026-11-27 (E-1)**: Plan v1.2 → v1.3, porque T24 (cenário) e ADV-12 (d) são obrigações verificáveis novas (CR-001 l.437–451; Patch não cabe, l.439). Aditiva: o texto do `plan.md`/`checks.md` baselined não é editado (forma à parte, E-2) |
| RPSA-escopo | nao |
| RPSA-sync | fonte-unica |
| RPSA-motivo | Homologação de errata de Spec: não altera texto de agente nem método. |

## 1. Decisões de Andraus `[FATO]` (AskUserQuestion, 2026-11-27, registradas pelo Orquestrador)
| # | Ponto | Decisão |
|---|---|---|
| O-1 | Ordem | "Prossiga" → errata das 4 condições (próxima frente escolhida em 2026-11-17) |
| E-1 | Versão | **Menor (v1.2 → v1.3)** |
| E-2 | Forma | **Arquivo à parte + ponteiro** de uma linha no Status do `plan.md` (precedente `DHR-SPEC006-005`) |
| E-3 | Destinatário do `notice` | **Só Andraus**; a Fase 0 fica como remissão à SPEC-015 |
| E-4 | `STOP` no enum | **Retirado**: `notice.kind` ∈ {LIMIT, COST, RUPTURE} |
| E-5 | R3-m04 (falha do `MARK_CONSUMED` depois de F16) | **Desfecho aceito + cenário T24** (sem estado nem seta nova em WF-F02) |
| E-6 | R2-M1 (ordem de gravação da abertura) | **Seguir o plano homologado**: a errata não declara ordem nova; a falha parcial da 2ª conferência da F01 fica como **lacuna residual `[DECISÃO NECESSÁRIA]`** (§3.0-bis), para errata futura ou construção |
| E-7 | R3-m01 | **Reescrever como risco** (derivado da INV-MDC-01), não como obrigação |
| E-8 | PR da errata | Mesclado na `main` como **proposta** (`#199`, `a66e0bf`) |
Nesta ata, Andraus decide: ‹**D1** — Homologar a errata v1.3 (sim / não / adiar)›.

## 2. Efeitos a aplicar pelo Orquestrador — só depois da homologação
1. **Mover** a proposta para `specs/features/SPEC-008/errata-v1.3.md` (`git mv`; o texto não muda; Status do arquivo passa de PROPOSTA a ‹HOMOLOGADA›, com `[antes]`).
2. **`specs/features/SPEC-008/plan.md`:** **uma linha** no Status — "Errata v1.3 aditiva: `errata-v1.3` (DHR-‹nº›); lê-se o Plan sob ela" (editorial; nenhuma regra/BASpec/EARS/EC/T/ADV/contagem alterada; a contagem de 23 cenários do Plan baselined **não** muda, T24 vive só na errata). `plan.md` sha256 antes: `21a52c6b015cbcb875521f6ff5a23eb0745252379f407a5e3fcf92d28dc73df8`; depois: ‹a conferir›. `checks.md` e `HISTORICO.md` não são editados (sha256 `ed7fbd66…` e `99eb2d86…`).
3. **`ROADMAP.md`:** (a) título da seção SPEC-008 (`### SPEC-008 …`): acrescentar a errata v1.3 ao marcador de baseline; (b) linha "Decisões FECHADAS": registro desta ata; (c) tabela §25: linha SPEC-008. **"Próximo trabalho autorizado" não muda.**
4. **`governance/CATALOGO-OFICIAL.md`:** registro desta ata.
5. **RPSA:** `python scripts/check_rpsa.py --register DHR-‹nº› --scope nao --sync fonte-unica --motivo "…" --write`.
6. **Handoff do ramo** reescrito (ID novo; anterior arquivado — INV-07) e checagens: `check_refs` ERRO=0, `check_coesao`, `check_rpsa`, `check_handoff`, `build_map --check`, suíte.

## 3. O que esta homologação NÃO afirma `[FATO]`
- O Revisor não executou o gate dentro da sessão (inerte em nuvem; não se aplica a errata). `plan.md` baselined passou `PASSOU_D` no gate do harness.
- **Edições sem nova revisão:** R3-m01 (frase da "leitura híbrida" reescrita como risco) e R3-m03 (linha "Rodada" do cabeçalho) entraram **depois** do parecer R3, por escolha expressa de Andraus ("Reescrever como risco"); o Orquestrador conferiu o diff, o Revisor não leu as duas linhas.
- **Lacuna residual §3.0-bis:** a falha parcial da 2ª conferência da F01 **não** é resolvida: duas leituras (L1: F01 não aplicada, F29; L2: abertura gravada, F37 a partir de AGUARDANDO) seguem em aberto; `fsm_row`, `from_state`, entrada de abertura e `cycle_closed` constam como **não verificados** em ADV-12 (d). Depende de errata futura ou de TK-02/TK-08.
- Guardas G1 pós-Revisor: `atomic-spec.md` e `RMR-001` não foram lidos inteiros pelo Orquestrador (Grep parcial; adendos nos pareceres R1–R3).
- Não cria regra com ID novo, estado, seta, código nem agente; não edita `WORKFLOW.md`, `AGENTS.md`, `canon/` nem outra Spec baselined; não abre BUILD (fase spec-first).
- O chat de Andraus não está no repositório (consta daqui).

## 4. Permanecem ABERTAS (CONS-01)
J-001 · G-001 · K-001 · C-001 · M-001 · N-001 · SPEC-015-SCOPE · SPEC-045-RUNTIME-001 · ECC-03-001 · WF-D03 · D-PCC-4 · DN-1 (rótulo final de WF-F02) · dono da montagem do Signal Package. **Nenhuma decisão aberta é fechada por esta ata.**

## 5. Registro (a marcar na homologação)
- [ ] Ata · [ ] errata movida para `specs/features/SPEC-008/` · [ ] ponteiro no Status do `plan.md` · [ ] ROADMAP · [ ] CATALOGO · [ ] RPSA · [ ] handoff do ramo · [ ] merge do PR (CI verde; arquivo selado não é tocado) · [ ] retrospectiva da SPEC-008 já `FEITA` (`DHR-AVALIACAO-002`)

---

**Andraus** — *‹decisões dadas por AskUserQuestion, ‹data›; registro pelo Orquestrador.›*
