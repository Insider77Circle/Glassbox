# PHASE II REPORT — KEYSMITH: Adversarial Novelty Verification

**Workstream:** B (Redstorm Research Directive, Phase II)
**Subject:** KEYSMITH (`keysmith-agent-sca-orchestration`) — an adaptive LLM-agent architecture coordinating deep-learning side-channel analysis (DL-SCA) campaigns across AES-128/192/256 implementations. LLM orchestrates and judges; neural networks discriminate; optimizers perform numerical budget calculations.
**Phase I disposition:** PASS, weighted 0.736, novelty 0.70. **This report does not defend those scores.**
**Mode:** Research and analysis only. Nothing built, published, or deployed.
**Date:** 2026-12-04

**Evidence labels used throughout:** (a) established published result · (b) preprint / unverified result · (c) this report's synthesis or inference · (d) untested research hypothesis. Dates are original-publication dates (arXiv v1 / ePrint first posting / proceedings), never repost dates.

---

## 1. Novelty verdict: **PARTIALLY NOVEL**

KEYSMITH's Phase I headline — *"no published or open-source system puts an agent in charge of the physical-attack loop"* — is **false**, and Phase I's collision check missed the two systems that falsify it, both published months before the Phase I run:

- An LLM agent in a ReAct loop has already orchestrated a physical side-channel attack on real hardware, empirically diagnosed the failure of its first method, and autonomously pivoted to a different methodology (Gurram et al., IACR ePrint 2026/1085) (b).
- An LLM agent has already performed end-to-end autonomous key recovery with structured failure diagnosis across eight datasets, three ciphers, and four platform classes (Zhou et al., DKG, IACR ePrint 2026/2838, Nov 2026) (b).

What survives is narrower and, per the directive's standard, more defensible: **no system in the record exercises campaign-level control over _profiled DL-SCA_** — selecting and switching neural architectures, rationing profiling/attack traces and compute under an explicit budget governor, and diagnosing *why a guessing-entropy curve stagnates* from the curve's measured dynamics. Both colliders are classical-statistical systems (CPA/DPA); neither trains a network, reads a GE curve, or allocates an experimental budget. KEYSMITH's novelty is therefore real but demoted: it is a transfer of an occupied concept (agent-run SCA) into an unoccupied sub-domain (DL profiling campaigns), plus one component with no occupant at any level (optimizer-governed, information-gain-scored experiment selection across a campaign). A difference in terminology or agent architecture was not counted as novelty anywhere in this assessment.

**Phase I record corrections** (each is a finding, per the directive):

1. Phase I's collision-check conclusion — "No LLM-agent orchestration of side-channel attacks found" — is falsified by ePrint 2026/1085 and 2026/2838, both predating the run. The miss has a mechanism (c): Phase I's eight searches were weighted toward DL-SCA and GitHub vocabulary ("ASCAD", "profiling", "scaaml"); the colliders are indexed under non-profiled vocabulary ("differential power", "CPA", "hardware extraction"). The collision check searched the candidate's own dialect, not the field's.
2. Phase I characterized SCARL as "RL control of the SCA attack loop" from a "2022 dissertation." SCARL is Ramezanpour, Ampadu & Diehl, arXiv:2006.03995 (v1 6 Jun 2020) (a): RL used for *leakage-model estimation inside one non-profiled attack* on Ascon (and, in the Virginia Tech dissertation, issued 8 Sep 2020, alongside SCAUL on AES) — not campaign control. The Phase I seed-12 discard reached the right neighborhood (RL-in-SCA is occupied at the attack level) with the wrong description and date.
3. Phase I presented KEYSMITH's independent key verifier as a distinguishing component. DKG also verifies recovered keys by encrypt–decrypt comparison (b). The verifier is sound practice, not a differentiator.
4. Phase I's standing role rule ("LLMs orchestrate, networks discriminate"), inherited from PF-2, is weakened by Jimenez, Picek & Hutter, ePrint 2026/2224 (b): fine-tuned pretrained-LLM *backbones* are themselves SOTA-class SCA distinguishers (GE = 1 on ASCADf in 12–16 traces, robust to desynchronization) — although randomly initialized backbones perform on par, so the advantage is architectural, not linguistic. This does not collide with KEYSMITH's orchestration claim, but the model zoo in any revision must include LLM-backbone distinguishers, and the role rule needs its footnote.

---

## 2. Closest prior art

### 2.1 Direct collisions (agent-orchestrated SCA)

**Gurram, Idowu, Nadella, Nabilah, Bista, Chouikha, Annamalai & Kulkarni — "Autonomous LLM-Orchestrated Side-Channel Extraction Against Fully Unrolled and Masked Architectures," IACR ePrint 2026/1085 (2026; DBLP record timestamped 12 Aug 2026; a poster version appeared at IEEE S&P 2026). Prairie View A&M.** (b)
- *What it automates:* a ReAct-loop LLM agent orchestrates and executes a chosen-plaintext differential power attack against a 161,000-gate fully unrolled AES-128 core on a CW305 FPGA, including trace acquisition decisions and full 128-bit key extraction.
- *Decisions it makes:* it empirically diagnoses the failure of standard CPA (peak correlation r ≈ 0.11, statistically insignificant) and **autonomously pivots methodology** to Zero-State Differential Power Isolation (single-channel baseline subtraction), reaching r > 0.318 across all 16 state bytes; it also autonomously extracts 16 physical-to-logical routing maps (synthesis de-obfuscation).
- *Self-evaluation:* correlation significance against the noise floor; full-key extraction as the terminal criterion.
- *Adaptation:* within one target and one attack family (classical DPA). No neural networks, no profiling phase, no model/architecture selection, no budget governor, no second dataset or implementation.
- *Overlap with KEYSMITH:* the concepts "agent in charge of a physical attack," "agent diagnoses failure from measured evidence," and "agent changes strategy without human intervention" — three of KEYSMITH's headline verbs — are demonstrated here first. *Non-overlap:* attack class (non-profiled classical vs profiled DL), decision types (method pivot vs architecture/budget/GE decisions), scope (single target vs campaign across datasets/key sizes).

**Zhou, Wang, Ding, Li, Zhang & Zhu — "DKG: A Dual-Layer Knowledge Graph and LLM Co-Driven Framework for Fully Automated Side-Channel Analysis of Cryptosystems," IACR ePrint 2026/2838 (posted Nov 2026; manuscript in IEEE TDSC format). Beijing Institute of Technology. Code: github.com/wenquan222/DKG.** (b)
- *What it automates:* end-to-end **non-profiled** SCA key recovery. An LLM agent (LangGraph) drives CPA tools (alignment, localization, smoothing, CPA, key search, verification) in a closed loop, guided by a dual-layer knowledge graph built by an LLM extraction pipeline from 166 technical documents (1,334 entities, 1,813 relationships; extraction F1 91.6% against human annotation).
- *Decisions it makes:* attack point (target intermediate), leakage model, and trace preprocessing — the compositional CPA configuration space (upper graph layer); on failure, it retrieves **diagnostic strategies** (lower layer: symptom → candidate cause → corrective action) and adjusts configuration. This is structured failure diagnosis, not free-form reflection.
- *Self-evaluation:* end-to-end key-recovery success rate (SR), verified by encrypt–decrypt comparison; agent efficiency (LLM rounds, tokens, wall-clock); 10 runs per configuration; a four-configuration ablation isolating tools × graph access. With DeepSeek-V3.2: **97.5% SR vs 68.8% for a ReAct-RAG agent** with identical tools, corpus, and backbone — the gap is attributed to knowledge organization; mean cost 13.9 LLM rounds / 343K tokens / 337 s per case.
- *Adaptation:* the same agent operates across eight datasets (AES ×5, DES ×2, SM4 ×1) spanning contact/contactless smartcards, a SakuraG FPGA, and STM32 MCUs, power and EM — cross-implementation operation is demonstrated, with literature knowledge (the static graph) as the transfer medium. Trace counts per case are fixed inputs (100–10,000), not a budget the agent rations; no neural profiling, no architecture selection, no GE curves.
- *Overlap with KEYSMITH:* autonomous campaign loop, configuration selection, failure diagnosis, cross-implementation scope, independent key verification, ablation methodology, cost accounting (in LLM rounds/tokens rather than traces/GPU-hours). *Non-overlap:* attack class (non-profiled CPA vs profiled DL), the entire DL decision surface (architecture, profiling budget, GE dynamics), and the budget-governor mechanism (DKG measures agent cost; it does not allocate an experimental budget).

### 2.2 Automation without agency (the conventional-automation baseline)

**AISY Framework — AisyLab, TU Delft (framework paper 2021; documentation v0.2–v1.0, aisylab.github.io; github.com/AISyLab/AISY_Framework).** (a)
Automates dataset loading, labeling (automatic labeling is AES-128 only), profiling and attack phases, GE/SR computation, a results database, data augmentation, ensembles, and **random/grid hyperparameter search** over MLP/CNN configurations. A human writes the campaign script and the search space; the framework executes. No diagnosis (a failed search returns ranked configurations, not causes), no cross-dataset reasoning, no budget concept beyond the single sweep. Phase I's characterization of AISY is confirmed accurate.

**GPAM / SCAAML — Bursztein, Invernizzi, Král, Moghimi, Picod & Zhang (Google), "Generalized Power Attacks against Crypto Hardware using Long-Range Deep Learning," TCHES 2024(3):472–499 (arXiv:2306.07249, v1 Jun 2023); code/data: github.com/google/scaaml.** (a)
A transformer model that performs profiled attacks on raw full traces with **no manual tuning or trace preprocessing**, generalizing across algorithms (ECC, AES), implementations, and countermeasures. This automates away several decisions KEYSMITH assigns to its agent (POI/window handling, preprocessing) *inside the model* — a standing warning that some "campaign decisions" may be better dissolved than orchestrated. But GPAM is a model, not a controller: no experiment selection, no failure diagnosis, no budget allocation, no campaign memory.

**Bayesian-optimization hyperparameter tuning for DL-SCA** (Wu et al., cited within the AISY framework paper) and AISY's built-in random/grid search (a): optimizers already ration *within-run* hyperparameter evaluations. KEYSMITH's transplanted BO governor differs in level — it scores *which experiment to run next across a campaign* — but the burden of proving that distinction empirically is KEYSMITH's (see §5, arm 2 must include a BO-tuned pipeline, not just defaults).

### 2.3 RL inside attacks (occupied, but at a different level)

**SCARL — Ramezanpour, Ampadu & Diehl, arXiv:2006.03995 (v1 6 Jun 2020); also Ramezanpour's Virginia Tech dissertation (issued 8 Sep 2020).** (a) Actor-critic RL identifies the leakage model maximizing inter-cluster separation of auto-encoder features, recovering full keys (Ascon on Artix-7; SCAUL/SCARL line also demonstrated on AES) with **no profiling device and no labels**. RL here is a *component of one attack*, not a campaign controller — Phase I's "RL control of the attack loop" wording is corrected in §1.

**SPA-GPT — Wang, Ding, Wang, Zhang, Wei, Sun & Zhu, TCHES 2024(4):40–83.** (a) RL (prioritized-replay DQN) automates trace *segmentation* for simple power analysis of public-key implementations. Again: RL automating one pipeline step. (Not to be confused with DKG's reference [14] "SPA-Prompt" — prompt-embedded expert strategies for SPA — or [15] "SCA-GPT" — retrieval-supplied agent knowledge for standards-oriented leakage evaluation; both are known to this report only through DKG's Table I characterization (c), and neither is claimed to perform campaign control.)

### 2.4 Adjacent agent systems (different attack surface)

**Anthropic Frontier Red Team harness (Jul 2026) and CryptanalysisBench (Fluri et al., arXiv:2607.18538, v1 20 Jul 2026)** — as recorded first-hand in Phase I: an LLM-agent harness demonstrably runs *mathematical* cryptanalysis campaigns; the benchmark measures LLM cryptanalysis competence. Neither touches traces. They establish that agent campaign cognition is a real, measurable phenomenon — evidence *for* KEYSMITH's genus and *against* its claim to the genus.

**Waligora et al.** (cited as [17] in ePrint 2026/1085): LLMs assisting standard CPA and timing attacks as an **offline code-generation assistant** (b, via 2026/1085's related-work characterization). The pre-agent baseline for LLM involvement in SCA.

### 2.5 Evidence that cuts at KEYSMITH's core sensor

**Rousselot, Heydemann, Masure, Migairou & Strullu — ePrint report via IACR News, 23 Feb 2026.** (b) A claimed state-of-the-art attack on ASCADv2 (higher-order masked, shuffled AES-128) is demonstrated to be a **false positive**: the model learned no leakage; it exploited a statistical bias in the intermediate-value distribution, while classical metrics — including a *converging guessing-entropy curve* — validated it. The authors propose bias pre-checks and an Asymptotically Optimal Distinguisher to isolate genuine leakage gain. **Consequence for KEYSMITH (c):** GE-curve shape, the signal Phase I designated as the agent's primary sense, is a *provably unreliable* witness in exactly the protected-implementation regimes KEYSMITH targets. Any viable revision must treat GE diagnosis as a hypothesis to be cross-examined (bias pre-checks, leakage verification), not as ground truth.

---

## 3. Novelty boundary

**Already established — KEYSMITH may not claim any of this:**
- An LLM agent orchestrating a physical side-channel attack end-to-end (2026/1085; DKG) (b).
- Agent diagnosis of attack failure from measured evidence, followed by autonomous strategy change (2026/1085's method pivot; DKG's symptom→cause→remedy loop) (b).
- Agent selection of attack configuration (attack point, leakage model, preprocessing) (DKG) (b).
- One agent operating across multiple datasets, ciphers, and platform classes (DKG, 8 cases) (b).
- Independent verification of recovered keys by encrypt–decrypt comparison (DKG) (b).
- Ablation of agent components and cost accounting per run (DKG: rounds/tokens/time) (b).
- Automated DL-SCA execution: dataset handling, GE/SR metrics, hyperparameter search, ensembles (AISY) (a); BO hyperparameter tuning (Wu et al.) (a).
- Attacks that need no manual tuning or preprocessing and generalize across implementations — at the *model* level (GPAM) (a).
- RL/unsupervised estimation of leakage models and full key recovery without profiling or labels (SCARL/SCAUL) (a); RL automation of individual pipeline steps (SPA-GPT) (a).
- LLM backbones as SCA distinguishers (Tower of Babel, 2026/2224) (b).

**New — the surviving boundary (each item is a claim about the record as of Dec 2026, labeled (c) synthesis from the sources above):**
1. **Campaign control of profiled DL-SCA.** No system in the record selects among neural architectures, sets profiling/attack trace allocations, or iterates on training outcomes across a DL-SCA campaign. Both agent colliders are classical; both DL frameworks (AISY, GPAM) have no controller.
2. **Diagnosis of GE dynamics.** No system attributes a stagnating GE curve to a cause (data starvation vs architecture mismatch vs masking order vs desynchronization vs *metric bias*) and acts on the attribution. DKG diagnoses CPA *configuration* failures from literature knowledge; the DL training-dynamics diagnosis — now including the Rousselot et al. bias failure mode — is unoccupied.
3. **Budget-governed experiment selection.** No system scores candidate next experiments by expected information gain / expected key-rank reduction per unit cost and rations a hard budget (traces, GPU-hours, USD) across a campaign. DKG's trace counts are fixed inputs; AISY's search is one human-specified sweep; BO in the record operates inside single runs (hyperparameters, key search), never across a campaign.
4. **Measured transfer of campaign experience.** DKG transfers static literature knowledge; GPAM transfers model generality. Whether *experience from attacking one implementation* (a decision ledger) measurably improves attack efficiency on a different implementation — the transfer claim at the heart of KEYSMITH's key-size-invariance argument — has never been measured in either direction.

**Explicitly not novel, and removed from the claim set:** the agent pattern itself; "first agent to run an SCA campaign"; the verifier; the ledger as a concept (DKG's graph is a richer persistent memory than a ledger — KEYSMITH's ledger must justify itself as *experience* memory, distinct from DKG's *literature* memory, or be dropped as a claimed contribution).

---

## 4. Technical architecture (as revised by this report)

The Phase I five-component design stands mechanically; this section records what Phase II changes about each component's *justification*.

1. **Tool layer** — typed wrappers over AISY (dataset, labeling, profiling/attack runs, GE/SR) and SCAAML components, plus SNR / Welch t-test leakage detection, POI window extraction, and — **new, mandatory after Rousselot et al.** — distribution-bias pre-checks and a leakage-verification tool (Asymptotically-Optimal-Distinguisher-style) so the agent can distinguish "GE descending" from "leakage present." Tools return structured JSON; GE curves as numeric arrays.
2. **Model zoo** — MLPbest, ASCAD CNN, ResNet, GPAM-style long-trace transformer, **fine-tuned LLM-backbone distinguisher (per Tower of Babel)**, and a classical template-attack fallback for low-data regimes. GPAM's presence in the zoo is also the control for the "dissolve the decision" hypothesis: where GPAM needs no window/architecture decision, the agent's added value must show up elsewhere or not at all.
3. **Agent core** — LLM with the tool layer, an attack playbook, and the experiment ledger as persistent memory. Its claimed cognitive content is now restricted to the §3 boundary: GE-dynamics diagnosis (with bias cross-examination), architecture/budget decisions, and abort/re-scope judgments. Configuration selection and generic failure diagnosis are **not** claimed — DKG does them.
4. **Budget governor** — the transplanted Bayesian-optimization policy: receives proposed next experiments, scores expected key-rank reduction (expected information gain) per trace/GPU-hour, can veto or reorder; hard caps on traces, GPU-hours, wall-clock, USD per target. This is the component with no prior occupant and therefore the component the evaluation (§5) must isolate.
5. **Verifier** — independent re-derivation of claimed keys from raw traces + ledger (encrypt-and-compare), **extended** with leakage verification (a claimed recovery whose model exploits label bias fails verification even if the key is "correct" on a biased benchmark — the ASCADv2 lesson). Not a novelty claim (DKG verifies keys); a correctness requirement.

Division of labor, unchanged and now load-bearing: the LLM proposes and interprets; networks discriminate; the optimizer rations. Phase II adds: *instruments cross-examine the metrics* (component 1/5 bias tools), because the primary metric is known to lie in some regimes.

---

## 5. Experimental validation

### 5.1 The four-arm ablation (from the directive, B4)

All arms attack identical targets under **identical budgets** (attack traces, profiling traces, GPU-hours, wall-clock, USD), with pre-registered run counts (≥ 10 runs per arm per dataset, matching DKG's standard (b)) and all failures reported.

| Arm | Description | What it isolates |
|---|---|---|
| **A1 — Fixed human-configured pipeline** | Expert-written AISY scripts: ASCAD CNN / MLPbest with literature hyperparameters, fixed POI windows, fixed trace counts. | The artisanal baseline every automation claim must beat. |
| **A2 — Conventional automated DL-SCA pipeline** | AISY random/grid search **plus BO hyperparameter tuning** over the same model zoo and search spaces, GPAM included as a fixed configuration; no cross-experiment adaptation. | The strongest non-agent automation. (Phase I's blueprint compared only against defaults; Phase II raises this arm deliberately — beating a straw pipeline proves nothing post-DKG.) |
| **A3 — LLM-agent orchestration without adaptive diagnosis** | The KEYSMITH agent with the diagnosis loop disabled: it may sequence tools and select configurations from its playbook (DKG-parity behavior), but may not attribute GE stagnation to causes or re-plan on that basis; budget spent in playbook order. | The value of *orchestration alone* — expected to be small, and DKG's results predict it. |
| **A4 — Full adaptive KEYSMITH** | Agent + GE-dynamics diagnosis (with bias cross-examination) + BO budget governor + ledger memory. | The claimed contribution: diagnosis + governed experiment selection. |

Secondary ablations (within A4): minus BO governor (LLM rations by judgment alone); minus ledger (no cross-run memory); minus bias tools (tests whether the Rousselot failure mode actually bites).

### 5.2 Benchmarks and baselines

- **ASCAD fixed-key and variable-key** (AES-128, first-order masked software AES, ATMega8515; 50k/10k and 200k/100k profiling/attack traces, 700/1400 samples) (a). Baselines: published ASCAD CNN results; AISY reproductions.
- **ASCADv2** (AES-128, higher-order masked + shuffled) (b) — included *because* of the false-positive history: it is the bias-trap test case, and arms are scored on leakage-verified recovery only.
- **DPA Contest v4** (AES-256) (a) and **AES_HD / AES_RD** (AES-256, FPGA) (a) for the 256 leg.
- **CHES 2025 Challenge set** (AES-128) (b) as a held-out generalization target.
- Transfer protocol: policy/ledger frozen after the first dataset family; efficiency delta on the second family is the transfer measurement (§3, item 4).

### 5.3 Metrics

Primary: **guessing entropy / key rank vs attack traces** (traces-to-rank-0), **success rate** at budget exhaustion. Budget metrics: profiling traces consumed, total GPU-hours, USD, **number of experiments run** (the governor's efficiency claim lives or dies here). **Decision quality** (the metric no prior system reports, and the one this research programme exists to produce): per-decision scoring against a post-hoc oracle — for each agent decision, whether the chosen experiment was within a stated regret bound of the best experiment identifiable in hindsight (full-information replay over the ledger); plus diagnosis accuracy on injected failure modes (synthetic desync, trace truncation, masking-order change, biased-label trap) where ground truth is known by construction. **Reproducibility:** variance of traces-to-rank-0 across the ≥ 10 runs; fraction of runs whose ledger fully replays to the same recovered key under the verifier.

### 5.4 The central question, restated as the test

Not "can the agent recover keys" — A1 already can. The claim under test is: **at matched budgets, A4 reaches rank 0 with fewer traces / fewer experiments / less compute than A2, and the margin is attributable (via A3 and the secondary ablations) to diagnosis and governed selection, not to orchestration or to the model zoo.** Pre-registered falsification: if A4's traces-to-rank-0 is not statistically better than A2's on at least one of ASCAD-fixed and DPAv4, the campaign-cognition claim is falsified (carried over from Phase I's blueprint, unchanged — it was the right criterion).

---

## 6. Kill conditions

Any one of these, evidenced, invalidates the (revised) KEYSMITH hypothesis:

1. **A2 parity.** The BO-tuned automated pipeline (A2) matches A4 at matched budgets on the primary benchmarks. The cognition claim dies; what remains is a wrapper around AISY — Phase I's own stated kill condition, now aimed at a stronger baseline.
2. **A3 parity.** The non-diagnosing agent (A3) matches A4. Then diagnosis — the surviving novelty core — contributes nothing measurable, and KEYSMITH reduces to DKG-for-DL, a port, not a contribution.
3. **Governor null.** Removing the BO governor (secondary ablation) does not degrade efficiency. Then the one component with no prior occupant is decorative.
4. **Diagnosis at chance.** On injected failure modes with known ground truth, the agent's cause attribution is not significantly above chance (or above a symptom→action lookup of DKG's type). The GE-diagnosis claim dies regardless of end-to-end results.
5. **Bias capture.** The agent declares recoveries that fail leakage verification (the ASCADv2 trap) at a rate comparable to an unguarded pipeline — i.e., its GE reading is as gullible as the metric it reads.
6. **Transfer null or negative.** Ledger experience from one dataset family does not improve (or degrades) efficiency on another. The key-size-invariance / campaign-experience claim — KEYSMITH's reason to span 128/192/256 — dies; a per-target agent remains, which DKG already is.
7. **Prior-art kill (standing).** Publication, before or during the work, of an agent system exercising campaign control over profiled DL-SCA with budget allocation. The collision half-life in this area is months (two colliders appeared in the ~5 months before Phase I); this condition is not hypothetical.

---

## 7. Feasibility

### 7.1 The AES-192 dataset finding (verified, with method)

**No standard public side-channel trace dataset for AES-192 exists in the searched record.** Method (c, from searches run for this report): targeted searches for AES-192 trace datasets across the web, dataset venues (Zenodo, Hugging Face), and the DL-SCA literature returned **zero** AES-192 sets; every public benchmark located is AES-128 or AES-256. A 2025 survey of "over 10 widely used" AES SCA datasets (MDPI, 2025) (a) likewise covers only 128/256 sets. The public inventory:

| Key size | Public datasets (verified) |
|---|---|
| AES-128 | ASCAD fixed/variable (a); ASCADv2 (b); CHES 2025 Challenge set (b); eShard (masked; used by Tower of Babel) (b); AES-SPM CW303 captures (Zenodo, Nov 2026) (b); DKG's five non-profiled AES cases (smartcard/FPGA/MCU; key size unstated, AES default 128) (b) |
| AES-192 | **None found.** |
| AES-256 | DPA Contest v4 / v4.2 (a); AES_HD, AES_RD (FPGA) (a); RP2350 challenge traces (Phase I record: full AES-256 recovery from a hardened RP2350, Nov 2026 (b); public release of the trace set itself unverified) |

**Consequence, stated plainly:** uniform empirical validation across AES-128/192/256 is **not currently possible** and must not be claimed. The 128 and 256 legs are fully supported by public data; the 192 leg requires either a capture campaign (below) or an explicitly labeled simulation study. This confirms Phase I's gap note and its feasibility discount — Phase I was right about the gap; it was wrong about the neighborhood.

### 7.2 Phased research proposal (B3)

- **Stage 1 — Reproduce baselines.** AISY CNN/MLPbest on ASCAD fixed (byte-level and full-key) and one DPAv4 byte; GPAM tutorial attack via SCAAML. Pin versions; these numbers are arms A1/A2's foundation. *Requirements:* public datasets (above); one commodity GPU; ~days. (Phase I Stage 0, unchanged.)
- **Stage 2 — Autonomous campaign management.** Tool layer + agent loop + ledger + verifier on ASCAD fixed-key end-to-end. Success criterion: rank 0 on all bytes within 2× the Stage-1 expert trace budget, decisions logged, failures reported.
- **Stage 3 — Agent vs automated pipelines.** The §5 four-arm ablation at matched budgets on ASCAD fixed/variable + DPAv4. This is the paper's evidentiary core and its most expensive stage: ≥ 10 runs × 4 arms × 3 datasets of GPU training; budget in the tens-to-low-hundreds of GPU-hours (c, estimate from ASCAD-scale training costs), plus LLM API cost per campaign (DKG's mean 343K tokens/run (b) is the only published cost anchor for agent-run SCA; DL campaigns will run more rounds).
- **Stage 4 — Transfer.** Freeze policy + ledger schema after Stage 3's first family; measure efficiency delta on the second family (ASCAD→DPAv4 and reverse), plus the CHES 2025 held-out set. Transfer is reported as a measured result, never assumed.
- **Stage 5 — AES-192 feasibility and data requirements.** Two honest options: (i) **Capture campaign** — ChipWhisperer-class hardware (CW308/STM32F or CW305 FPGA with an AES-192 core), a masked and an unmasked AES-192 implementation, ≥ 200k profiling + 100k attack traces to ASCAD-variable standards; days-to-weeks of lab work plus hardware cost; the resulting dataset is itself a publishable artifact (it would be the first public AES-192 set). (ii) **Labeled simulation** — simulated-leakage transfer study, explicitly labeled, making no physical claim. Option (i) is the only route to a uniform 128/192/256 empirical claim.

### 7.3 Skills and risks

Skills: DL-SCA practice (profiling methodology, GE statistics, the bias literature), LLM-agent engineering (tool design, ledger/verifier discipline), experimental statistics (pre-registration, matched-budget design). Principal risks, in order: (1) the collision half-life (§6.7) — the narrowed gap can close while the work runs; (2) agent reliability over long campaigns (drift, repeated failed configurations) — mitigated, not solved, by ledger + governor + caps; (3) the A2 baseline is strong — AISY search + BO tuning + GPAM is a serious opponent, and an honest null result is a live possibility the programme must be willing to publish.

---

## 8. Publication potential

**Contribution after revision (c):** the first controlled study of *adaptive campaign control for profiled DL-SCA* — not "an agent that does SCA" (published, twice, in 2026) but a measurement of whether diagnosis-driven, budget-governed experiment selection beats the strongest conventional automation at matched budgets, with decision-quality metrics and a failure-mode taxonomy for agent-run DL-SCA. DKG (b) proves the audience exists and sets the methodological bar (multi-run, ablated, cost-accounted); CryptanalysisBench (Phase I record) proves the field rewards measurement over demonstration.

**Audience:** the SCA evaluation community — TCHES/CHES first, with HOST/DATE as alternates; the same evaluation laboratories and certification bodies DKG names as its users; secondarily the AutoML/agents community, for whom the decision-quality-under-budget framing is the exportable part. The Stage-5 AES-192 dataset, if captured, is an independent artifact contribution citable on its own.

**Negative-result value:** if A4 ≈ A2, the paper becomes "campaign cognition does not beat tuned automation for DL-SCA, and here is the taxonomy of where the agent's decisions went wrong" — publishable in the same venues, and the outcome the falsification criteria were designed to make legible. A programme that can only publish its success is not running the experiment in §5.

---

## 9. Revised scoring (JEV Novelty Gate; weights: novelty .30, coherence .20, feasibility .20, redundancy-safety .15, evidence .15)

| Dimension | Phase I | **Revised** | Basis for the revised score |
|---|---|---|---|
| Novelty | 0.70 | **0.52** | Two direct collisions on the headline mechanism (agent-orchestrated SCA with failure diagnosis: ePrint 2026/1085, DKG 2026/2838, both (b), both predating Phase I). Surviving novelty is a sub-domain transfer (DL profiling campaigns) plus one unoccupied component (campaign-level budget governor). Real, but a fraction of the original claim — and below the gate's 0.60 novelty floor. |
| Coherence | 0.80 | **0.74** | The architecture remains one idea at every layer, and Phase II strengthened two joints (bias cross-examination in the tool/verifier path; the governor as the isolated claim). Discounted because the design must now be argued *against* a published alternative memory architecture (DKG's literature KG vs KEYSMITH's experience ledger) rather than in a vacuum, and one formerly load-bearing component (verifier) turned out to be standard practice. |
| Feasibility | 0.72 | **0.66** | Data and frameworks for the 128/256 legs confirmed public and reproducible (a). Discounted further than Phase I because the evaluation burden is now honestly priced: DKG sets a 10-run, ablated, cost-accounted standard; the ASCADv2 result adds a mandatory leakage-verification stage; AES-192 remains blocked on a capture campaign; agent reliability over long campaigns is still unmeasured. |
| Redundancy-safety | 0.78 | **0.55** | The concept space is occupied at the genus level by two 2026 systems with the same verbs (orchestrate, diagnose, recover). Safety now rests entirely on the DL-profiling + budget-governor narrowing surviving contact with the literature — one more 2026-style preprint in the profiled direction closes it. Below the gate's 0.60 floor. |
| Evidence | 0.70 | **0.62** | Indirect evidence strengthened and weakened simultaneously: agent-run SCA demonstrably works (DKG 97.5% SR (b); 2026/1085 full-key extraction (b)) — but it evidences the *competitors'* claims, not KEYSMITH's narrowed one. Direct evidence that agent control beats tuned DL automation remains zero, and one new piece of negative evidence (GE curves can certify leakage that isn't there (b)) cuts at the design's core sensor. |

**Weighted score: 0.30(0.52) + 0.20(0.74) + 0.20(0.66) + 0.15(0.55) + 0.15(0.62) = 0.156 + 0.148 + 0.132 + 0.0825 + 0.093 = 0.612.**

The candidate **fails the gate as currently framed**: weighted mean 0.612 < 0.65 bar, novelty 0.52 < 0.60 floor, redundancy-safety 0.55 < 0.60 floor. Under engine discipline this is a HELD disposition with named mechanisms — which is precisely what makes it eligible for a bounded adjustment rather than the trash can.

---

## 10. Next research decision: **REVISE**

**Revise — a scope (role) adjustment, then re-gate from scratch.** Not *advance*: the current framing ("an LLM agent that runs the whole side-channel attack") would be desk-rejected against DKG and ePrint 2026/1085, and proceeding on Phase I's scores would repeat the error that produced them — a collision check that searched the candidate's own vocabulary. Not *discard*: the surviving gap (§3, items 1–4) is real, precisely bounded, and attached to a well-posed falsifiable experiment (§5) whose negative outcome is also publishable (§8). Not merely *hold*: the failing dimensions have named mechanisms, which is the engine's trigger condition for adjustment rather than waiting.

**The revision, specified:**
1. **Re-scope the claim** from agent-orchestrated SCA to *adaptive campaign control for profiled DL-SCA*: GE-dynamics diagnosis (with bias cross-examination), architecture and trace-budget decisions, optimizer-governed experiment selection — evaluated on decision quality at matched budgets.
2. **Rebuild the related-work section** around DKG and ePrint 2026/1085 as the systems to differentiate from, with the §3 boundary as the differentiation, stated in their vocabulary as well as KEYSMITH's.
3. **Raise the baseline**: arm A2 becomes AISY search + BO tuning + GPAM (not framework defaults), and the model zoo gains the LLM-backbone distinguisher.
4. **Add the leakage-verification stage** (bias pre-checks; AOD-style verification) to the tool layer and verifier — a design change forced by evidence, recorded as such.
5. **Restrict key-size claims** to AES-128/256 until Stage 5 produces AES-192 data; "192" appears in the paper only inside the feasibility section.
6. **Re-gate from scratch** under the revised framing — no Phase I or Phase II score carries over, per the recursion rule. The adjustment consumes one of the candidate's three bounded adjustments; its trigger mechanism (collision-check vocabulary failure → two missed colliders → novelty overstatement) is recorded here in full.

---

## FUSION NOTES (evidence only — no integration assumed)

*Relevant to Workstream C: whether an autonomous SCA research agent could meaningfully evaluate, compare, and incorporate interpretable synthesized analytical components of the kind a program-synthesis engine (GLASSBOX) produces.*

- **Structured analytical knowledge measurably improves an SCA agent's decisions.** DKG's ablation is the cleanest evidence in the record: same tools, same corpus, same backbone — organizing SCA knowledge as a typed graph (configuration components + diagnostic strategies) instead of text retrieval raised end-to-end SR from 68.8% to 97.5% and cut cost on every efficiency metric (b). An agent *can* consume structured analytical components, and the consumption is ablatable — the precondition for ever testing whether *synthesized* components help.
- **Agents already incorporate external analytical components when they are tool-shaped.** The 2026/1085 agent's winning method (Zero-State Differential Power Isolation) is a human-authored technique (Wang et al.) selected and deployed by the agent at runtime (b). DKG's tools are likewise human-authored analytical components (CPA, alignment, key search) that the agent composes (b). The interface that works in the record is: component = typed tool with measurable output.
- **The plausible interface point is specific, and narrow.** In a DL-SCA stack, a synthesized interpretable component would enter as a *candidate leakage model, POI statistic, or distinguisher program* inside the tool layer — the same slot occupied today by SNR/t-test statistics and template models (c, inference from the architectures in §2). That is a different attack family from GLASSBOX's native ground (mathematical distinguishers for reduced-round ciphers): nothing in the record shows a synthesized *cipher-level* distinguisher being consumed by a *physical-attack* agent, and the information pathway (ciphertext-pair statistics → trace leakage) was already judged thin in Phase I's seed-15 triage (c).
- **Evaluation would need its own ablation.** By the DKG precedent, the only credible test is agent ± synthesized components at matched budgets, with the components' contribution isolated — the same discipline as §5's arms. Absent that experiment, any fusion claim is (d), an untested hypothesis, and this report makes none.
