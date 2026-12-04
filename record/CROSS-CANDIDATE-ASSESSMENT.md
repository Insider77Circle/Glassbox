# WORKSTREAM C — CROSS-CANDIDATE ASSESSMENT: GLASSBOX × KEYSMITH

**Date:** 2026-12-04 · **Inputs:** Phase II GLASSBOX report (Workstream A), Phase II KEYSMITH report (Workstream B), Phase I run record. Evidence classes follow the directive: (a) established published result, (b) preprint/unverified result, (c) house synthesis/inference, (d) untested hypothesis.

## The question

Can a program-synthesis engine (GLASSBOX) produce interpretable analytical components that an autonomous cryptanalysis research agent (KEYSMITH) can evaluate, compare, and incorporate into its experimental reasoning — and does the combination constitute a research contribution?

## Findings

**1. The fusion's premise survives at the interface level — and only there.**
The strongest evidence in either report is DKG's ablation (b): the same agent, tools, and corpus scored 68.8% end-to-end success with text-retrieved knowledge and 97.5% with knowledge organised as typed, structured components. Agents demonstrably *can* consume structured analytical components, and the consumption is measurable. Likewise, the ePrint 2026/1085 agent selected and deployed a human-authored technique at runtime (b). The working interface in the record is: **component = typed tool with measurable output.** (c, from A-Fusion-3, B-Fusion-1/2.)

**2. But the component GLASSBOX would supply is not GLASSBOX's surviving novelty.**
Workstream A established that the transferable piece of GLASSBOX is its Auditor pattern — distilling a trained model into an auditable statistic — and that this already exists in extraction form (Yuan et al., ToSC 2026, Goldreich–Levin reconstruction at comparable accuracy) (a). An agent would rationally call extraction — cheap, validated, model-agnostic — before open-ended synthesis. KEYSMITH consuming "GLASSBOX components" therefore reduces, on current evidence, to KEYSMITH consuming *extraction tooling that Phase II showed is not GLASSBOX's novel residue*. The fusion does not transfer GLASSBOX's novelty into KEYSMITH; it routes around it. (c, from A-Fusion-1.)

**3. The attack families do not actually meet.**
GLASSBOX's native ground is mathematical distinguishers for reduced-round ciphers (ciphertext-pair statistics). KEYSMITH's surviving scope is profiled DL-SCA campaign control (trace leakage). A synthesised distinguisher would enter an SCA stack, if at all, as a candidate leakage model or POI statistic — a different object from a cipher-level distinguisher — and Phase I's own seed triage already judged the ciphertext-statistics → trace-leakage pathway thin. Nothing in the record shows a cipher-level synthesised distinguisher consumed by a physical-attack agent. (c, from B-Fusion-3.)

**4. One idea does cross over, and it is the loop's most portable asset: disagreement mining.**
Where a cheap interpretable model and an expensive black-box model disagree, missing structure is localised. Transferred to KEYSMITH's revised scope: disagreement between a distilled leakage statistic and the full DL-SCA model as a signal for where to spend trace-collection and profiling budget — i.e., as one candidate mechanism for the *experiment-selection by expected information gain* capability that Workstream B found unoccupied. This is class (d): no published work tests disagreement-driven experiment selection in SCA. It is, however, cleanly testable inside KEYSMITH's existing four-arm ablation programme as an added arm (agent ± disagreement signal, matched budgets). (d, from A-Fusion-2; test design c.)

**5. A hazard transfers with any fused component.**
Neural-extracted features can be locally strong and globally misleading when a classical construction consumes them (Peyrin et al.) (b). An agent incorporating extracted/synthesised statistics inherits this failure mode amplified — it cannot distinguish a locally-strong-but-structurally-wrong statistic from a genuine one. Any design that feeds interpretable artifacts into agent reasoning needs the auditor *inside* the agent loop, not upstream of it. (c, from A-Fusion-4.) This mirrors KEYSMITH's own Phase II correction: the mandatory GE-bias cross-examination (Rousselot et al.) is the same lesson in SCA dress — a plausible-looking diagnostic curve can certify a false attack.

## Verdict

**Do not fuse the projects.** Both candidates were revised downward in Phase II (GLASSBOX 0.700 → 0.595; KEYSMITH 0.736 → 0.612) and each now carries exactly one clean, re-scoped research question. A merged project would compound two open novelty questions into a single claim that cannot be ablated, and its load-bearing component (extraction) belongs to neither candidate's surviving novelty. **Separate publications are the stronger scientific play:**

- **GLASSBOX-revised** — enumerative synthesis over a DSL of cryptanalytic statistics on an SPN, with Yuan-extraction and EACirc-evolution as in-loop baselines; Speck-first, pre-registered kill conditions K1–K4.
- **KEYSMITH-revised** — adaptive campaign control for profiled DL-SCA, four-arm ablation against a raised automated baseline (AISY + Bayesian optimisation + GPAM).

**The fusion survives as one named experiment, not a third project:** disagreement-mining as an experiment-selection signal, tested as an added arm inside KEYSMITH-revised's ablation programme. If that arm wins at matched budgets, the fusion graduates to a claim. If it loses, the falsification is banked and the two papers proceed independently — which is where the evidence says they belong.

*What would change this verdict:* a demonstrated case (by anyone) of an agent making a measurably better next-experiment decision when given an interpretable artifact than when given only black-box scores (A-Fusion-5). No such measurement exists in the record searched.
