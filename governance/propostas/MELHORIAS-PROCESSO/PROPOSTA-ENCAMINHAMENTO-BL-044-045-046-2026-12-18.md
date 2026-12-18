# Proposta de encaminhamento — BL-044, BL-045 e BL-046 (gatilho `spec:SPEC-008 em redação` disparado) — 2026-12-18

> **PROPOSTA, NÃO NORMATIVA.** Redigida por pedido de Andraus (AskUserQuestion 2026-12-18: "Redigir proposta de encaminhamento"). **Nada é aplicado:** `backlog/RMR-001_Painel_Backlog.md` não é editado; promover a `ATIVADO`, absorver ou descartar é só de Andraus (RMR-001 §5; `backlog_triggers.py` lista os três como "disparados sem registro"). Não fecha decisão aberta (CONS-01).

## 1. Medição feita agora (backtest dos detectores novos no Plan da SPEC-008) `[FATO]`
Os detectores da `DHR-RETRO-004` foram rodados sobre quatro versões do Plan (`git show` de cada commit; saída em arquivo temporário, não versionada):

| Versão do Plan | Linhas | `fsm_check` (i)/(ii) | `cenario_precondicao` (a)(c) | Médias que o Revisor achou |
|---|---|---|---|---|
| v1.0 (`55d0989`, R1) | 1.626 | **1:** ADV-MDC-06 cita linha `F08` que não existe (a tabela tem `F08a/F08b`) | **1:** T18 usa `H7` não declarada na Fixture | **5** (M-01..M-05: C10 ×2, C02, C04, C05) |
| v1.0 após classe M (`5c172dc`) | 1.626 | igual | igual | — |
| v1.1 (`366af09`, R2) | 1.829 | 0 | 1 (`H7`) | 2 (R2-M-01, R2-M-02: C10) |
| v1.2 (`f93c1af`, R3) | 1.883 | 0 | 1 (`H7`) | 0 |

**Leitura honesta:** (a) **nenhuma** das 5 Médias do R1 nem das 2 do R2 foi apontada pelos detectores — a categoria C10 que motivou o `fsm_check` aparece, nas Médias reais, como **semântica** (falta de linha para um evento de outra FSM; falha sem estado), e o detector só confere texto contra a tabela; (b) o que ele achou no R1 é Menor/real (ADV-06 → `F08`), e `H7` ficou **do R1 ao R3 sem que o Revisor a apontasse** (candidato a Menor genuíno que ninguém tratou); (c) 0 falsos alarmes nas versões v1.1/v1.2 do `fsm_check`. Logo, o critério do BL-044 ("pré-gate+linter acusar ≥ 1 **Média** real antes do Revisor com ≤ 2 falsos alarmes por rodada") **não foi atendido na SPEC-008** (0/5 Médias no R1); o detector tem utilidade de Menores.

## 2. Encaminhamento proposto por item
| Item | Estado hoje | O que P13–P18 e a medição acima já deram | Proposta (Andraus decide) |
|---|---|---|---|
| **BL-044** medição no próximo Plan | `Em espera`; gatilho disparou (SPEC-008 em redação) | Medição parcial feita **na SPEC-008**: tokens por rodada (`TOKENS:`; `DHR-TELEMETRIA-002`), experimento P10 (parada em 0 Média; encerrado), hash do delta; pré-gate rodou; recall dos detectores = 0/5 Médias (§1) | **Promover a `ATIVADO` com disposição "medido na SPEC-008; critério de Média não atendido; manter medição na SPEC-009"**, ou **Absorvido** só com o veredito de Andraus sobre o critério. Recomendado: `ATIVADO` + medir de novo no Plan da próxima Spec (SPEC-009) com `fsm_check`/`cenario_precondicao`/`ancora_hash` ligados desde a R1 |
| **BL-045** autopré-check legível por máquina (P-B, C-4, C-1a/b; C-2 a reformular) | `Em espera`, "REFERÊNCIA até a medição do BL-044" | `fsm_check` (C10), `cenario_precondicao` (C03) e `fato_locais --blocos` (C01) cobrem **parte** do que C-1a/C-4 pretendiam; o catálogo de 31 itens e o linter continuam só como proposta | **Manter `Em espera`** até a medição na SPEC-009; sem mover nada para `scripts/` nem selar (exige ata e `MECANISMOS.json`) |
| **BL-046** A9-completo (checklist D/H por ID; reescreve ~290 linhas de `especificador.md`/`revisor.md` reservados) | `Em espera` | Nada aplicado; P18 deixou "checklist D/H legível por máquina" pendente por depender deste item | **Manter `Em espera`**: só após a medição do BL-044 e por ordem de Andraus; custo alto e ganho em tokens **não medido** |

## 3. Riscos e limites `[FATO]`
- A amostra é **um** Plan (SPEC-008); com N=1 qualquer critério é fraco. A SPEC-009 dá o segundo ponto.
- O backtest usa o texto de cada commit como entrada; não reproduz o que o Revisor fez nem mede custo em tokens do detector (desprezível: segundos).
- Promover o BL-044 a `ATIVADO` obriga o próximo gate a tratá-lo (RMR-001 §4); a proposta acima já traz a disposição.

## 4. Pergunta a Andraus (uma)
Promover o BL-044 a `ATIVADO` com a disposição acima, mantendo BL-045 e BL-046 em espera? (recomendado), ou manter os três em espera até a SPEC-009, ou outra via.
