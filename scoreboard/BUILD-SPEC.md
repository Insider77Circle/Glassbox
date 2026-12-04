# BUILD SPECIFICATION — SCOREBOARD (working name)

**Produced by the synthesis agent from the research agent's build research (BUILD-RESEARCH.md), under Build Order BO-2026-12-04-AES.** Date: 2026-12-04. Status: **SPECIFICATION ONLY** — research and specification under the order's authority limits. No installs, no code execution against third-party systems, nothing published. The build starts on Darell's word at this spec; GPT red team gets the spec before any build decision (standing loop discipline).

## 1. The goal, and the boundary that defines it

**Commissioner's goal:** *"Building a robust decryption application is our goal here."* As scoped by the order against this run's evidence: **a robust AES key-recovery application** — side-channel campaigns (power/EM leakage) against devices running AES-128 and AES-256, governed and measured to the SCOREBOARD standard. Robust means: works across implementations and hardening levels, at matched and minimised trace budgets, with independent key verification, a hash-chained campaign ledger, and decision quality graded by full-information replay.

**Hard boundary (PF-1, banked, lineage-permanent):** nothing in this spec claims, implies, or designs toward ciphertext-only AES key recovery. The research agent's Cycle-2 premise check found **no new evidence** reopening it (biclique line 2^126.1/2^189.7/2^254.4 stands in all 2026 assessments; the two 2026 near-misses are reduced-round or non-standard-model). The application's decryption surface is physical-implementation key recovery, exclusively.

## 2. Architecture

Ten modules. The ordering principle is the order's: **the measurement spine (governor + grader + ledger) is built and validated before the agent** — an agent whose decisions cannot be graded is the Phase I error rebuilt in code.

```
            ┌──────────────────────── TOURNAMENT ENGINE (§3.6) ───────────────────────┐
            │  arms: A1 · A2-raised · A3 · A4 · A4−LLM · A4−governor · C1–C4          │
            └──────┬──────────────┬──────────────────┬──────────────────┬─────────────┘
                   ▼              ▼                  ▼                  ▼
          GOVERNOR (§3.4)   DIAGNOSIS LAYER (§3.5)  MODEL ZOO (§3.3)  COMPONENT IFACE (§3.8)
                   │              │                  │                  │
                   └──────┬───────┴──────────────────┘                  │
                          ▼                                             │
                    TOOL LAYER (§3.2) ──► TRACE STORE (§3.1)            │
                          │                                             │
                          ▼                                             ▼
                    LEDGER (§3.7) ◄──────── every decision, debit, outcome, component verdict
                          │
                          ▼
                    REPLAY GRADER (§3.9)          RUNNER / OPS (§3.10)
```

### 3.1 Trace Store & Dataset Registry
HDF5 access via `h5py` (no MCP server is HDF5-aware — A2 finding; semantics live here, in Python). Every dataset enters through a **manifest**: provenance, licence, target, key size, hardening, trace geometry, and **bias-control flags** (e.g. ASCADv2: zeroed-trace warning + non-uniform-prior flag from Rousselot et al., ePrint 2026/338). A dataset without a manifest cannot be used by any arm. Sealed evaluation splits are carved at ingest: certification keys/traces are never visible to controllers during a campaign (GPT disposition item 7 requirement).

### 3.2 Tool Layer
Typed wrappers returning structured JSON; GE curves as numeric arrays. Contents: dataset loading/labelling (AISY-pattern port — MIT patterns, fresh code); leakage statistics (SNR, Welch t-test, NICV — lascar-pattern, §3.11 licence note); profiling trainers (zoo dispatch); GE/SR computation; POI window extraction; **bias pre-checks and AOD-style leakage verification** (mandatory since Rousselot: the tool layer must be able to say "this GE curve is lying"); independent key verifier (encrypt–compare re-derivation from raw traces + ledger — sound practice, explicitly *not* a novelty claim; DKG does it too).

### 3.3 Model Zoo
MLPbest · ASCAD CNN · ResNet · GPAM-style long-trace transformer (SCAAML is Apache-2.0; patterns and, where licence-clean, code) · **LLM-backbone distinguisher arms with random-init twins as mandatory controls** (Tower of Babel, ePrint 2026/2224: the advantage is architectural, so the twin is the control that proves it) · classical template-attack fallback for low-data regimes. GPAM's presence doubles as the "dissolve the decision" control: where a no-tuning model needs no campaign decision, the agent's added value must appear elsewhere or not at all.

### 3.4 Governor (the measurement spine, part 1)
Stochastic experiment selection over a **KG-on-log-rank objective** — expected key-rank reduction per unit cost, the only acquisition variant whose units are the campaign objective (A1.3). Ingredients: BoTorch (MIT, current releases) incl. `qKnowledgeGradient`; a FABOLAS-style multi-fidelity rationer over (configuration × profiling-trace-count) implemented from the paper; BALD/EIG available as named sub-ablation acquisition rules. Hard requirements, all from Cycle 2:
- **Stochastic selection + full propensity vector logged at every decision** (R2). A deterministic argmax governor makes per-decision regret permanently unmeasurable — this is a hard architectural constraint, not a preference.
- **Exploration floor:** minimum selection probability per live configuration family (I-SPY 2's never-starve rule, imported via R3).
- **Learn–confirm two-budget accounting:** profiling traces (learn) and attack traces (confirm) are separate budgets with pre-specified switching rules; confirmatory metrics are computed on attack traces never used for selection, or with selection-adjusted estimators (R3).
- **Pre-specified graduation/futility thresholds** per target, fixed before the campaign — never at the agent's narrative discretion (R3).
- **Calibration guard** (build-added; no source paper provides it): realised-vs-predicted information gain tracked per campaign; a governor whose predictions decouple from outcomes is flagged in the ledger.

### 3.5 Diagnosis Layer
The agent core (LLM) restricted to the surviving KEYSMITH boundary: **GE-dynamics attribution with bias cross-examination** — attributing a stagnating GE curve to a cause (data starvation / architecture mismatch / masking order / desynchronisation / metric bias) and acting on the attribution. Design, clean-room from the collider record (A1.3): **typed diagnostic-strategy records** (symptom → candidate cause → corrective action, DKG-pattern, our own records written for DL-SCA); failure→mechanism→method ordering and baseline-first quantified failure (Gurram-pattern); **"buy a new measurement type, not more traces"** as a first-class action the governor can price. The layer's memory is the **experience ledger** (§3.7) — literature knowledge enters only as seed/prior, never as the authoritative store (the DKG non-transfer). The verifier can return **pass / fail / inconclusive** (GPT disposition item 4).

### 3.6 Tournament Engine
Runs the arms at **identical budgets** (attack traces, profiling traces, GPU-hours, wall-clock, USD), pre-registered run counts (≥10 runs per arm per dataset, DKG's standard), all failures reported:
- **A1** — fixed human-configured pipeline (expert AISY-pattern scripts, literature hyperparameters). Includes a fixed A1 calibration run inside every campaign (R3 shared-control rule).
- **A2-raised** — conventional automation at full strength (R1): AISY-pattern search + BO tuning (BoTorch/Optuna) + GPAM as fixed configuration + **AutoProfile-style arm** (abstract-faithful reimplementation, labelled as such — A1.3) + **FABOLAS-style multi-fidelity governor**.
- **A3** — agent orchestration without adaptive diagnosis (playbook sequencing, DKG-parity behaviour).
- **A4** — full system: diagnosis layer + governor + ledger memory.
- **Symmetric ablations as first-class arms (R1):** A4−LLM (governor only) and A4−governor (LLM only); plus A4−ledger and A4−bias-tools.
- **C1–C4** — analytical-assistance arms (§3.8), matched budgets.

### 3.7 Ledger
Hash-chained, append-only, **stdlib `hashlib` only** (A1.2 verdict: no library adoption). Record: `Hₙ = SHA-256(Hₙ₋₁ ‖ canonical_json(record))`, with Merkle checkpoints and **signed/externally anchored heads** (a bare chain cannot detect a consistent full rewrite). Records every decision (with propensity vector), diagnosis (with attribution), budget debit (split learn/confirm), component verdict, and outcome. The ledger is simultaneously the agent's experience memory, the grader's data source, and the publishable evidence. **No MCP write path into the ledger** (A2 hardening rule); database access, where used for results, is SELECT-only at the DB-role level.

### 3.8 Typed Analytical-Component Interface
The C1–C4 slot (GPT disposition item 5, as upgraded): any component — extracted statistic, synthesised statistic, conventional leakage model, human-authored hypothesis — enters through one typed interface: **statistic · confidence · complexity · calibration · provenance**. A component is **independently validated inside the loop before it may steer allocation** (the Peyrin hazard: locally strong, globally misleading features). Arms: **C1** scores only · **C2** +extracted · **C3** +synthesised (GLASSBOX feed, Push P4) · **C4** +both. C3/C4 are conditional on valid synthesised components existing; extraction/human-authored controls substitute rather than delay the tournament.

### 3.9 Replay Grader (the measurement spine, part 2)
Three tiers (Cycle 2 Domain 4 design, R2): **Tier 1 — exact replay** (primary): candidate experiments are re-runnable computations over stored traces, so full-information regret is *measured, not estimated*, Shields-style; the hindsight oracle is itself evaluated on held-out reruns before any regret is scored against it (winner's-curse mitigation). **Tier 2 — doubly robust estimation** (fallback for non-re-runnable decisions — live captures, the AES-192 campaign): reward model + logged propensities; IPS and DR reported side by side with confidence intervals; material divergence ⇒ verdict **inconclusive**. **Tier 3 — injected-failure ground truth**: synthetic failure modes with known causes (desync, truncation, masking-order change, biased-label trap) grade the *diagnosis* — the only tier that can, and the tier KC4 reads.

### 3.10 Runner / Ops
Local job runner for training/evaluation jobs (the governed-GPU-job component **no MCP server provides** — A2 gap; SCOREBOARD builds its own). MLflow (local) as the experiment-tracking store; the hash-chained ledger remains the record of authority — MLflow is observation, the ledger is evidence.

### 3.11 Licence constraints carried as design rules
- **scared (AGPL-3.0 governing):** excluded from the combined work; oracle/separate-process use only, or not at all.
- **DKG, AutoND (no licence):** patterns only. No code, no text reuse.
- **ChipWhisperer (per-file mix):** per-file licence audit is an acceptance gate for any increment touching capture code.
- **lascar (LGPL-3.0):** library use with LGPL hygiene, or pattern re-implementation; decided at Inc 0 and recorded.
- **AISY (MIT) / SCAAML (Apache-2.0) / BoTorch (MIT, current) / Optuna (MIT):** clean, with version pinning; BoTorch vendoring from pre-~2023 releases is prohibited without a licence re-check (custom Meta licence era).

## 4. Module → ingredient map (acceptance test 1: zero phantom ingredients)

| Module | Verified ingredients (source: BUILD-RESEARCH.md) |
|---|---|
| Trace Store | ASCAD v1 fixed/var (public domain) · ASCADv2 · DPAv4/v4.2 (contest terms) · AES_HD/AES_RD (licences NOT VERIFIED — excluded from headline benchmarks until resolved) · CHES 2025 GE Wars (held-out) · eShard (EM) |
| Tool Layer | AISY patterns (MIT) · lascar patterns/library (LGPL-3.0) · AOD-style verifier (from Rousselot et al. 2026, method as published) |
| Model Zoo | SCAAML/GPAM (Apache-2.0) · Tower-of-Babel arm designs (ePrint 2026/2224, method as published) |
| Governor | BoTorch `qKnowledgeGradient` (MIT) · Optuna (MIT) · FABOLAS method (AISTATS 2017, from the paper) · KG (Frazier/Powell/Dayanik 2009) |
| Diagnosis Layer | Typed diagnostic records (DKG *pattern*, clean-room) · failure→mechanism→method protocol (Gurram *pattern*, clean-room) |
| Ledger | Python stdlib `hashlib` + Merkle checkpointing (no external ingredient) |
| Grader | Shields et al. 2021 replay method · Dudík et al. DR estimator (methods as published) |
| Ops | MLflow (local) · MCP pairings per §6 (proposals only) |

## 5. Skill-routing composition proposal (for the build's execution — proposal, not activation)

Per the routing step's own authority limits: this is an inspectable composition plan; the routing step never activates an explicit-invocation-only skill by itself, and every ingredient keeps its own guardrails. Activation is Darell's word at build start.

- **Mode B — Vertical Chain (the build pipeline):** the research-governance procedure (governs the run; the scoring gate scores each increment) → a doc-vs-code gap-check procedure (passive recon: ingredient/doc-vs-code gap checks per increment — *explicit-invocation procedure, proposed not activated*) → a capability-vetting procedure (per-server vetting before any MCP pairing is adopted — *explicit-invocation*) → a tool-pairing procedure (pairing composition per §6 — *explicit-invocation*) → build increments (§7) with **Gate 5 output-critic checks at every handoff** (schema-validated increment reports; a failed acceptance test holds the chain).
- **Mode A — Horizontal Mix (per-increment working context, ≤4,000-token ceiling):** a standing cyber-research collection procedure (prior-art watch during the build — the KC7 collision half-life is months) × the increment's engineering focus. Gate 2 check: no polarity conflicts (both are propose/research-posture; the build's write actions stay with the chain, not the mix).
- **Mode C — Recursive Nesting:** per-increment red-team nests (an isolated child re-runs the increment's acceptance tests adversarially) — depth-capped per Gate 3; children inherit authority limits verbatim.
- **Telemetry:** every routed run appends to the routing step's telemetry log; failed pairings down-ranked with the record cited.

## 6. MCP pairing summary (from A2 — proposals only; full matrix + per-item gates in research-mcp.md §9)

Adopt-if-approved, in order: **GitHub MCP (readonly endpoint first)** → **Reference Filesystem (allow-listed)** → **MLflow MCP (`ml` toolset only, local)** → **Google MCP Toolbox SQLite (SELECT-only role)** → **Context7 + arXiv MCP (read-only research pair)** → **Jupyter MCP (containerised Jupyter only)**. Deferred: W&B MCP (cloud-egress gate), Reference Memory (scratch only, fenced from the ledger), Neo4j/Qdrant (no current need). Rejected outright: archived reference Postgres/SQLite servers (unmaintained, known flaws). Each adoption is a separate per-item approval by Darell via capability-vetting discipline — **this spec installs nothing**.

## 7. Build increments (measurement spine first; each produces evidence)

| Inc | Contents | Acceptance test (Gate 5 at handoff) |
|---|---|---|
| **0 — Foundations** | Repo scaffold; licence ledger (every ingredient + its §3.11 rule); ledger core (§3.7) with chain verification; dataset registry + ASCAD v1 ingest with manifests | Chain-verification test passes on a synthetic campaign; ASCAD fixed loads with a complete manifest; licence ledger covers 100% of §4 ingredients — **zero phantom ingredients** |
| **1 — Measurement spine** | A1 fixed pipeline; GE/SR computation; Tier-1 replay grader; tournament harness with the static arm | Reproduces published ASCAD CNN traces-to-rank-0 within a pre-registered tolerance band; grader reproduces exact (Shields-style) regret on an enumerable toy campaign where ground truth is known by construction |
| **2 — Raised baselines** | A2-raised: BO tuning (BoTorch/Optuna), AutoProfile-style arm (labelled abstract-faithful), GPAM arm, FABOLAS-style governor arm; ablation scaffolding | A2 meets or beats published AISY-search results on ASCAD fixed; **FABOLAS premise pre-check reported** (rank correlation of configuration loss across trace fractions — if the premise fails, the FABOLAS arm is redesigned before Inc 3, and the failure is recorded, not routed around) |
| **3 — Governor** | Stochastic KG-on-log-rank governor (§3.4) with propensity logging, exploration floor, learn–confirm accounting, calibration guard; Tier-2 DR grader | Ledger audit: propensity vectors present for **100%** of governor decisions; DR and IPS agree within stated intervals on a replay-validated subset (else Tier-2 verdicts default to *inconclusive*); calibration guard fires on a deliberately miscalibrated test governor |
| **4 — Diagnosis layer + full arms** | Diagnosis layer (§3.5); A3 and A4 arms; Tier-3 injected-failure suite; bias controls | Diagnosis accuracy on injected failures measured against chance and against a symptom→action lookup baseline (KC4 becomes testable); **ASCADv2 bias-trap test: no unverified "recovery" passes the verifier** (KC5's home test) |
| **5 — Component interface** | §3.8 interface; C1–C4 arms with extraction/human-authored controls (GLASSBOX feed if P4 has produced valid components) | Components demonstrably cannot steer allocation before in-loop validation (negative test); C-arms complete at matched budgets |
| **6 — The tournament** | Transfer protocol (policy/ledger frozen; ASCAD→DPAv4 and reverse; CHES 2025 held-out); full Stage-3 tournament at pre-registered run counts; report generation | Pre-registered protocol executed without deviation (deviations logged in the ledger if any); **KC1–KC7 evaluated and reported whichever way they fall** — a parity result is a deliverable, not a failure of the build |

## 8. Cycle 2 requirements R1–R5 — implementation map (acceptance test 2)

| Req | Implemented at |
|---|---|
| **R1** — A2 rebuilt a second time (AISY+BO+GPAM **+ FABOLAS-style governor**); symmetric ablations A4−LLM / A4−governor as first-class arms | §3.6, Inc 2 + Inc 4 |
| **R2** — Stochastic governor + propensity logging as a hard constraint; three-tier decision-quality estimator replaces the single post-hoc oracle | §3.4, §3.9, Inc 3 |
| **R3** — Clinical governance package: exploration floor, pre-specified graduation/futility thresholds, fixed A1 calibration arm in every campaign, learn–confirm accounting | §3.4, §3.6, Inc 3 |
| **R4** — Governor lineage cited in the field's vocabulary (Thompson → Lindley/BED → KG → BALD → FABOLAS → I-SPY 2/SDL platforms; DKG + ePrint 2026/1085 as in-domain agent colliders) | §9 claims table; all outward documents inherit this citation spine |
| **R5** — Novelty scoring guidance: governor = domain-transfer value only; the diagnosis×governor composition is the novelty carrier; demonstrated performance is zero until the tournament earns it | §9 |

## 9. Capability claims — five-class novelty labels (acceptance test 4)

| Claim | Label |
|---|---|
| Governor mechanism (EIG/KG-scored, cost-normalised experiment selection) | **Domain transfer** (Thompson 1933 → FABOLAS 2017 lineage; instantiated for key-rank posteriors over physical traces) |
| FABOLAS-style multi-fidelity rationing over trace counts | **Functional overlap** (near-total at mechanism level; fidelity axis differs) |
| AutoProfile-style profiling optimisation | **Functional overlap** (within-profiling-step BO; our arm is an abstract-faithful reimplementation) |
| Diagnosis×governor composition (diagnosis changes the acquisition problem itself — new candidate experiments, re-scoped targets, aborted lines) | **Novel composition** (unproven; no occupant found in any domain swept) |
| Decision-quality measurement at matched budgets (replay-graded, propensity-logged) | **Novel composition / unoccupied measurement** (no system in any swept domain has published it) |
| Cross-implementation transfer of campaign experience | **Unmeasured** — a hypothesis the tournament tests (KC6), not a claim |
| Any performance superiority over A2-raised | **Demonstrated performance: NONE.** Zero until Inc 6 reports. Any document stating otherwise before then is out of spec |
| Ciphertext-only AES decryption | **Not claimed. PF-1 boundary. Never.** |

## 10. Kill conditions — carried forward unchanged (acceptance test 3)

**KEYSMITH KC1–KC7 (verbatim substance, KEYSMITH-REPORT §6):**
1. **KC1 — A2 parity.** The BO-tuned automated pipeline matches A4 at matched budgets on the primary benchmarks ⇒ the cognition claim dies; the falsification is published as the result.
2. **KC2 — A3 parity.** The non-diagnosing agent matches A4 ⇒ diagnosis contributes nothing measurable; KEYSMITH reduces to a port.
3. **KC3 — Governor null.** Removing the governor does not degrade efficiency ⇒ the one unoccupied component is decorative.
4. **KC4 — Diagnosis at chance.** Cause attribution on injected failure modes not significantly above chance (or above a symptom→action lookup) ⇒ the GE-diagnosis claim dies regardless of end-to-end results.
5. **KC5 — Bias capture.** The agent declares recoveries failing leakage verification at a rate comparable to an unguarded pipeline.
6. **KC6 — Transfer null or negative.** Ledger experience from one dataset family does not improve (or degrades) efficiency on another.
7. **KC7 — Prior-art kill (standing).** Publication of an agent system exercising campaign control over profiled DL-SCA with budget allocation, before or during the work.

**GLASSBOX K-series, as revised (GLASSBOX-REPORT §6) — applies to Push P4 / the C3 feed:**
- **K1** extraction dominance (Yuan-style baseline matches synthesis at lower cost at every target) · **K2** auditor collapse (every winning program "reduces to known statistic X," no new combination, no round extension) · **K3** evolution parity (EACirc-style GP matches DSL synthesis) · **K4** Stage 0 failure (cannot recover Benamira/Yuan-level Speck programs within 0.005 accuracy) · **K5** AES emptiness (nothing at 4–5-round AES beyond the structural families) · **K6** certification failure (advantages don't survive held-out keys / pre-registered CIs). *Recorded context, not a relaxation:* the GPT disposition noted K2's three contribution tiers (rediscovery / new combination / new statistic); the kill condition stands as written — a K2 outcome with only tier-1 rediscoveries still kills the discovery claim, exactly as the report frames it.

**No kill condition is relaxed, renumbered, or re-scoped by this spec.**

---

## ANNEX M2 — THE PUSH ANNEX (priced, evidenced pushes beyond the FINAL-OUTPUT design)

Ambition is required; unpriced ambition is not. Each push names its evidence, its cost, and the gate it must survive. None is part of the core build; each activates on Darell's word.

**P1 — The AES-192 capture campaign (completes the 128/192/256 claim honestly).**
*Push:* capture the first public AES-192 trace dataset (200k profiling + 100k attack, ASCAD-variable standard) on tiny-AES-c (AES-192 via `#define`, public domain) running on CW308 STM32F targets. *Evidence:* the gap is verified twice (Phase II §7.1, Cycle 2 A1.1b); no public set exists. *Cost:* **$1,040 BOM** (NewAE prices, 4 Dec 2026: SCAPACK-L1 $820 + 2 spare targets $170 + consumables $50; lean variant $880; CW305 FPGA add-on +$1,901.25 — not required, and the FPGA route needs new RTL since secworks/aes lacks AES-192); 300k traces ≈ 4–17 h capture, **1–3 working days elapsed**. *Limits:* unprotected implementation only — **no open masked AES-192 exists**; a masked variant is a separate specialist sub-project, unpriced here and not promised. *Gate:* Darell's hardware-purchase word; dataset published only on his word; Tier-2 DR grading becomes load-bearing for campaign decisions on fresh captures.

**P2 — Harder target classes (the robustness ladder).**
*Push:* ASCADv2 (higher-order masking + shuffling) under full bias controls; desynchronisation ladder (Tower-of-Babel arms ranked on desync 0/50/100); EM channel (eShard set); AES_RD random-delay set. *Evidence:* ASCADv2 + eShard verified public (A1.1); the desync result (Falcon 12–16 traces to GE=1 sustained under desync) is the standing claim to test. *Cost:* engineering time inside Inc 4–6 scope; ASCADv2 raw is ~800 GB (7 GB extracted) — storage and I/O budget must be planned, flagged honestly. *Gate:* the ASCADv2 bias-trap acceptance test (Inc 4) is the entry ticket — no ASCADv2 result counts without leakage verification (KC5).

**P3 — Cross-implementation transfer as the headline feature.**
*Push:* promote transfer from a Stage-4 afterthought to the application's headline claim: freeze policy + ledger schema after the first dataset family; measure the efficiency delta on the second family in both directions (ASCAD→DPAv4, DPAv4→ASCAD) plus the CHES 2025 held-out set. *Evidence:* transfer of *campaign experience* (vs DKG's static literature knowledge, GPAM's model generality) has never been measured in either direction (KEYSMITH-REPORT §3 item 4). *Cost:* included in Inc 6's tournament budget (≥10 runs × arms × datasets; tens-to-low-hundreds of GPU-hours, Phase II estimate). *Gate:* **KC6 is the falsifier** — a null/negative transfer result kills the headline and is reported as such.

**P4 — GLASSBOX Stage 0/0.5 feeding C3/C4.**
*Push:* run GLASSBOX's cheap kill-points as the component supplier for the C3/C4 arms: Stage 0 (Speck32/64 replication of Gohr/Benamira/Yuan numbers), Stage 0.5 (planted-target sealed benchmark, LLM-SRBench pattern — published Speck is a contaminated benchmark), the chunk-aware complexity metric (Lage et al. 2019: cognitive chunks, not size, drive simulatability) as the interface's complexity field. *Evidence:* REGATE — the C1–C4 combination is confirmed unoccupied across every field swept; AutoND (patterns only, unlicensed) and EACirc (MIT, dormant) designs are available as references. *Cost:* a parallel methods workstream; data is free and unlimited (locally generated corpora). *Gate:* the **K-series (§10)** — K1/K3/K4 are designed to fire at Stage 0/0.5, before AES is touched; if no valid synthesised components survive, C3/C4 run on extraction/human-authored controls and the tournament is not delayed.

**P5 — Live-capture campaigns (hardware in the loop).**
*Push:* the governor stops rationing stored traces and starts rationing *real captures* — choosing plaintexts, measurement types ("buy a new measurement type," the Gurram lesson), and acquisition budgets against physical targets on ChipWhisperer hardware. *Evidence:* Gurram et al. demonstrated an agent driving the ChipWhisperer API end-to-end (single target, non-profiled); no one has governed *profiled DL-SCA* captures this way. *Cost:* P1's hardware (shared) + per-campaign time; decisions on fresh captures are non-re-runnable ⇒ Tier-2 DR grading + propensity logging become load-bearing, not fallback. *Gate:* **per-file ChipWhisperer licence audit** before any capture code is touched; per-campaign authorisation by Darell; authorised targets only (own/lab hardware — the application's scope is evaluation of implementations, and campaigns run against hardware the operator owns or is authorised to test).

**P6 — Wider attack surface in the zoo.**
*Push:* second-order/multivariate leakage models and combined (leakage + fault-adjacent) experiment types as later zoo/governor expansions. *Evidence:* honest pricing — this is the least-evidenced push; the current record supports the profiling/governance claims, not these extensions. *Cost:* unpriced beyond "a research workstream each"; stated so the ambition is on record with its evidence grade attached: **(d) untested hypothesis**. *Gate:* each extension re-enters through the Research & Innovation Engine as its own candidate — it does not ride this spec's authority.

**P7 — The measurement as a product: an enumerable SCA campaign benchmark.**
*Push:* publish the Tier-1 replay apparatus as a standalone community artifact — a Shields-style fully-enumerable SCA campaign benchmark on which *any* controller (agent or optimizer) can be decision-graded. *Evidence:* Shields et al. (Nature 2021) is the methodology's proof of value in chemistry; no equivalent exists in SCA; REGATE records the measurement as unoccupied in every domain swept. *Cost:* packaging + documentation on top of Inc 1/Inc 6 outputs. *Gate:* publication is Darell's word, always; the artifact ships only with the tournament results (Inc 6), whichever way they fall — a benchmark whose house system loses on it is still a contribution, and shipping it anyway is the credibility mechanism.

---

## 11. Authority limits & next step

Research and specification only under BO-2026-12-04-AES. **Nothing has been installed, executed, or published.** Next steps in loop order: (1) this spec + BUILD-RESEARCH.md to Darell; (2) **GPT red team on the spec** before any build decision (standing discipline); (3) the build itself starts only on Darell's word at the spec, with MCP adoptions and any hardware purchase as separate per-item approvals.

*Synthesis complete. Cross-checks against the order's acceptance tests: (1) zero phantom ingredients — §4, every item verified at source in A1, NOT VERIFIED items excluded or fenced; (2) R1–R5 — §8 map; (3) kill conditions unchanged — §10; (4) five-class labels on every capability claim — §9; (5) PF-1 boundary — §1, §9, and the premise check in BUILD-RESEARCH.md.*
