# RUN REPORT — AI "De-Encryption" of AES-128/192/256: Academic Research Fusion

**Run ID:** 2026-12-04-ai-aes-cryptanalysis
**Date:** 2026-12-04
**Method:** the research agent (exploration) × the synthesis agent (synthesis) × the scoring gate
**Commission:** Academic research fusion for a proof-of-concept paper on an AI de-encryption skill/application targeting AES with 128-, 192-, and 256-bit keys. Test run of the research team, with Darell's additional direction: *go deep into research study and fusion.*
**Mode:** Read-only against the world. Nothing published, installed, or built.

---

## 0. The honesty spine (read first)

The commission's plain-language framing — "AI de-encryption of AES" — contains a premise the literature falsifies, and the engine's job is to say so before it says anything else:

> **No credible published result, classical or ML-based, recovers full AES-128/192/256 keys from ciphertext alone at anything like feasible cost, and no AI result changes that.** The best single-key attack on full AES remains the 2011 biclique attack (Bogdanov, Khovratovich & Rechberger, ASIACRYPT 2011) at 2^126.1 / 2^189.7 / 2^254.4 operations for AES-128/192/256 — a factor of ~4 over brute force, with data requirements that make it purely theoretical. A verified-results review of the 2025–2026 AI-cryptanalysis literature (Parallect AI Research, updated Dec 2026) confirms: *no publicly disclosed AI-assisted result in that window constitutes a practical break of any deployed primitive.* The strongest AI result against AES mathematics to date — Anthropic's July 2026 "Möbius Bridge" — improves an attack on **7 of AES-128's 10 rounds**, is 200–800× faster than the previous (2013) best *for that reduced-round target*, and still needs ~2^105 chosen plaintexts. Full AES was untouched, and Anthropic says so itself.

Two premise failures were therefore banked at seeding (Section 4). Everything the engine synthesized lives on the ground where ML has *demonstrated* signal:

- **(a) Physical key recovery** — deep-learning side-channel analysis recovers real AES keys from real implementations (masked AES-128 in the ASCAD benchmark; AES-256 in DPA Contest v4; a full AES-256 key from a hardened RP2350 implementation in Nov 2026). This is de-encryption of actual devices, at all three key sizes in principle — and it is the only sense in which "AI recovers AES keys" is a true sentence today.
- **(b) Reduced-round mathematics** — neural distinguishers (Gohr, CRYPTO 2019, and the literature it seeded) and ML-assisted trail search produce real, measured advantages against *reduced-round* ciphers and reduced-round AES settings, never full AES.
- **(c) Workflow automation** — as of July 2026, LLM agents demonstrably run cryptanalysis campaigns (Anthropic's harness; CryptanalysisBench measurements). The open ground is pointing that capability at the physical attack stack and at AES's key schedule — which is where the surviving candidates live.

---

## 1. Literature study (the deep leg)

Five standing sources were worked for each fertile area — arXiv, Semantic Scholar, DBLP-verifiable venue records, Papers with Code / GitHub implementations, and proceedings (CRYPTO, EUROCRYPT, ASIACRYPT, CHES/TCHES, FSE/ToSC, DATE, Inscrypt). Citation trails were followed forward from the three anchor lines (Gohr's neural distinguishers; the ASCAD deep-learning SCA line; automated/ML trail search) via Semantic Scholar citation records and backward through their reference lists. All dates below are original-publication dates (arXiv v1 where applicable).

### 1.1 Anchor works — read, with method / attack model / rounds / key size / numbers

**Neural distinguishers and classical cryptanalysis**

| Work | Method | Attack model | Target & rounds | Key size | Reported numbers |
|---|---|---|---|---|---|
| Gohr, CRYPTO 2019 (ePrint 2019/037) | Deep ResNet distinguisher on ciphertext pairs with fixed input difference; Bayesian-optimization key-search policy | Chosen-plaintext differential | Speck32/64, distinguishers 5–9 rounds; key recovery at 11 rounds (of 22) | 64-bit (Speck) | 9-round distinguisher mean key rank ~5× lower than full-DDT classical distinguisher; 11-round key recovery ≈ 2^38 time, ≈ 2^14.5 chosen pairs; remaining security ≈ 38 bits |
| Benamira, Gerault, Peyrin, Tan, EUROCRYPT 2021 | Interpretability analysis; classical reconstruction | Same as Gohr | Speck32/64 | 64-bit | Neural distinguisher shown to rely on ciphertext-pair differential distribution + penultimate/antepenultimate-round distributions; network ≈ learned DDT approximation; hand-built classical distinguisher matches NN accuracy and efficiency |
| Bao et al., ASIACRYPT 2022 | Enhanced differential-neural cryptanalysis (neutral-bit improvements) | Chosen-plaintext | Speck32/64, 12–13 rounds; Simon32/64 comparisons | 64-bit | First practical 13-round attack; improved 12-round attack — gains came from improving the *classical* component (neutral bits) |
| Baksi, Breier, Dong, Chen, DATE 2021 | ML-assisted distinguishers simulating all-in-one differentials for non-Markov ciphers | Differential | Lightweight ciphers | various | Reduces distinguisher-finding complexity; Gohr cited ~60 times on Semantic Scholar with 6 highly influential citations |
| AutoND — Bellini et al., FSE 2024 (ePrint 2023) | Fully automated ND training: dilated-conv architecture + evolutionary search over input differences | Differential, single-key and related-key variants | Multiple ciphers incl. Simon, Simeck, Aradi | various | Cipher-agnostic pipeline matches dedicated literature with no cryptographer input beyond the cipher implementation; open-source descendants on GitHub (`differentialdistinguisher/AutoND_New`) |
| Yuan & Wang, ePrint 2025/697 | Multi-differential related-key ND; genetic algorithm searches input + key differences | Related-key differential | Simon (10 variants), Simeck (3 variants) | various | Higher RK-ND accuracy than prior SOTA on those families — **no AES instance** |
| Two-difference RK-ND framework, IET Information Security 2024 | Automated 4-step RK-ND training (difference selection, sampling, training, evaluation) | Related-key | Simon, Speck, Simeck, Hight | various | Improves on AutoND under matched conditions — **no AES instance** |
| NeuralCPA — Zhu et al., ePrint 2026/328 | First rigorous DL formulation of the CPA game; score-comparison networks | Chosen-plaintext | Simon, Speck, LEA, Hight, XTEA, TEA, PRESENT, **AES**, Katan (all round-reduced) | various | Distinguishing advantages across the board; attack success rates 51%–76.4% in round-reduced settings |
| Sakagami, Hisai, Yanai (2026) | LLM-based neural distinguishers via prompt design | Differential | Speck32/64 | 64-bit | **Negative result:** LLMs provide *no observable improvement* over ResNet distinguishers; difference choice stops mattering at high rounds for both; XOR-only prompt features help significantly |
| Anthropic Frontier Red Team, "Discovering cryptographic weaknesses with Claude," 28 Jul 2026 | Multi-agent LLM harness (Claude Code-like, Python/Sage, sandboxed workers), semi-autonomous campaigns | Mathematical cryptanalysis (multiple models) | **AES-128 at 7 of 10 rounds** (meet-in-the-middle); HAWK-256 lattice; LEA 13 rounds (practical); Serpent-128 6 rounds | 128-bit (AES) | Möbius Bridge fingerprint removes one 256-guess enumeration stage → 200–800× faster than the 2013 best 7-round attack; still ~2^105 chosen plaintexts; ~$100k API cost per headline result; HAWK key recovery 2^64 → 2^38, scheme withdrawn from NIST process 29 Jul 2026 |
| CryptanalysisBench — Fluri et al. (ETH Zürich SPY Lab et al.), arXiv:2607.18538 (v1 20 Jul 2026) | Benchmark: 191 tasks, 6 primitive families, 3 tiers; attacks must win formal security games | Multiple | NIST-competition primitives + production ciphers | various | Frontier models break 65–86% of Tier 1 (known-broken), 6–12 Tier-2 schemes at full strength, 24–61 scaled-down variants; **novel** results incl. SpoC AEAD design-flaw key recovery and an error found in KINDI's CCA proof; code: github.com/ethz-spylab/cryptanalysis-benchmark |
| Jeong, Park, Moon, Mathematics 2026 | Federated multi-server neural cryptanalysis (Encryption Emulation / Plaintext Recovery models, FCNN + BiLSTM) | Black-box learning | DES, SDES, **AES-128**, SAES, Speck32/64 — reduced rounds | 128-bit (AES) | Federated ≈ centralized accuracy at low round complexity; degrades as rounds grow — reduced-round only |

**Side-channel deep learning (the ASCAD line and its forward trail)**

| Work | Method | Attack model | Target & rounds | Key size | Reported numbers |
|---|---|---|---|---|---|
| Cagli, Dumas, Prouff, CHES 2017 | CNN profiling with data augmentation | Profiled power analysis | AES hardware with jitter countermeasure | 128-bit | Defeats jitter-based countermeasures *without* trace alignment or POI pre-processing — the result that made CNNs the default SCA tool |
| Benadjila, Prouff, Strullu, Cagli, Dumas, J. Cryptographic Engineering 2020 (ASCAD released 2018, ANSSI) | Benchmark datasets + CNN baselines | Profiled SCA, first-order masked software AES | AES on ATMega8515 (8-bit AVR) | **128-bit** | Fixed-key: 50k profiling / 10k attack traces, 700 samples/trace; variable-key: 200k / 100k, 1400 samples. Attack targets first-round S-box output per key byte; key rank / guessing entropy is the metric (raw classification accuracy is meaningless at this SNR) |
| GPAM — Bursztein et al. (Google), CHES 2024 (arXiv:2306.07249, v1 Jun 2023) | Transformer with temporal patchification + multi-task learning on raw full traces | Profiled power analysis, no manual curation | 4 hardened ECDSA implementations + a protected AES implementation | 128-bit (AES) | First DL SCA system generalizing across algorithms/implementations/countermeasures; comparable-to-SOTA on protected AES within a limited budget; code/data: github.com/google/scaaml |
| AISY Framework — AisyLab, TU Delft (2021– ) | Automated DL-SCA pipeline framework (dataset loading, labelling, profiling + attack phases, GE/SR metrics, result database) | Profiled SCA | ASCAD and other public sets | 128-bit | Scripted automation — a human still configures each campaign; no agent, no cross-dataset reasoning |
| Wang, Weng, Ding, Weng, Inscrypt 2026 | Conditional latent diffusion in POI space, key-recovery-aligned classifier guidance | Profiled SCA with tiny profiling sets | ASCADf, ASCADr, CHES 2025 Challenge set | 128-bit | 5,000 real profiling traces → guessing entropy 1 with **362** attack traces (ASCADf), **273** (ASCADr), **732** (CHES 2025) vs 3,168 for an MLP baseline — ~3× reduction |
| SCA of the RP2350 Challenge 2, arXiv Nov 2026 | SCATTER higher-order attack + DL leakage detector | Physical power analysis, real hardware | Raspberry Pi RP2350 "hardened" AES | **256-bit** | **Full AES-256 key recovered**; median ≈ 1.1M traces per byte; first-order leakage visible; DL leakage assessment 90.7% accuracy; up to 10M traces measured |
| DPA Contest v4 dataset (Telecom Paris) | Benchmark dataset (not a paper) | Profiled SCA | AES on FPGA-class target | **256-bit** | 34,000 fixed-key training traces + 1,000 validation / 1,000 attack (per SCAFormer, Entropy 2025 protocol); standard AES-256 DL-SCA benchmark |
| Poudel & Rahimi, arXiv:2508.11817 (2025) | RF/SVM/CNN/ResNet comparison on ASCAD fixed + variable | Profiled SCA (EM traces) | ASCAD AES-128 | 128-bit | CNN reaches key-rank 0 with ≈ 65 attack traces (fixed-key); RF with importance-selected top-100 features reaches rank 0 with ~half the traces of full-feature RF; ResNets best on the large variable-key set |

**Automated trail search and solver tooling**

| Work | Method | Notes / numbers |
|---|---|---|
| Mouha et al. 2011; Sun et al., ASIACRYPT 2014 | MILP automated search for active-S-box bounds and differential/linear trails | The foundation layer: trail search as optimization. Still the baseline every ML method must beat |
| Mixture differentials — Grassi et al., EUROCRYPT 2017; MILP extension (Mathematics 2022) | Automatically deduced mixture-differential properties | 6-round AES secret-key distinguisher → **key recovery on 7-round AES-192** — the strongest reduced-round AES result in this trail, and a key-size-192 data point |
| Bellini, Gerault, Grados, Peyrin, ePrint 2024/1743 (Window Heuristic) | Partial linearization trade-offs; SAT + MILP models | First differential path for 4-round ChaCha with probability > 2^-256; improved Speck trail bounds; outperforms all previous ARX modelling |
| Gholizadeh Shahrbejari, ePrint 2025/2205 (Dec 2025) | ML-guided beam search: gradient-boosting regressor predicts residual error of a nibble-count lower bound; fused into beam scoring | GIFT-64: reproduces SOTA trails exactly with **10–40% fewer expanded nodes** — the clearest published "ML improves trail search" result; SPN-general in principle, **not demonstrated on AES** |
| CLAASP (Bellini et al., ePrint 2023/622 line), TAGADA, CASCADA, CryptoSMT | Automated cipher-analysis toolkits (DAG → solver models) | The classical automation substrate an agent would drive; none has an agent or an ML guide |
| Neural-guided SAT (NeurIPS 2024–2025 workshops; SAT4CryptoBench) | NN predicts critical variable assignments for CDCL branching on cryptographic SAT instances | Up to ~5× speedups reported on hash-collision instances — solver-internal ML, hash targets, not AES trails |

**Fault analysis with ML**

| Work | Method | Attack model | Target | Key size | Numbers |
|---|---|---|---|---|---|
| DLFA — Ou et al., IACR ePrint 2023/021 | NN classification with tailored feature engineering; Integrated-Gradients attribution | Unifies DFA, SFA, SIFA, PFA under one data-driven paradigm | AES on SAKURA-G FPGA (physical evaluation) | 128-bit | Lower data complexity and compute time than classical algebraic solvers; stable under severe injection noise (relaxes fault-precision requirements); IG proves the NN learns genuine leakage, not artifacts |
| Ramezanpour, PhD dissertation, Virginia Tech 2022 | DL-SCA as universal toolbox; FIMA-NN (fault intensity map + NN key distinguisher); SCAUL (unsupervised); SCARL (reinforcement learning) | Power analysis + fault injection, ASIC timing simulation + FPGA | AES, Ascon | 128-bit | FIMA-NN ≈ 10× efficiency over classical FIA; SCAUL/SCARL recover full 128-bit keys with **no profiling device and no training labels** |

**Classical AES results that bound everything (the ceiling)**

| Work | Result |
|---|---|
| Bogdanov, Khovratovich, Rechberger, ASIACRYPT 2011 (Tao & Wu 2015 refinements) | Biclique on **full** AES: 2^126.1 → 2^126.0 (AES-128), 2^189.7 → 2^189.9 (AES-192), 2^254.4 → 2^254.3 (AES-256). Best single-key attacks known. Infeasible |
| Biryukov, Khovratovich, Nikolić, EUROCRYPT 2009 | Related-key boomerang: first full-round attacks on AES-192; AES-256 key recovery 2^99.5 (related-key model, 4 related keys) |
| Dong, Guo, Li, Pham, ToSC 2025 | CP + triangulation related-key differential search; chosen-key distinguishing attacks on **full** AES-192 and AES-256 — the current classical automation frontier for the key schedule |

### 1.2 Coverage notes and gaps found

- **The AES-192 side-channel gap is real.** Public DL-SCA datasets exist for AES-128 (ASCAD, CHES challenges) and AES-256 (DPAv4, RP2350), but no standard public trace dataset for AES-192 was found in any of the five sources. Any candidate claiming uniform 128/192/256 physical coverage inherits a data-collection task for 192. This gap directly discounted KEYSMITH's feasibility score.
- **The neural-distinguisher literature barely touches AES.** The Gohr line lives on Speck/Simon/Simeck/PRESENT (small ARX/Feistel ciphers with weak diffusion). For AES, neural results are confined to reduced-round settings inside multi-cipher studies (NeuralCPA 2026) — AES's wide-trail design is precisely why. Any candidate promising Gohr-style results "on AES" at high rounds is selling a premise failure.
- **Agent cryptanalysis is 6 months old and moving fast.** July 2026 produced both the capability demonstration (Anthropic) and the measurement instrument (CryptanalysisBench). Collision half-life in this area is short; candidates were checked against the record as of this run.

---

## 2. Research-agent seeding (the deep fusion leg)

**18 seeds generated.** Constituent domains: SCA-DL (side-channel ML), ND (neural distinguishers), AGT (LLM agent orchestration), SOLV (MILP/SAT/CP solver tooling), FI-ML (fault-injection ML), KSA (key-schedule / related-key analysis), GEN (generative augmentation), PSYN (program synthesis — distant), ANOM/SSL (anomaly detection & self-supervised learning — distant), RL (reinforcement-learning search control), FED (federated learning — distant).

All three fuzzing branches (Alpha: API/dependency embedding; Beta: workflow re-driving; Gamma: module transplant) were run on the four pairings that reached synthesis; branch choices are recorded in each candidate record (CANDIDATES.md and the engine candidate files).

### 2.1 Seed ledger

| # | Pairing | Outcome |
|---|---|---|
| 1 | AGT × SCA-DL — agent-orchestrated profiling SCA across key sizes | **Survived → KEYSMITH (PASS)** |
| 2 | AGT × SOLV — generic "LLM agent does mathematical cryptanalysis" | **DISCARDED — collision** (Anthropic Mythos harness, Jul 2026, is exactly this, at frontier scale) → re-seeded as #3 |
| 3 | AGT × FI-ML — agent-orchestrated fault campaign (DLFA model selection, injection-parameter search) | Survived; banked (natural Stage-5 extension of KEYSMITH's tool layer; not synthesized this run) |
| 4 | SCA-DL × FI-ML — joint trace+fault posterior fusion | **Survived → TWINLEAK (HELD)** |
| 5 | ND × KSA — related-key neural distinguishers (generic) | **DISCARDED — collision** (Yuan & Wang ePrint 2025/697; IET 2024 two-difference RK-ND) → re-seeded narrowed as #6 |
| 6 | ND × KSA (narrowed) — key-schedule *trajectory* features, AES-192/256 only | **Survived → SCHEDULESCOPE (HELD)** |
| 7 | GEN × SCA-DL — diffusion/generative augmentation of profiling sets | **DISCARDED — collision** (Wang et al., Inscrypt 2026, latent diffusion for profiling SCA, published with strong numbers) |
| 8 | GEN × AGT — agent directs key-recovery-aligned trace augmentation per byte/dataset | Survived; banked (weakest survivor — one step from #7's collision; held back from synthesis) |
| 9 | PSYN × ND — program synthesis of interpretable distinguishers | **Survived → GLASSBOX (PASS)** |
| 10 | ANOM/SSL × SCA-DL — self-supervised/contrastive trace pretraining | **DISCARDED — collision** (CL-SCCA, Cybersecurity 2026, contrastive multi-byte pretraining for collision attacks; SCAUL unsupervised SCA, 2022) |
| 11 | RL × SOLV — RL-guided differential trail search | **DISCARDED — collision** (RL trail search for Ascon; ML-guided beam search, ePrint 2025/2205; neural-guided SAT, NeurIPS 2025) |
| 12 | RL × SCA-DL — RL control of the SCA attack loop | **DISCARDED — collision** (SCARL, Ramezanpour 2022 — RL leakage-model estimation recovering full keys) |
| 13 | LLM × ND — the LLM *is* the distinguisher | **DISCARDED — collision + falsified** (Sakagami et al. 2026 built it; it does not beat a ResNet). Also banked as premise failure PF-2 |
| 14 | AGT × ND — agent/AutoML training of neural distinguishers | **DISCARDED — collision** (AutoND, FSE 2024, already automates ND training end-to-end) |
| 15 | ND × SCA-DL — distinguisher-oracle features fed to trace models | Survived; banked (triage judged the mechanism thin: no clear information pathway from ciphertext-pair statistics to trace leakage) |
| 16 | FI-ML × KSA — DLFA-style classification of *key-schedule* faults, AES-256 | Survived; banked |
| 17 | SCA-DL × KSA — DL profiling of key-expansion leakage in AES-256 implementations | Survived; banked |
| 18 | FED × ND — federated neural cryptanalysis across attacker nodes | **DISCARDED — collision** (Jeong et al., Mathematics 2026, does exactly this, incl. AES-128) |

**Accounting: 18 seeds → 9 discarded on collision (2, 5, 7, 10, 11, 12, 13, 14, 18) → 9 survived → 4 synthesized (1, 4, 6, 9) → 2 gate PASS, 2 gate HELD → 5 survivors banked for future runs (3, 8, 15, 16, 17).**

### 2.2 Collision discipline notes

- Seed 2 is the instructive kill. "LLM agent runs cryptanalysis" was a novel sentence in 2024; after July 2026 it is Anthropic's published research programme with ~$100k-per-result budgets and a companion benchmark. The engine does not file ideas whose headline already happened. What survived is the *transfer*: the same agent pattern onto the physical stack (seed 1) and the fault stack (seed 3), where no agent integration exists in the record.
- Seed 5 → 6 is the model re-seed: the generic mechanism (RK-ND) exists, so the seed died; the narrowed mechanism (schedule-trajectory features, AES-192/256) was re-seeded with the narrowing recorded in the candidate's collision check, per engine rules.
- Seeds 11/12 show the RL space is already occupied in both directions (search control and attack control). Noted for future runs: do not re-seed RL pairings in this problem area without new evidence.

---

## 3. Synthesis and gate outcomes

Full five-deliverable syntheses and per-dimension score bases: **CANDIDATES.md** (generated from the engine records; canonical records held in the local run archive).

| Candidate | Novelty (.30) | Coherence (.20) | Feasibility (.20) | Redundancy-safety (.15) | Evidence (.15) | Weighted | Verdict |
|---|---|---|---|---|---|---|---|
| **KEYSMITH** — agent-orchestrated DL-SCA across AES-128/192/256 | 0.70 | 0.80 | 0.72 | 0.78 | 0.70 | **0.736** | **PASS** |
| **GLASSBOX** — program synthesis of interpretable reduced-round AES distinguishers | 0.85 | 0.66 | 0.55 | 0.85 | 0.50 | **0.700** | **PASS** |
| TWINLEAK — trace+fault posterior fusion | 0.66 | 0.70 | 0.55 | 0.70 | 0.50 | 0.628 | HELD — weighted mean below bar; feasibility + evidence are the weak dimensions (no paired trace+fault dataset exists; channel error-correlation unmeasured) |
| SCHEDULESCOPE — schedule-trajectory RK neural distinguisher for AES-192/256 | 0.80 | 0.70 | 0.45 | 0.66 | 0.45 | 0.636 | HELD — weighted mean below bar; feasibility + evidence (usable AES-256 RK differentials are vanishingly sparse beyond ~7 rounds; neural evidence exists only for near-linear lightweight schedules) |

**Recursion note.** Both HELD candidates fail with named mechanisms, so both are eligible for bounded adjustment if Darell commissions it: TWINLEAK's mechanism is a missing dataset (a *role* adjustment exists — demote the paired-collection claim to a simulated-pairing first study with the physical pairing as Stage 2); SCHEDULESCOPE's mechanism is phenomenon sparsity (a *parameter* adjustment exists — cap targets at 5–7 rounds where the classical comparator itself operates). Neither adjustment was applied in this run: the commission was a test run ending at a paper blueprint, and re-gating belongs to the next cycle if he wants it. No premise failures occurred among synthesized candidates (the premise failures were caught at seeding, Section 4).

---

## 4. Premise failures banked (falsifications, per engine rules)

**PF-1 — "AI recovers full AES-128/192/256 keys from ciphertext alone."**
*Status: falsified at seeding; any candidate on this premise dies on arrival.*
Mechanism, in numbers: (i) after 25 years of public cryptanalysis the best single-key full-round attack is biclique at 2^126.1/2^189.7/2^254.4 (ASIACRYPT 2011, marginally refined 2015) — a ~4× speedup over brute force with infeasible data requirements; (ii) no ML method has improved any full-round AES bound by any amount in the published record; (iii) the strongest 2026 AI result on AES mathematics reaches 7 of 10 rounds at ~2^105 chosen plaintexts (Anthropic, Jul 2026); (iv) an independent verified-results review of Jan 2025–Nov 2026 AI cryptanalysis (Parallect) finds zero practical breaks of deployed primitives; (v) Grover's algorithm bounds even an ideal quantum adversary at 2^64/2^96/2^128 — and no ML result is a quantum result. The gap is not a tooling gap; it is the cipher's design margin doing exactly what it was designed to do.

**PF-2 — "An LLM can serve as the neural distinguisher itself."**
*Status: falsified in the literature (Sakagami, Hisai, Yanai, 2026).*
Mechanism: prompted LLM distinguishers on Speck32/64 show no observable improvement over Gohr's ResNet; at higher rounds the choice of input difference stops mattering for both. Design consequence recorded for all future runs in this area: **LLMs are assigned the orchestration/judgment role; networks do the discriminating; optimizers do the budget arithmetic.** KEYSMITH's architecture is built on exactly this role assignment.

---

## 5. What the run recommends

The paper blueprint (PAPER-BLUEPRINT.md) is built on **KEYSMITH** — the strongest gate-passer (0.736) and the candidate that matches the commission's "skill/application" framing: an agent that carries the de-encryption skill across AES-128/192/256 *implementations*, with an honest scope statement that never confuses breaking an implementation with breaking the cipher. GLASSBOX (0.700) is the natural second paper — higher novelty, higher risk, with a cheap kill-point (Speck validation) that should be run before any AES claim is attempted.

Nothing in this run authorizes a build. Both PASS candidates stop at Darell's desk per the engine's authority boundary.
