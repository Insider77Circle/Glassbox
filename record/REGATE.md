# CYCLE 2 RE-GATE — from scratch, five-class novelty standard

**Date:** 2026-12-04 · **Gate:** the scoring gate — weights novelty .30 / coherence .20 / feasibility .20 / redundancy-safety .15 / evidence .15; pass = weighted ≥ 0.65 AND novelty ≥ 0.60 AND redundancy-safety ≥ 0.60. **No scores carried forward** (GPT Change 6). Every novelty claim below is labelled: exact collision / functional overlap / domain transfer / novel composition / demonstrated performance.

**Cycle 2 evidence base:** VERIFY-GPT-LEADS.md (5/6 GPT leads verified in substance; 2 GPT bibliographic errors corrected), SWEEP-KEYSMITH-DOMAINS.md, SWEEP-GLASSBOX-DOMAINS.md.

---

## KEYSMITH-revised — HELD (0.636; novelty floor met, weighted bar missed)

*Question: can diagnosis-driven, adaptive experiment selection outperform existing automated DL-SCA optimisation at matched physical measurement and compute budgets?*

| Dimension | Score | Basis |
|---|---|---|
| Novelty | **0.60** | Mechanism: **domain transfer** (Thompson 1933; Lindley EIG; knowledge gradient 2011; BALD 2011; FABOLAS 2017 is a near-collision for the governor). Composition: **novel** (diagnosis layer that changes the acquisition problem, bias cross-examination inside the loop, two-budget learn–confirm accounting). Measurement: **unoccupied in any domain found** — no one has measured decision quality vs an optimizer-only controller at matched budgets. Performance: none demonstrated. |
| Coherence | **0.72** | Cycle 2 supplied the single decision model GPT demanded: EIG/KG objective over key-rank posteriors, stochastic governor with propensity logging (R2), profiling/attack split with learn–confirm accounting (R3). |
| Feasibility | **0.72** | All datasets public (ASCAD, DPAv4); replay grading over stored traces is cheap; baselines named and implementable (AISY+BO, AutoProfile, FABOLAS-style governor, GPAM). AES-192 dropped from the core claim. Main cost is engineering the arms. |
| Redundancy-safety | **0.62** | Every component now has a named occupant; the surviving claim (measured decision value of the diagnosis layer, in this domain) was searched across five outside domains and not found occupied. |
| Evidence | **0.50** | Direct evidence for the central claim: none (nothing run). Cross-domain evidence mixed: diagnosis-replanning works anecdotally (Coscientist, Nature 2023); BO beat 50+ expert chemists at experiment selection (Shields et al., Nature 2021); adaptive allocation usually fails to beat good fixed designs (Korn & Freidlin 2011) — kill condition 1 (baseline parity) is the prior favourite. |
| **Weighted** | **0.636** | .180 + .144 + .144 + .093 + .075 |

**Disposition: HELD, one experiment short.** The binding constraint is evidence, and the only thing that raises it is running the measurement the candidate exists to make. Stage 1 (the matched-budget tournament with replay grading) is fully specified by the sweep's R1–R5. If Stage 1 shows the diagnosis layer beating the raised baselines, the re-gate reopens with demonstrated performance on the table; if A2-parity lands, kill condition 1 fires and the falsification is the product.

## GLASSBOX-revised — HELD (0.614; novelty floor missed)

*Programme: comparative synthesis-methods — enumerative synthesis over a statistical DSL vs Yuan-style extraction vs EACirc-style evolution, complexity-penalised, sealed evaluation.*

| Dimension | Score | Basis |
|---|---|---|
| Novelty | **0.55** | PIRL (ICML 2018) retires oracle-guided program extraction as a pattern — its NDPS minimises distance to a neural **oracle**, GLASSBOX's Beta branch in name and method. Machinery is standard kit (Schmidt & Lipson 2009 paradigm; DreamCoder/Stitch/e-graphs; PySR Pareto practice). Surviving: **novel composition + domain transfer** (no SPN statistical-DSL synthesiser found in two sweeps), plus one genuinely new element — a **chunk-aware complexity metric** for cryptanalytic statistics (Lage et al. 2019: cognitive chunks, not size, drive simulatability) — and Auditor validation by planted-ground-truth recovery rate. Performance: none demonstrated. |
| Coherence | **0.70** | Strengthened by Cycle 2: Pareto-front reporting replaces the scalarised objective; sealed evaluation via planted targets (LLM-SRBench pattern — published Speck is a contaminated benchmark); e-graphs honestly scoped to the algebraic stratum (statistical equivalence is distributional, not equational — e-graphs cannot do the Auditor's job). |
| Feasibility | **0.72** | Stage 0 (Speck replication) and Stage 0.5 (planted-target benchmark) are well-trodden engineering; all baselines implementable. |
| Redundancy-safety | **0.60** | Dense neighbourhood (PIRL, DreamCoder, Yuan, EACirc, MILP search), but the §3 boundary survived Phase II + two Cycle 2 sweeps + the genus check. |
| Evidence | **0.50** | Favourable outside evidence for the compactness premise (Cranmer et al. 2020: extracted programs generalised better than their source network OOD — earned by the extraction route, not synthesis). Evidence against the naive complexity claim (Lage 2019; Poursabzi-Sangdeh 2021: transparency worsened users' error detection) — partly answered by the chunk-aware redesign. Direct evidence for a synthesis-route advantage: none. |
| **Weighted** | **0.614** | .165 + .140 + .144 + .090 + .075 |

**Disposition: HELD as a novelty candidate.** As a comparative-methods study it is feasible and publishable, but the gate judges the candidate as framed, and its novelty now rests on a composition claim that only demonstrated performance can cash out. Path: Stage 0/0.5 results, then re-gate. Its strongest pieces (chunk-aware metric, planted-recovery Auditor validation, the synthesiser itself) have a second home as the component supplier for the integration experiment.

## INTEGRATION EXPERIMENT (C1–C4) — confirmed unoccupied, retained

The genus check found no system, in any field swept, combining interpretable-artifact production + catalogue audit + disagreement-driven experiment governance. (Prose-hypothesis governance is occupied — Co-Scientist; lab-in-the-loop is occupied — Robin — but neither audits interpretable artifacts nor selects experiments by a measured disagreement signal. Scoped as "not found in this sweep"; Kosmos flagged for verification if the point becomes load-bearing.) The C1–C4 ablation stands as designed in DISPOSITION-GPT-REDTEAM.md item 5, conditional and separately falsifiable, and is **not** a merger: it runs inside KEYSMITH Stage 1 as additional arms, fed by GLASSBOX components if Stage 0 produces them, else by extraction/human-authored controls.

## What Cycle 2 changed, in one paragraph

Phase I sold two mechanisms. Phase II killed the headlines. GPT corrected the reports' standards. Cycle 2 found that both mechanisms are old — and that the thing nobody in any field has done is **measure whether an AI's scientific decisions are actually better than a plain optimizer's**. That measurement is now the programme's centre of gravity: KEYSMITH carries it, GLASSBOX supplies components to it, and both candidates are exactly one bounded experimental stage away from a re-gate with evidence instead of argument.
