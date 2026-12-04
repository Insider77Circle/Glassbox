# GLASSBOX BLUEPRINT — synthesis of interpretable reduced-round distinguishers, with the test run built in

**Commission:** Darell, 2026-12-04 — build the GLASSBOX blueprint using a skill-routing step + a tool-pairing step + GitHub resources, test run included.
**Method:** the research agent (ingredient research, §4–§5) · the synthesis agent (synthesis, all sections) · composition record (§6).
**Status: BLUEPRINT ONLY.** Specification, not a build. No installs, no code executed against third-party systems, nothing published. Every downstream activation is per-item on Darell's word.
**Candidate state entering this blueprint:** GLASSBOX-revised — Phase II PARTIALLY NOVEL (0.595) → GPT red team (PROCEED WITH NAMED CHANGES) → Cycle 2 re-gate **HELD at 0.614**, novelty 0.55 below the floor, disposition: *run Stage 0/0.5, then re-gate with evidence instead of argument.* This blueprint is the instrument for exactly that.

**Scope, stated plainly:** research cryptanalysis on **reduced-round** constructions — Speck32/64 (validation) and AES-128 at 4–5 rounds (later increments only, gated on the test run). Chosen-plaintext differential setting. **No full-AES claim is made anywhere in this blueprint**; full-round AES is untouched by every method specified here. (PF-1 concerned ciphertext-only full-AES key recovery — a different attack class; it is not engaged, and nothing here reopens it.)

**Evidence labels:** **[E]** established published result · **[P]** preprint · **[I]** synthesis/inference · **[H]** untested hypothesis. Novelty labels use the standing five-class taxonomy: **exact collision / functional overlap / domain transfer / novel composition / demonstrated performance**.

---

## 1. THE TEST RUN — read this first

Darell's direction: *"this obviously would need to be test run."* The test run is not a phase of the build; it **is** the build's centre of gravity. Increments 0–3 exist only to make it runnable; Increment 4 *is* it; the AES increments (5–6) do not start unless it passes. Its design goal is that GLASSBOX's three cheapest kill conditions — **K1 (extraction dominance), K3 (evolution parity), K4 (Stage 0 failure)** — can actually *fire* here, at Speck scale, before AES is touched.

### 1.1 Stage 0 — replicate the known Speck32/64 answer

**Configuration of record** (identical for every arm): Speck32/64; the Gohr/Benamira input difference Δ = (0x0040, 0x0000); the data format and training setup of Gohr 2019 as implemented in `agohr/deep_speck` (used as *reference data and behavioural specification* — the repo carries no licence, §4, so its code is not copied; the cipher and harness are reimplemented from the published algorithm description and cross-checked against the repo's published data files and trained-net weights as data). Rounds 5–8 (the range where all three reference results publish solid numbers).

**Three reference results to reproduce, each inside its own pre-registered reproduction envelope:**
1. **Gohr 2019** — ResNet distinguisher accuracies, 5–8 rounds. [E]
2. **Benamira et al. 2021** — the hand-built classical (DDT-approximation) distinguisher accuracy. [E]
3. **Yuan et al. 2026** — the Goldreich–Levin Fourier-reconstructed distinguisher accuracy (extraction baseline, reimplemented from ToSC 2026 — no public code found, §4). [E]

**Pre-registration rule:** the exact reference numbers, the envelope widths, sample sizes, and seeds are written into the run manifest **before any synthesiser output exists**, sourced from the papers' tables — never from the synthesiser's results. A baseline that cannot be reproduced inside its envelope is reported as a reproduction failure (itself a finding), and no comparison against it is scored until it is.

**Reproduction envelope (the Stage 0 acceptance shape):** each baseline's reproduced accuracy within its pre-registered band of the published figure at matched data budget; where a paper reports no variance, the band is set from ≥10 independent runs of the reproduction and recorded in the manifest.

### 1.2 Stage 0.5 — the planted-target sealed benchmark

Published Speck is a **contaminated benchmark**: the Gohr/Benamira answers are famous, and the DSL's designers know them (the K7 hazard). Following the LLM-SRBench pattern [E, ICML 2025] and the Tracr validation pattern [E, NeurIPS 2023], Stage 0.5 runs on targets whose answers are *manufactured, known, and sealed*:

- **P-A · Planted synthetic targets.** A small synthetic SPN (Speck-like round function over a reduced state, locally generated) with a **planted statistic of known form and known advantage ε**: one planted family per target — (i) DDT-shaped byte bias, (ii) truncated-difference counter, (iii) partial-decryption projection, (iv) a planted *combination* of two known families (tier-2 ground truth), (v) a planted Fourier/parity-shaped term — the family the statistical DSL does **not** natively express, included so the rig can record an honest synthesiser failure instead of forcing a fit.
- **P-B · Transformed target (LSR-Transform pattern).** A re-parameterised Speck32/64 variant (altered rotation constants / round-count offset) whose distinguishing statistics appear in no published corpus. Designers of the DSL do not see its ground-truth analysis until scoring.
- **Sealing:** planted parameters and P-B ground truth live in the sealed vault (§2.8); the synthesiser, extraction baseline, and evolution baseline receive identical corpora and budgets and **no access to the sealed material**; certification keys are disjoint from search keys throughout (K6 discipline).

**What Stage 0.5 measures (all pre-registered):**
- **Synthesiser recovery rate** — fraction of planted targets where the synthesised program's implied statistic matches the planted statistic (family + parameters within tolerance), per family.
- **Auditor recovery rate** — fraction of planted *known* statistics correctly verdicted "reduces to X"; fraction of planted *combinations* correctly verdicted tier-2; **false "no known reduction" rate** on planted known statistics (the Auditor's discovery-verdict error rate — every later "no known reduction" verdict must cite this number).
- **Head-to-head at matched budgets** — synthesis vs Yuan-style extraction vs EACirc-style evolution on *the same* planted and transformed targets: certified advantage, sample complexity to certification, chunk-complexity of the winning artifact, run-to-run stability (≥10 independent runs; variance is a first-class result, SRBench discipline [E]).

### 1.3 Primary metrics (GPT disposition item 7 — binding)

**Distinguishing advantage with 95% confidence intervals, and sample complexity to certification, are the primary metrics.** Raw accuracy is reported only as a secondary comparability metric where a published reference (Gohr/Benamira/Yuan) is stated in accuracy. Sample sizes are pre-registered from the target advantage (certifying advantage ε needs n on the order of ε⁻²; the manifest states n per target before data is generated). No claim in any output of this programme may rest on an accuracy number alone.

### 1.4 Acceptance tests — wired to the kill conditions

| Test | Wires | Rule (pre-registered; fires at the test run) |
|---|---|---|
| **AT-0.1** | **K4** | On Stage 0, the synthesiser recovers a program within **0.005 accuracy** of the best reproduced reference (Benamira classical or Yuan reconstruction) at the same rounds and data budget, with advantage CIs overlapping the reference's. **Fail ⇒ K4 fires: the synthesis hypothesis fails at its easiest test. Stop. No AES increments.** |
| **AT-0.2** | **K1** | Across Stage 0 + 0.5 targets: if the extraction baseline matches the synthesiser's certified advantage at **lower total cost** (training + GL extraction vs synthesis search) on *every* target, **K1 fires**: GLASSBOX is a slower Yuan reimplementation; the synthesis claim dies and the programme's surviving product is the comparison study itself. |
| **AT-0.3** | **K3** | If the EACirc-style GP baseline (generic byte-op grammar) matches synthesis on certified advantage **and** on blinded chunk-rated interpretability at matched budgets, **K3 fires**: the DSL + disagreement loop + oracle add nothing over 2013-era GP; correct output is an EACirc replication study. |
| **AT-0.4** | **K2** (partial, test-run scope) | Every winning program receives an Auditor verdict. If *every* winning program across the test run verdicted tier-1 ("reduces to known statistic X") with no tier-2 combination and no round extension, the K2 pattern is recorded as the test-run outcome (full K2 disposition is a programme-level judgement at re-gate, per §8). |
| **AT-0.5** | Auditor validity (GPT item 2) | Auditor planted-recovery ≥ the pre-registered threshold (default: ≥ 0.90 correct verdicts on planted known statistics; false "no known reduction" rate ≤ the pre-registered bound) on Stage 0.5 P-A. **Below threshold ⇒ the Auditor is labelled an unvalidated instrument and none of its "no known reduction" verdicts may support a discovery claim** until re-validated. |
| **AT-0.6** | **K6** | All reported advantages are certified on held-out keys under the pre-registered CI plan; any advantage that does not survive certification is struck from the results, and the strike is reported. |
| **AT-0.7** | **K7** (guard) | DSL extensions during the test run: only via the sanctioned route (§2.5), human-approved, logged, ≤ 2 rounds. Any extension authored after seeing test results voids the run's automation claim and is recorded as such. |

**Test-run output:** a single report — reproductions (with envelopes), per-target head-to-head table (advantage ± CI, sample complexity, chunk complexity, stability), Auditor recovery rates, and the disposition of K1/K3/K4 (+ K2/K6/K7 status). That report is the re-gate evidence package. Both outcomes are designed to be publishable (Phase II §8): a pass advances the candidate; a fired kill condition is a certified boundary result.

---

## 2. Architecture

Eight components. The Phase II §4 outline stands, with the Cycle 2 / GPT corrections built in: extraction and evolution are *inside* the system as baselines, the objective is a Pareto front under a chunk-aware complexity metric, the disagreement loop is honestly labelled, and the Auditor is a *validated instrument with a stated coverage model*, not an oracle of novelty.

```
            ┌──────────────────── CERTIFICATION HARNESS (§2.7) ────────────────────┐
            │  pre-registration manifests · held-out keys · sealed vault · CIs     │
            └──────┬──────────────┬──────────────────┬──────────────────┬──────────┘
                   ▼              ▼                  ▼                  ▼
          NEURAL ORACLE    EXTRACTION         EVOLUTION          SYNTHESISER (§2.5)
          (§2.2,           BASELINE (§2.3)    BASELINE (§2.4)    DSL · Pareto ·
          disposable)      Yuan-style GL      EACirc-style GP    CEGIS loop ·
                                 │                  │             e-graph (algebraic)
                                 └──────┬───────────┘                  │
                                        ▼                              ▼
                              DISAGREEMENT MINER ──────────►  AUDITOR (§2.6)
                              (oracle vs all three)           taxonomy · tiers ·
                                                                planted recovery ·
                                                                coverage model
                                        │
                                        ▼
                    CORPUS GENERATOR (§2.1)  ──►  RUN REGISTRY / LEDGER (§2.8)
```

### 2.1 Corpus generator
Reduced-round Speck32/64 (Stage 0/0.5), the transformed Speck variant and synthetic planted SPN (Stage 0.5), reduced-round AES-128 (Increments 5–6 only). Labelled ciphertext-pair sets under fixed input differences, format-compatible with the AutoND harness *pattern* (AutoND is unlicensed — patterns only, §4) so all arms consume identical data. Corpus hashes, generation seeds, and sample sizes are written to the run registry at generation time; corpora are immutable once an arm has run on them.

### 2.2 Neural oracle — disposable by design
An AutoND-pattern ResNet distinguisher per target. Roles: (a) **existence proof** — advantage is present at a round count before synthesis budget is spent; (b) **disagreement mining** (§2.5). It is never shipped, never part of the artifact, and its internal representation is never inherited by the synthesiser (GPT item 1: extraction inherits the network's representation; synthesis must be free to find combinations the network does not expose). PIRL's NDPS [E, ICML 2018] is the named precedent for the oracle pattern — cited as such wherever the pattern is described; no text may imply the pattern is new.

### 2.3 Extraction baseline (mandatory, in-loop)
Yuan-style Goldreich–Levin Fourier reconstruction of the oracle, **reimplemented from ToSC 2026** (no public code found, §4), plus a Benamira-style DDT-statistic construction implemented from ePrint 2021/287. This baseline is the K1 control: GLASSBOX's synthesis claim is comparative or it is nothing.

### 2.4 Evolution baseline (mandatory, in-loop)
EACirc-style genetic programming over generic byte operations, on the same corpora at the same budgets. EACirc itself is MIT-licensed (§4) and may be run or adapted; a modern re-implementation of its search configuration is equally acceptable provided the grammar stays byte-op-generic (that genericness is the point of the control — K3).

### 2.5 Synthesiser
- **DSL v1 (named cryptanalytic statistics):** per-byte / half-state difference histograms · DDT lookups (as data) · truncated-difference counters · partial-decryption projections under outer-round key guesses (Bellini et al. 2025 primitives [E]) · linear and threshold/vote combiners. Primitives are matched to what the target structure can express (the RASP lesson, sweep §2.2), not to what is convenient to enumerate.
- **Search:** enumerative, bounded (bloat-immune by construction; the inherited risks are search explosion and corpus fitting, both priced in §7). **e-graph deduplication via egg [E] is scoped to the algebraic stratum only** — combiners, projections, histogram arithmetic with genuine equational structure. Statistical equivalence (two programs expressing the same statistic relative to a cipher and a distribution) is *distributional, not equational*: e-graphs cannot certify it, and **e-graphs do not do the Auditor's job**. Statistical-stratum dedup is assigned to empirical equivalence testing under the Auditor (§2.6).
- **Objective — a Pareto front, never a scalar:** certified distinguishing advantage (with CI) traded against **chunk-aware complexity** (§2.5.1), reported as the full front (PySR/GP practice [E]); the operating point is chosen by the pre-registered rule in the manifest, not post hoc.
- **The disagreement loop — labelled honestly:** candidate programs are refined against cases where they fail (oracle confident, interpretable methods wrong). **This is the CEGIS mechanism** (Solar-Lezama lineage) — *domain transfer of an established mechanism*. Novelty is claimed only for the **application**: distributional disagreements against a neural distinguisher as the counterexample source, a DSL of cryptanalytic statistics as the candidate space, certified advantage under a chunk-complexity penalty as the objective. Any document describing the loop must carry this labelling.
- **DSL extension — the one sanctioned route:** disagreement cases may generate extension *proposals*; the precedented mechanism for automating proposal is Stitch-style corpus-guided abstraction over the programme's own corpus of synthesised programs (§4). Every extension is human-approved, logged in the registry with its motivating disagreement cases, and capped at two rounds per target (K7 guard, AT-0.7).

#### 2.5.1 Chunk-aware complexity metric
Raw program size is the wrong ruler: Lage et al. [E, HCOMP 2019] show human simulatability degrades first with the number of **cognitive chunks** (unfamiliar composite concepts), second with size. The complexity field of every artifact is therefore **chunk count for the expert audience**: a named-statistic primitive (DDT lookup, truncated counter) ≈ **1 chunk** for a cryptanalyst; each combiner ≈ 1 chunk; a novel composite substructure costs additional chunks per unfamiliar concept it introduces (costing table frozen in the DSL spec at Increment 2). Node count is reported alongside, never instead. The expert-relative strengthening (cryptanalysts' chunk vocabulary *is* the DSL) is **[I]**, and the blinded expert protocol (§7, Inc 6) is the instrument that tests it — including **adversarial wrong-program trials** measuring whether experts catch subtly wrong programs, per Poursabzi-Sangdeh et al. [E, CHI 2021: transparency can *impair* error detection].

### 2.6 The Auditor — a validated instrument, with a coverage model
For any synthesised (or extracted, or evolved) program, the Auditor extracts the implied statistic in closed form where possible, tests reducibility against the catalogue, and issues exactly one verdict from the **three contribution tiers** (GPT item 1):
- **Tier 1 — "reduces to known statistic X"** (automatic rediscovery; establishes methodology, not new structure),
- **Tier 2 — "known statistics in a new combination"** (with the combination's measured advantage stated),
- **Tier 3 — "no known reduction"** (the only verdict that can support a discovery claim).

Three binding design rules:
1. **Frozen taxonomy.** The catalogue — DDT / mixture-differential / truncated / integral / Fourier–DL / partial-decryption families, with membership rules and worked examples of each tier — is **versioned and frozen before the test run**. Tier assignments follow the frozen rules, with blinded review for contested cases (GPT spec-pass discipline carried over). A taxonomy change mid-programme is a logged protocol deviation.
2. **Planted-ground-truth validation.** The Auditor's verdict-recovery rate is *measured* on Stage 0.5 P-A planted targets before its verdicts carry weight (AT-0.5). An unvalidated Auditor manufactures false novelty by ignorance (Phase II §7: the auditor is the staffing bottleneck) — the planted benchmark converts that risk into a number.
3. **Explicit coverage model.** Every tier-3 verdict must be issued **with its coverage statement attached**: catalogue version, families covered, search depth applied, and the Auditor's measured false-"no known reduction" rate from the most recent planted validation. "No known reduction" means *"no reduction found in catalogue vX over families F, by an instrument with measured false-negative rate r"* — never an unqualified claim of novelty (GPT item 2).

### 2.7 Certification harness
Pre-registration manifests (targets, reference numbers, envelopes, sample sizes, seeds, operating-point rule, kill-condition thresholds) written before runs; held-out key sets disjoint from search keys; the **sealed vault** holding planted parameters, transformed-target ground truth, and certification material, inaccessible to all search arms; CI computation as a harness function (arms cannot compute their own intervals); corpus-hash verification at scoring time.

### 2.8 Run registry / ledger
Append-only record of: manifests, corpus hashes, every arm's runs (including failures — all failures reported, no silent drops), disagreement cases, DSL-extension proposals and approvals, Auditor verdicts with coverage statements, certification outcomes, kill-condition dispositions. This registry is the re-gate evidence package's substrate and the publication's reproducibility appendix (DSL spec, corpus hashes, seeds, search logs — Phase II §5 discipline).

---

## 3. Increments — test-run first

Each increment ends at a Gate-5-style acceptance test (schema-checked artifact + critic question: *does this output serve the test run, and does it contain any claim its evidence doesn't support?*). A failed acceptance test holds the programme at that increment.

| Inc | Contents | Acceptance test |
|---|---|---|
| **0 — Foundations** | Corpus generator (Speck32/64 from the published algorithm description, cross-checked against `agohr/deep_speck` data files as data); run registry; sealed vault; pre-registration manifest machinery. | Corpus hashes reproduce from seeds; generated Speck vectors match the reference data; sealed-vault isolation test passes (search arms demonstrably cannot read sealed material). |
| **1 — Baselines** | Neural oracle (AutoND-pattern); Yuan-style GL extraction reimplemented from ToSC 2026; Benamira-style DDT construction from ePrint 2021/287; EACirc-style GP arm (EACirc code or faithful re-run). | **Stage 0 reproduction half:** Gohr, Benamira, and Yuan reference numbers each reproduced inside their pre-registered envelopes at matched budgets — or the failure is reported as a finding and scoring against that baseline is suspended. |
| **2 — Synthesiser core** | DSL v1 spec (frozen, with the chunk-costing table); enumerative search; egg-based algebraic dedup; Pareto objective (certified advantage × chunk complexity); disagreement miner. | Mini planted set (internal, unsealed practice targets): synthesiser recovers planted statistics of each DSL-native family; Pareto front produced and reported in full for every target (no scalarised summaries). |
| **3 — Auditor** | Frozen taxonomy v1 + tier rules + worked examples; reducibility testers per family; empirical equivalence testing (statistical stratum); coverage-statement generator. | Auditor correctly verdicts a practice battery of known artifacts (Benamira construction → tier 1; a hand-built two-family combination → tier 2) under blinded conditions. |
| **4 — THE TEST RUN** | Stage 0 completion + Stage 0.5 (planted + transformed sealed targets); all arms at matched budgets; ≥10 independent runs per arm per target. | **AT-0.1 … AT-0.7 evaluated and reported, whichever way they fall.** Output: the test-run report (§1.4) = the re-gate evidence package. **Increments 5–6 are locked until Darell rules on this report.** |
| **5 — AES Stage 1 (4 rounds)** *(locked)* | AES-128 4-round targets; structural-family ceiling framing — comparisons against mixture/truncated/integral distinguishers are **coverage** comparisons (which plaintext-pair populations each method distinguishes), never a single accuracy race (Phase II §5). Target: an empirical statistic *outside* the structural families, or an explicit negative result (K5's home ground). | Pre-registered coverage + certification plan executed; any claimed statistic carries an Auditor verdict with coverage statement and survives held-out-key certification (K6). |
| **6 — AES Stage 2 + generalisation** *(locked)* | AES-128 5 rounds; key-size transfer tests (a program synthesised on AES-128 evaluated **unchanged** on AES-192/256 corpora — a test, not an assumption); generalisation battery (held-out keys, held-out plaintext distributions, seed stability); blinded expert protocol with adversarial wrong-program trials. | Full battery reported with variance; interpretability claims rest only on measured expert outcomes (restatement agreement + wrong-program detection rate), never on the objective function. |

**Standing descope rule (carried from the SCOREBOARD spec disposition):** if budget halves, the GLASSBOX feed is the standing cut — in this blueprint's terms, Increments 5–6 descope first; the test run (Inc 0–4) is the last thing cut, because it is the evidence everything else waits on.

---

## 4. GitHub ingredient map — verified at the source

Method: GitHub API (authenticated, this run, 2026-12-04) — repo record, licence detection, root listing. Licence claims below are from the repo itself, never from a secondary listing. Where this run's earlier legs verified an item at the repo page (research-frameworks.md), that verification is cited and not silently re-asserted.

| # | Ingredient | Repo | Licence (verified) | Maintenance (verified) | Role in this blueprint | Terms of use |
|---|---|---|---|---|---|---|
| 1 | **EACirc** | `crocs-muni/eacirc` | **MIT** — `MITLicence.md` present in root listing (GitHub's API licence detection returns null because the filename is non-standard; the file's presence and name were verified directly in the root listing this run) | **Dormant** — last push 2018-01-05; not archived; 14★ | Evolution baseline (§2.4): the artifact itself, or the search configuration it defines | Code usable under MIT. Dormancy is acceptable for a *baseline* (it is supposed to be 2013-era GP); pin the exact commit in the manifest. |
| 2 | **egg** (e-graphs) | `egraphs-good/egg` | **MIT** (API detection) | **Active** — pushed 2026-09-28; 1,882★ | Algebraic-stratum dedup + minimum-complexity extraction in the synthesiser (§2.5) | Library use under MIT. Scoped to the algebraic stratum by design (§2.5) — a scoping rule, not a licence condition. |
| 3 | **PySR** | `astroautomata/PySR` (formerly `MilesCranmer/PySR`) | **Apache-2.0** (API detection) | **Active** — pushed 2026-11-24; 4,329★ | Pareto-front practice reference; optional off-the-shelf SR arm in Stage 0.5 practice runs (a sanity comparator for the enumerative synthesiser, not a scored arm) | Library use under Apache-2.0. |
| 4 | **Stitch** | `mlb2251/stitch` | **MIT** (API detection) | **Active** — pushed 2026-09-08; 116★ | Design reference + candidate mechanism for the sanctioned DSL-extension route (§2.5): corpus-guided abstraction over the programme's own synthesised programs | Design reference; code use under MIT if the extension route is automated. |
| 5 | **DreamCoder** (`ec`) | `ellisk42/ec` | **MIT** (API detection) | **Slow** — last push 2023-07-01; 570★ | **Design reference only** — the integrated template (enumerative search + compression-objective library learning + e-graph refactoring) GLASSBOX instantiates in a new domain | No code dependency proposed. Cited as prior art wherever the architecture template is described. |
| 6 | **Gohr Speck code/data** | `agohr/deep_speck` | **NO LICENCE** — API detection null; root listing (verified this run) contains no licence file | **Dormant** — last push 2019-09-07; 83★ | Stage 0 reference: published data files (`data_*_mean/std_*.npy`), trained nets, and harness behaviour as the reproduction specification (§1.1) | **Patterns and data-as-specification only — do not copy code.** The cipher/harness are reimplemented from the published algorithm description and cross-checked against this repo's data. |
| 7 | **AutoND** | `Crypto-TII/AutoND` | **NO LICENCE** — API detection null (independently confirmed in this run's research-frameworks.md: no licence file in root, none detected) | Pushed 2025-03-13; 6★ | Neural-oracle design pattern (§2.2); corpus format pattern (§2.1) | **Patterns only. No code, no text reuse.** |
| 8 | **Yuan et al. extraction code** | — | **NOT FOUND** | — | Would have been the extraction baseline's reference implementation | GitHub repository search (3 query variants, 2026-12-04) returned no candidate repo. **The extraction baseline is therefore specified as a reimplementation from the ToSC 2026 paper** (the Goldreich–Levin method is fully specified in principle). A failed search is recorded as a search result, not as proof of non-existence: if a repo surfaces later, it enters via the same verification row before any use. |
| 9 | **Benamira et al. classical distinguisher** | — | **NOT VERIFIED as a standalone repo** | — | Stage 0 reference result #2 | No standalone official repository was verified in this pass. The construction is specified in ePrint 2021/287 and is **implemented from the paper**. (The Gohr-lineage data in row 6 covers the shared corpus side.) |

**Zero-phantom rule:** every row above was verified at the source in this run or carries an explicit NOT FOUND / NOT VERIFIED fence with its fallback (reimplement-from-paper). Nothing enters a later build step on the strength of this table alone — each adoption re-verifies at the time (licences and maintenance drift).

---

## 5. MCP tool pairings — proposals, per-item gates, nothing installed

Pairing method: Phase 1 tool/domain mapping → Phase 2 novelty matrix (synthesis patterns) → Phase 3 chain design. One rule binds throughout: **compose only connected or vetted servers; the pairing step never installs, connects, or credentials anything; every new server needs Darell's per-server go-ahead.** Server facts below are carried from this run's verified A2 leg (`build/research-mcp.md`, sources checked 2026-12-04) and re-scoped to GLASSBOX's needs — GLASSBOX has **no HDF5 surface** (corpora are locally generated arrays and manifests), which removes SCOREBOARD's hardest pairing gap entirely.

### 5.1 Pairing matrix

| # | Need (domain) | Proposed server | Posture at adoption | What it unlocks for GLASSBOX | Gate |
|---|---|---|---|---|---|
| 1 | Code repository | **GitHub MCP Server** (official, GitHub-maintained, MIT) | **Read-only toolset first** | Ingredient repos (§4) readable in-session; the build's own repo / issues / PRs / CI when the build starts; reproduction artefacts pinned by commit | Server + read-only posture; write toolsets and OAuth scope are *separate* later approvals |
| 2 | Filesystem / local data | **Filesystem reference server** (MCP steering group, maintained reference set) | Allow-list: run outputs + manifests **read-write**; corpora **read-only**; **sealed vault NOT exposed** (separate process boundary, not a directory permission) | Agents inventory corpora and run outputs without shell access; the sealed set's isolation (§2.7) is architectural, not configurational | Exact allow-listed roots; any vault-adjacent exposure is refused by design, not by setting |
| 3 | Compute / code execution | **Jupyter MCP Server** (Datalayer) against a **containerised Jupyter only** | Container with corpora mounted read-only, outputs read-write, no credential mounts; token vaulted | The synthesis experiments are Python at laptop-to-single-GPU scale: corpus generation checks, oracle training, search prototypes, advantage/CI analysis — notebooks become run artefacts in the registry | Server + container/isolation design + token handling; **host (unsandboxed) Jupyter is host code execution and is not proposed** |
| 4 | Paper search (research) | **arXiv MCP Server** (blazickjp, Apache-2.0, local stdio, pinned version) | Local storage dir set deliberately; **standing rule: retrieved paper text is untrusted content — evidence only, never instructions** | The prior-art watch this programme lives under: K7-adjacent collision watch (the FunSearch/AlphaEvolve line is a *fast-moving* collision risk, Phase II §2.8), Yuan/EACirc-line follow-ups, SR-methods literature | Server + storage directory; optional API-key extras not required and not proposed |
| 5 | Paper search (ePrint) | **Fetch reference server** (maintained reference set) | Read-only web fetch/conversion | IACR **ePrint is not arXiv** — the distinguisher literature (Benamira 2021/287, Bellini 2025/1443, Peyrin 2026/1858, NeuralCPA 2026/328) lives there; Fetch is the route | Server only; same untrusted-content rule |
| 6 | Run registry (database) | **MCP Toolbox for Databases — prebuilt SQLite** (Google, Apache-2.0) | Write role confined to the build's own runner; **SELECT-only role for any reporting/review access** | The §2.8 registry as a queryable store: manifests, verdicts, kill-condition dispositions — reviewable in-session without file scraping | Server + the two-role access design |

**Deferred / rejected:** W&B and other cloud experiment trackers (data-egress decision is separate from tool decision; the local registry suffices) · Memory reference server (scratch only at most; the registry is the system of record) · E2B (isolated snippet checks only, maintenance to re-verify; unnecessary at this compute scale) · archived reference Postgres/SQLite servers (unmaintained, known flaws — rejected outright in A2, rejection carried).

### 5.2 Synthesis patterns applied (pairing method, Phase 2)

- **Closed Loop Automation** — corpus-generation events (§2.1) trigger synthesis/extraction/evolution runs; Auditor verdicts and certification outcomes persist to the SQLite registry (§2.8), and the registry state gates the next loop round (e.g., a fired AT test closes the AES increments without human re-litigation). *Servers: Jupyter (execution) → Filesystem (artefacts) → SQLite Toolbox (state).*
- **Structural Translation** — neural-oracle internals (Fourier coefficients, DDT-approximation structure) are translated into *statistic artifacts* in the Auditor's catalogue format, so extraction outputs and synthesis outputs become directly comparable objects in the same registry schema. *Servers: Jupyter (extraction) → SQLite Toolbox (comparable records).*
- **Domain Inversion (watch loop)** — the arXiv/Fetch literature stream controls the build's risk state: a new collision-class paper landing in the watch flips the affected claim's label in the registry and flags the increment it touches. *Servers: arXiv + Fetch (source) → registry (state).*

**Pairing operating rules honoured in every proposed chain:** zero-collision (all reads complete before any write in a chain) · explicit schema conversion at every server boundary (no raw payload passing) · graceful degrade (a failed server degrades the chain's output and is reported, never silently routed around) · irreversible actions (none exist in this blueprint's chains — no sends, posts, or purchases are proposed anywhere) · every write reported.

---

## 6. Skill-routing composition record

Routing process followed: registry-first lookup → intent DAG → mode selection → five QC gates → telemetry. **Authority note:** Darell commissioned the routing step *for this blueprint task*; that commission activates the **composition** work. It does not activate any downstream explicit-invocation procedure — each one below is marked PROPOSED and still needs its own word at build time.

### 6.1 Intent DAG (triage)
1. **Verify ingredients** (GitHub, at the source) → artifact: §4 table.
2. **Design capability pairings** (MCP) → artifact: §5 matrix.
3. **Synthesise the blueprint** (architecture + test run + increments) → artifact: this file, §§1–3, 7–8.
4. **Critic pass** (Gate 5) → artifact: the claims table (§7) + kill-condition traceability (§8), checked against sources before this record was written.

### 6.2 Composition

- **Mode A — Horizontal Mix (pairing-design step):** the skill-routing and tool-pairing core rules fused for §5 (both commissioned by Darell for this task; combined core text under the 4,000-token ceiling — worked examples and run logs stripped). Output: the pairing matrix with the pairing synthesis patterns stated.
- **Mode B — Vertical Chain (the run itself):** the research-governance procedure (governs the run; the scoring gate's framing and the five-class taxonomy) → a capability-vetting procedure **[PROPOSED — explicit-invocation; the vetting seat for any *new* MCP server before adoption; not activated by this composition]** → the tool-pairing procedure (active, §5) → a doc-vs-code gap-check procedure **[PROPOSED and FENCED — see Gate 1]** → an independent audit procedure (propose-only, read-only; the Gate-5 critic seat for later increments — proposed, runs only on Darell's word). Schema handoffs: each step's artifact is a named section of this blueprint; a failed validation holds the chain at that step.
- **Mode C — Recursive Nesting:** the GitHub-verification leg (§4) ran as one isolated research step returning distilled results only (this session's research-agent leg) — logical depth 1, no procedure repeated in the stack.

### 6.3 Gate results

| Gate | Result |
|---|---|
| **1 — Static scan / currency** | Registry hashes checked this run for all nine routed/proposed procedures: **8 OK**. **The doc-vs-code gap-check procedure — HASH DRIFTED** since indexing (risk tier: elevated). Per the routing rules it is **not routed** until re-scanned; in this composition it appears only as a fenced proposal (doc-vs-code gap checks on ingredient repos at build time), and the drift is recorded here and in telemetry. No external (skillsmp) ingredient was ingested in this run — deliberate: the composition is entirely local-tier. |
| **2 — Conflict matrix** | The independent audit procedure carries `posture:propose-only` + `env:read-only`; it is confined to the chain's critic seat and never mixed with an executor. A cyber-research collection procedure (collection-engine posture) was considered for the prior-art watch and **not** fused into the Mode A mix (polarity mismatch with the routing step's propose-only posture); the watch is instead specified as a pairing chain (§5.2, Domain Inversion) using arXiv/Fetch servers. No declared `conflicts_with` exists among the composed procedures. |
| **3 — Depth & cycles** | Stack: [research-governance procedure → tool-pairing procedure] active depth 2 ≤ 3; nested verification leg depth 1; no procedure repeats in any stack. Pass. |
| **4 — Sandboxing** | No bundled scripts were executed in this run. GitHub access was read-only API reads via the existing connector. The one fallback that must stay visible: at build time, Jupyter-pairing code execution is proposed **only** inside a container (§5.1 #3) — if that condition is ever waived, the pairing becomes host execution and needs a fresh, explicit approval naming that fact. |
| **5 — Output critic** | This blueprint was checked against its sources before filing: every §4 row traces to an API record or a fenced NOT FOUND; every claim in §7 carries a five-class label; K1–K7 in §8 are verbatim in substance from GLASSBOX-REPORT §6 (no relaxation, no renumbering); the test run's acceptance tests trace to K1/K3/K4 + GPT items 1/2/7. **Caveat recorded:** the critic pass is the composing team's own; the independent audit pass is proposed, not run. |

### 6.4 Telemetry
One telemetry line appended for this composition (task gist, modes + procedure IDs, gate results incl. the gap-check drift fence, output path). Down-ranking note: none — no pairing failed; the drift fence is a Gate-1 currency event, not a pairing failure.

---

## 7. Capability claims — five-class novelty labels

| Claim | Label | Basis |
|---|---|---|
| Synthesis of empirical statistical distinguishers for an SPN over a DSL of named cryptanalytic statistics, certified-advantage objective, disposable neural oracle | **Novel composition + domain transfer** | No occupant found in Phase II + two Cycle 2 sweeps (the §3 boundary, qualifiers i–iv). The SR synthesis paradigm is 2009 [E]; the composition in *this* domain, with *this* objective, is the claim. |
| Oracle-guided program search (network as existence proof + disagreement miner) | **Functional overlap** | PIRL/NDPS (ICML 2018) [E] — the pattern, including the word "oracle." AI Feynman (2020) [E] precedents the network-as-instrument role. |
| Disagreement-refinement loop | **Domain transfer** | CEGIS mechanism (Solar-Lezama lineage) [E]; novelty claimed only in the application (distributional counterexamples, statistical DSL, certified-advantage objective). |
| Chunk-aware complexity metric for cryptanalytic statistics | **Novel composition** (untested — **[H]**) | Chunk primacy is Lage et al. 2019 [E] (domain transfer of the concept); a chunk-costed metric over named statistics has no found occupant. The expert-strengthening is [I] until the Inc 6 protocol measures it. |
| Auditor catalogue-reduction verdicts (three tiers) with coverage statements | **Novel composition** (scoped) | Interpretability-of-distinguishers is an occupied *job* (Benamira, Yuan, Zhang et al. — Phase II §3 row 5); the differentiated artifact is the tiered verdict + frozen taxonomy + measured coverage. GPT item 2 binds: the Auditor's novelty is *not* established until AT-0.5 validates the instrument. |
| Auditor validation by planted-ground-truth recovery rate | **Domain transfer** | Tracr pattern (NeurIPS 2023) [E]; LLM-SRBench sealed-set design (ICML 2025) [E]. |
| Pareto-front (advantage × complexity) reporting | **Functional overlap** | Standard GP/SR practice (PySR 2023 [E]; two decades of parsimony/Pareto GP). Adopted as discipline, claimed as nothing. |
| e-graph deduplication | **Functional overlap** | egg (POPL 2021) [E]; DreamCoder's e-graph refactoring (PLDI 2021) [E]. Standard kit, scoped to the algebraic stratum. |
| DSL extension via corpus-guided abstraction | **Functional overlap** | Stitch (POPL 2023) [E] / DreamCoder library learning [E] — the precedented mechanism for the one sanctioned extension route. |
| Any performance superiority of synthesis over extraction or evolution | **Demonstrated performance: NONE** | Zero until the test run (Inc 4) reports. Any document stating otherwise before then is out of spec. |
| Full-round AES distinguishing / key recovery by these methods | **Not claimed. Never.** | Scope is reduced-round research cryptanalysis (§0). |

---

## 8. Kill conditions — carried UNCHANGED (GLASSBOX-REPORT §6, verbatim in substance)

Any one of K1–K4, if met, demonstrates repackaging or failure; K5–K7 kill specific sub-claims. **No kill condition is relaxed, renumbered, or re-scoped by this blueprint.** The test run (§1.4) exists to give K1/K3/K4 their earliest honest chance to fire.

- **K1 (extraction dominance).** If, at every target, the Yuan-style extraction baseline matches the synthesized program's advantage at lower total cost (training + GL extraction vs. synthesis search), GLASSBOX is a slower reimplementation of Yuan et al. with extra machinery. *This is the single most likely kill, and Stage 0.5 is designed to detect it first.*
- **K2 (auditor collapse).** If every synthesized program that beats baselines receives the auditor verdict "reduces to known statistic X" — DDT approximation, mixture differential, truncated property — with no new combination and no round extension, the system is an expensive re-derivation engine for known cryptanalysis: repackaging, by its own auditor.
- **K3 (evolution parity).** If the EACirc-style GP baseline over generic byte operations matches DSL synthesis on accuracy and auditor-rated interpretability at the same budgets, then the DSL, the disagreement loop, and the oracle add nothing over 2013-era genetic programming, and the correct paper is a replication study of EACirc.
- **K4 (Stage 0 failure).** If synthesis cannot recover, on Speck32/64, a program within tolerance (0.005 accuracy) of the Benamira/Yuan numbers, the program-synthesis hypothesis fails at its easiest, best-understood test — before AES is touched. Genuine failure of the core hypothesis, full stop.
- **K5 (AES emptiness).** If at 4–5-round AES the synthesizer finds nothing the structural families (mixture, truncated, integral) do not already express, and no key-dependent empirical statistic with certified advantage, the AES half of the premise fails: compactness held for ARX/Speck and does not transfer to the SPN wide-trail setting. (A clean K5 outcome is still a publishable boundary result — but it kills GLASSBOX *as an AES distinguisher-discovery method*.)
- **K6 (certification failure).** If reported advantages do not survive held-out keys / pre-registered confidence intervals — i.e., the synthesizer was fitting corpus noise — every empirical claim collapses. This is the standing failure mode of all data-driven distinguisher work and the reason the CI discipline is non-negotiable.
- **K7 (human-in-the-loop exposure).** If the disagreement loop never proposes a primitive that matters and all effective DSL extensions are human-authored after seeing test results, the discovery agent is the human and the machine is a fitter: the automation claim — the candidate's reason to exist — is falsified even if the final programs are good.

---

## 9. Authority limits & next step

Blueprint only, under Darell's 2026-12-04 commission. **Nothing has been installed, connected, executed, or published.** The composition (§6) is an inspectable plan: the capability-vetting and independent audit procedures remain un-activated proposals; the doc-vs-code gap-check procedure is fenced pending a Gate-1 re-scan of its drifted hash; every MCP pairing in §5 is a per-item approval. Next steps in order: (1) this blueprint to Darell; (2) GPT red team on the blueprint before any build decision (standing loop discipline, as with the SCOREBOARD spec); (3) the build — starting at Increment 0 — only on Darell's word.

*Synthesis complete. Cross-checks: §4 zero phantom ingredients (2 fenced NOT FOUND/NOT VERIFIED rows with paper-based fallbacks) · §1.4 acceptance tests trace to K1/K3/K4 + AT-0.5 (GPT item 2) + AT-0.6/0.7 (K6/K7) · §7 five-class labels on every capability claim · §8 kill conditions unchanged · §0 reduced-round scope, no full-AES claim anywhere.*
