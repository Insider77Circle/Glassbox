# PHASE II — ADVERSARIAL NOVELTY VERIFICATION: GLASSBOX

**Workstream:** A (Redstorm Research Directive, Phase II)
**Subject:** GLASSBOX (`glassbox-synth-distinguisher`) — program synthesis of interpretable reduced-round AES distinguishers
**Phase I disposition:** PASS, weighted 0.700, novelty 0.85
**Phase II stance:** The original scores are *not* defended. This report is the work of a researcher trying to demonstrate GLASSBOX has already been done.
**Mode:** Research and analysis only. Nothing built, published, or deployed.

**Evidence labels used throughout:** **[E]** established published result · **[P]** preprint / unverified result · **[I]** this report's synthesis or inference · **[H]** untested research hypothesis. Dates are original-publication dates (arXiv/ePrint v1 or proceedings), never repost dates.

---

## 1. Novelty verdict

**PARTIALLY NOVEL.**

The Phase I novelty claim, as stated — "no program-synthesis distinguisher construction exists in the searched record; the artifact class (readable distinguisher program with certified advantage) is produced by no existing tool" — **does not survive**. Machine-constructed interpretable distinguishers exist in at least four independent lines of work, one of them a decade old, and one of them (Yuan et al., ToSC 2026) is an *algorithmic* construction of a transparent-form distinguisher out of the neural-cryptanalysis line itself, at comparable accuracy to the network. Any version of GLASSBOX pitched as "the first machine-made interpretable distinguisher" is rediscovered work.

What survives is narrower and, in the searched record, still unoccupied: **enumerative synthesis over a domain-specific language of cryptanalytic *statistics* (DDT lookups, truncated-difference counters, partial-decryption projections), scored by certified empirical distinguishing advantage under an explicit program-complexity penalty, with a neural distinguisher used only as an existence oracle and disagreement miner — targeted at an SPN (AES), where the representation that makes the existing extraction method work (sparse Fourier/parity structure) is not the natural statistic family.** That specific mechanism — synthesis-from-statistics rather than extraction-from-a-network or evolution-over-byte-ops — has no occupant found. But it is a delta inside a populated field, not a new field, and the Phase I scores (novelty 0.85, redundancy-safety 0.85) priced it as a new field. Revised weighted score: **0.595** (Section 9) — below the engine's 0.65 pass bar.

---

## 2. Closest prior art

Ordered by damage to the Phase I claim.

### 2.1 Yuan, Wu, Zhang & Wu — "Fourier Analysis of Neural Distinguishers," ToSC 2026(1):441–467 (received 2025-09-01; published 2026-03-16) — the strongest invalidation attempt

- **[E]** Using a Goldreich–Levin-based method, the authors extract the significant Fourier coefficients of a trained neural distinguisher and *build a new distinguisher* from them: in their words, "this reconstructed distinguisher not only has a transparent algebraic form but also achieves accuracy comparable to the original neural network."
- **[E]** They further show the network "not only learned the optimal DL distinguishers found using the existing MILP/MIQCP model, but also discovered even superior ones" — i.e., the interpretable reconstruction can *exceed* the best solver-found classical distinguisher.
- **Overlap with GLASSBOX:** This occupies the exact conceptual cell Phase I claimed was empty: an algorithmic (not hand-built, pace Benamira) route from the neural-distinguisher line to an interpretable distinguisher artifact, with the network in the loop during construction. GLASSBOX's "Auditor" component (extract the implied statistic, state what the program *is*) is substantially anticipated by this work's reconstruction step.
- **Where it does not reach:** The representation is Fourier/parity terms over ciphertext-pair bits — the right statistic family for ARX differential-linear structure (their targets are Speck-family/ARX distinguishers). It is *extraction from a trained network* (the network is the source of the artifact), not synthesis over a DSL of statistical primitives with a minimality objective; there is no disagreement-driven search for missing primitives, and no AES/SPN result. Whether AES distinguishing functions admit comparably compact reconstructions in *any* representation is precisely what Yuan et al. do not test.
- Source: https://tosc.iacr.org/index.php/ToSC/article/view/12792 · DOI 10.46586/tosc.v2026.i1.441-467

### 2.2 The EACirc line — evolved distinguisher *programs*, 2013–2016

- **[E]** Švenda, Ukrop & Matyáš, "Towards cryptographic function distinguishers with evolutionary circuits," SECRYPT 2013: genetic programming evolves software circuits — layered programs over byte operations — whose fitness is their success rate as a *random distinguisher* separating a cipher's output from true-random data. Open-source tool (EACirc).
- **[E]** Sýs, Švenda, Ukrop & Matyáš, "Constructing empirical tests of randomness," SECRYPT 2014: generalises the framework with a statistical (goodness-of-fit) interpretation; targets include eSTREAM candidates and SHA-3 candidates.
- **[E]** Kubíček, Novotný, Švenda & Ukrop, "New results on reduced-round Tiny Encryption Algorithm using genetic programming," *Infocommunications Journal* VIII(1), 2016 (SantaCrypt 2015): EACirc circuits as distinguishers for reduced-round TEA (up to 4 rounds), compared against statistical batteries and against the earlier GA-mask approach of Hernández et al.
- **[E]** The EACirc authors' own assessment (SECRYPT 2014 slides) lists the approach's weaknesses as "weaker than NIST STS, Diehard" (v1) and "**unclear interpretation of results**."
- **Overlap:** The artifact class — a small, executable, machine-constructed program that *is* a distinguisher — was built and published a decade before GLASSBOX. Phase I's collision search (six queries, including "genetic programming evolved distinguisher block cipher") failed to surface this line; that is a Phase I search failure, recorded here as such.
- **Where it does not reach:** Attack model is randomness testing of output streams (no chosen input differences, no differential structure, no key-recovery pathway); fitness is raw success rate, not certified advantage with confidence intervals; primitives are generic byte operations, not cryptanalytic statistics; no neural oracle, no complexity/minimality pressure toward a *named* statistic; and by the authors' own account the circuits' cryptanalytic meaning is unclear — they are programs, but not explanations.
- Sources: https://crocs.fi.muni.cz/_media/publications/pdf/2013-secrypt-svenda.pdf · https://crocs.fi.muni.cz/_media/public/research/eacirc/papers/2014-secrypt-sys.pdf · https://crocs.fi.muni.cz/_media/public/research/eacirc/papers/2015_mkb.pdf

### 2.3 Automated classical distinguisher discovery for AES itself — the goal is already occupied by solver-based deduction

- **[E]** Grassi et al., EUROCRYPT 2017 (the "multiple-of-8" property) and Grassi, "Mixture Differential Cryptanalysis," ToSC 2018(2):133–160: the first secret-key distinguisher for 5-round AES, an exact (probability-1) structural property — interpretable by construction.
- **[E]** Qiao, Cheng & Ou, "A New Mixture Differential Cryptanalysis on Round-Reduced AES," *Mathematics* 10(24):4736, Dec 2022: mixture-differential properties "automatically deduced from a MILP-based model," extended to key recovery on 6-round AES-128 and the first 7-round AES-192 key recovery in this line.
- **[E]** Qiao, Zhang, Niu & Zhu, "The Exchange Attack and the Mixture Differential Attack Revisited: From the Perspective of Automatic Evaluation," *Chinese Journal of Electronics* 33(1):19–29, 2024: an automatic MILP tool that searches for mixture-differential distinguishers for general aligned constructions, "automatically produce[s] 4- to 6-round mixture differential distinguishers" for AES, and *proves no such distinguisher exists for ≥7 rounds* in the S-box/MixColumns-independent model.
- **[E]** Bao, Guo & List, "Extended Truncated-differential Distinguishers on Round-reduced AES," ToSC 2020(3):197–261 (ePrint 2019/622): interpretable truncated-differential distinguishers over 4–5 rounds, a 6-round distinguisher, key recovery on 6-round AES — all supported by Small-AES implementations.
- **Overlap:** "Automated discovery of interpretable reduced-round AES distinguishers" — GLASSBOX's stated goal — is an occupied research area with strong results, including *exact* distinguishers at exactly GLASSBOX's target rounds (4–6). Any GLASSBOX AES experiment that merely "finds a distinguisher for 4–5-round AES" reproduces known results with a weaker (empirical, approximate) artifact.
- **Where it does not reach:** These methods *deduce* properties from cipher structure via solvers; they do not learn statistics from data, cannot express key-dependent or DDT-shaped empirical statistics outside their structural families, and say nothing about what a neural distinguisher computes. The space of *empirical* statistics at 4–5 rounds is larger than the structural families — whether it contains anything useful is open (Section 3).
- Sources: https://doi.org/10.13154/tosc.v2018.i2.133-160 · https://www.mdpi.com/2227-7390/10/24/4736 · https://doi.org/10.23919/cje.2023.00.008 · https://doi.org/10.13154/tosc.v2020.i3.197-261

### 2.4 Zhang, Yao, Shi, Chai, Guo & Wang — "Neural-Inspired Advances in Integral Cryptanalysis," ePrint 2025/852; EUROCRYPT 2026 (LNCS 16546, pp. 451–481)

- **[E]** Neural networks learn integral features; "integral distinguishers identified by neural networks, whose underlying non-random features are successfully interpreted through Boolean function analysis, are translated into classical forms," improving SKINNY key-recovery records (16-round SKINNY-n-n, +2 rounds over prior best in the single-tweakey setting). Code public (github.com/CryptAnalystDesigner/skinny-automatic-and-AI-analysis).
- **Overlap:** The pipeline *NN discovers → interpretation → classical interpretable distinguisher → better attack* is demonstrated end-to-end, at a top venue, in the integral setting — including the claim that NN-found distinguishers beat what automated search models find. This is GLASSBOX's Beta-branch workflow (probe network → hypothesise statistic → build classical distinguisher), executed by humans with Boolean analysis in place of a synthesizer, and it produced publishable cryptanalytic advances, not just an artifact.
- **Where it does not reach:** Integral (not differential) properties; SKINNY (not AES); the translation step is analyst-driven Boolean analysis, not a search over a program space with an advantage objective.
- Source: https://eprint.iacr.org/2025/852

### 2.5 Rakotonirina & Ambrona (with Aguirre & Barthe) — "Symbolic Synthesis of Indifferentiability Attacks," ASIACCS 2022 (tool: AutoDiff)

- **[E]** "We propose fully automated methods for synthesising attacks against indifferentiability… we introduce a core programming language for algebraic distinguishers… our tool is able to check the validity of these attacks and in many cases to synthesise them without guidance. To our knowledge, AutoDiff is the first practical tool for indifferentiability attacks."
- **Overlap:** The *term and framing* "synthesis of distinguishers" — programs in a dedicated language, synthesised by constraint solving — already exist in the cryptanalysis literature. GLASSBOX cannot claim the concept of a synthesised distinguisher, only its instantiation in the empirical/differential setting.
- **Where it does not reach:** Different security notion (indifferentiability of constructions — Feistel, Even-Mansour), algebraic/symbolic distinguishers derived from the construction's structure, no data, no statistics, no neural component.
- Source: https://irakoton.github.io/docs/22-asiaccs.pdf

### 2.6 The neural-distinguisher core line (Phase I anchors, re-verified)

- **[E]** Gohr, "Improving Attacks on Round-Reduced Speck32/64 using Deep Residual Networks," CRYPTO 2019 (ePrint 2019/037): ResNet differential distinguishers, 5–9 rounds; key recovery at 11 rounds.
- **[E]** Benamira, Gerault, Peyrin & Tan, "A Deeper Look at Machine Learning-Based Cryptanalysis," EUROCRYPT 2021 (ePrint 2021/287): the network is shown to rely on the ciphertext-pair differential distribution plus penultimate/antepenultimate-round distributions — "in fact inherently building a very good approximation of the Differential Distribution Table" — a hand-built pure-cryptanalysis distinguisher matches the network's accuracy and efficiency, and a stripped-down distinguisher using "simple standard machine learning tools" stays close to Gohr's accuracy. Phase I's characterisation of this paper is accurate.
- **[E]** AutoND — Bellini, Gerault, Hambitzer et al., FSE 2024 (pipeline prefigured in "A Cipher-Agnostic Neural Training Pipeline," ePrint 2022/1467, AICrypt 2023): fully automated neural-distinguisher construction from a cipher implementation; the artifact remains a network.
- **[E]** Bellini, Brunelli, Gerault, Hambitzer & Pedicini, "Generic Partial Decryption as Feature Engineering for Neural Distinguishers," ePrint 2025/1443 (Aug 2025): partial decryption — one of GLASSBOX's proposed DSL primitives — is *already automated* as feature engineering inside the AutoND pipeline, and the authors already "derive useful information from the neural distinguishers and propose a non-neural version" of a key recovery. GLASSBOX's primitive set is therefore not only known but partially pre-automated; its delta must be composition into a standalone program, not the primitives.
- **[P]** NeuralCPA — Zhu, Chen, Tian, Wu & Zhu, ePrint 2026/328 (received 2026-02-19): DL formulation of the CPA game; distinguishing advantages in round-reduced settings across Simon, Speck, LEA, Hight, XTEA, TEA, PRESENT, AES, Katan; attack success 51%–76.4%. Verified as characterised in Phase I: it is a score-comparison *neural* method — no synthesis, no interpretability claim. It remains the main evidence that neural distinguishing signal exists at all on reduced-round AES, and it is a preprint.
- Sources: https://opencryptology.org/2021/287 · https://eprint.iacr.org/2025/1443 · https://eprint.iacr.org/2026/328

### 2.7 Interpretability-of-distinguishers is now a subfield, not a gap

- **[P]** Peyrin, Wang, Zhang & Zheng, "On the Mismatch between Neural-Discovered Differential-Linear Features and Long-Round Distinguisher Construction," ePrint 2026/1858 (Sep 2026): Fourier-extracted neural features are good *local* candidates but, extended classically, "yield considerably weaker overall 18-round correlations" than the classically selected mask; extraction is "not stable" across runs. Direct evidence *against* the assumption that what a network learns is genuine, transferable cryptographic structure.
- **[P]** "Local Constraints Behind Fourier Analysis of Neural Distinguishers for SPECK32/64," ePrint 2026/1136 (Jun 2026): the dominant Fourier features of Speck distinguishers are explained as projections of concrete carry/borrow constraints of modular addition — i.e., for ARX, the learned function is (largely) a known local phenomenon in disguise.
- **[E]** Sharma, "Differential-Neural Cryptanalysis of ChaCha and Related ARX Stream Ciphers," ePrint 2026/2382: explainability experiments show a trained distinguisher's decision is "a learned mixture of round-1 truncated differentials" — again, interpretation recovers classical objects.
- **[I]** The pattern across 2.1, 2.4, 2.7: every serious attempt to open a neural distinguisher has found classical structure inside (DDT, DL masks/Fourier terms, integral features, truncated differentials). This *supports* GLASSBOX's compactness premise (Section 3) while simultaneously *destroying* its novelty framing — the community is already systematically converting neural distinguishers into classical knowledge, by at least three different methods.

### 2.8 Older evolutionary / synthesis attempts (negative and partial results)

- **[E]** Hernández et al., "Finding efficient distinguishers for cryptographic mappings, with an application to the block cipher TEA" (UC3M e-archivo record; bibliographic venue/year not fully verified in this pass — flagged, not relied on for any load-bearing claim): a genetic algorithm evolves input bit-masks scored by chi-square tests over output distributions; reduced-round TEA shown weak in under five cycles. Evolutionary *search for distinguisher parameters* predates EACirc.
- **[E]** "On the Application of Symbolic Regression and Genetic Programming for Cryptanalysis of Symmetric Encryption Algorithm," IEEE ICCST 2016 (DOI 10.1109/CCST.2016.7815720): GP/symbolic regression tries to evolve a program modelling DES under a known-plaintext attack; **negative result** — "our KPA GP solution is not capable of revealing internal structure of the DES algorithm's behavior." A documented failure of program evolution at exactly the "learn a program that captures cipher behaviour" task, on a far weaker cipher than AES.
- **[E]** (Methods precedent, outside cryptanalysis) "Opening the AI Black Box: Distilling Machine-Learned Algorithms into Code" (MIPS), *Entropy* 2024, 26:1046 (arXiv:2402.05110): mechanistic-interpretability-based program synthesis distils RNN-learned algorithms into Python code. Program synthesis *from* neural networks is an established general technique; GLASSBOX's Beta branch is an application of a known pattern to a new domain, not a new pattern.
- **[I]** FunSearch (Nature, Dec 2023) and AlphaEvolve (arXiv:2506.13131, Jun 2025) establish LLM-guided evolutionary program search as a general discovery method; in the searched record neither has been applied to distinguisher construction (Anthropic's Jul 2026 agent harness, per Phase I, does mathematical cryptanalysis with solver tools, not distinguisher-program synthesis). This is a *fast-moving* collision risk, not a current collision: the obviousness argument ("apply program search to distinguishers") is getting cheaper to make every year.

---

## 3. Novelty boundary

Claim-by-claim, against objective A2's list. Each property is labelled by what the evidence supports *now*.

| # | Claimed property | Status | Basis |
|---|---|---|---|
| 1 | Synthesizing executable distinguishers rather than training opaque classifiers | **Established as a concept; unoccupied in GLASSBOX's specific form** | Executable distinguisher programs were synthesised/evolved by EACirc (2013–2016) [E] and algebraic distinguishers were synthesised by AutoDiff (2022) [E]. What no found work does: synthesise *empirical statistical* distinguishers (DDT/truncated/partial-decryption statistics) for a block cipher in the chosen-plaintext differential setting. The property survives only with all three qualifiers attached. |
| 2 | Compact symbolic explanations of the distinguishing property | **Partially established — by others** | Yuan et al. produce compact transparent-form distinguishers by extraction [E]; Benamira et al. produced the explanation by hand [E]; Zhang et al. translate NN features into classical integral properties [E]. "Compact + interpretable" is achieved in the literature. GLASSBOX's unproven increment is obtaining the explanation *by search under a complexity objective*, without first training the network it explains. [H] |
| 3 | Discovering feature combinations classical search misses | **Hypothesis, with adverse evidence** | Yuan et al. show a *network* can beat the MILP/MIQCP-optimal classical DL distinguisher [E] — but the discovery agent there is the network, not a synthesizer. Peyrin et al. show neural-discovered features can be locally strong yet globally misleading for classical construction [P]. No evidence a *program synthesizer* over statistical primitives finds combinations outside both the structural families (§2.3) and the network's own reach. [H] |
| 4 | Programs that generalize across keys, samples, or related cipher configurations | **Untested; the default expectation should be scepticism** | Classical structural distinguishers generalise across keys *by proof* (key-independent properties) [E]. Empirical programs have no such guarantee; Peyrin et al.'s instability result [P] and the corpus-overfitting failure mode (§6, K6) are the standing risks. Generalisation is an experimental question GLASSBOX must answer with held-out keys, not a property it may assert. [H] |
| 5 | Distinguishing learned behaviour from genuine cryptographic structure | **Established as a research programme — by the interpretability subfield** | This is exactly what Benamira (DDT), Yuan (Fourier terms = DL masks), Zhang et al. (Boolean/integral features), and the local-constraints work (carry/borrow projections) each do, by different methods [E][P]. GLASSBOX's Auditor is a fourth method for an occupied job; its value is contingent on finding structure the other three miss on AES, which is unproven. [I] |

**The precise novelty boundary, restated:** GLASSBOX is new *iff* the contribution is framed as: (i) a synthesis loop whose search space is a DSL of named cryptanalytic statistics, (ii) optimised for certified empirical advantage minus program complexity, (iii) in which the neural distinguisher is a disposable oracle (existence proof + disagreement miner) rather than the artifact's source, and (iv) evaluated where extraction methods are weakest — an SPN whose distinguishing statistics are DDT/subspace-shaped rather than parity-shaped. Remove any of (i)–(iv) and the candidate collapses into EACirc, Yuan et al., AutoDiff, or the MILP-automation line respectively. [I]

---

## 4. Technical architecture

Unchanged in outline from Phase I (the architecture was not the problem; the framing was), with two additions forced by the prior art: extraction and evolution are now *inside* the system as baselines and fallbacks, not outside it as strawmen.

1. **Corpus generator.** Reduced-round AES (and Speck32/64 for validation) producing labelled ciphertext-pair sets under fixed input differences, format-compatible with AutoND's harness so all baselines consume identical data. Pre-registered sample sizes; corpus hashes and seeds published with any result.
2. **Neural oracle.** An AutoND-style ResNet distinguisher per target. Roles: (a) existence proof that advantage is present at a given round count before synthesis budget is spent; (b) disagreement mining. Never shipped, never part of the artifact.
3. **Extraction baseline (new, mandatory).** A Yuan-style Goldreich–Levin Fourier reconstruction of the oracle, plus a Benamira-style DDT-statistic construction where applicable. GLASSBOX must beat or meaningfully differ from *its own extraction baseline* before any synthesis result is claimed (see kill condition K1).
4. **Evolution baseline (new, mandatory).** An EACirc-style genetic-programming search over generic byte operations on the same corpora. This is the control that proves the DSL and the disagreement loop earn their complexity (kill condition K3).
5. **Synthesizer.** Enumerative search with e-graph-style deduplication over the DSL: per-byte/half-state difference histograms, DDT lookups as data, truncated-difference counters, partial-decryption projections under outer-round key guesses (Bellini et al. 2025 primitives), linear and threshold/vote combiners. Objective: certified distinguishing advantage on a held-out corpus, with program size as a penalised second objective.
6. **Auditor.** For any synthesized program: extract the implied statistic in closed form where possible; test reducibility to known structures (DDT, mixture differentials, truncated/integral properties, Fourier terms); issue one of three verdicts — *reduces to known statistic X*, *known statistics in a new combination*, or *no known reduction* (the only verdict that supports a discovery claim).
7. **Loop.** Corpus → oracle + extraction baseline + evolution baseline + synthesizer in parallel → disagreement cases (oracle confident, all three interpretable methods wrong) → DSL-extension proposals (human-approved, logged, max two rounds) → re-synthesise. Disagreement cases are the only sanctioned route to new primitives (Phase I constraint, retained).

---

## 5. Experimental validation

Controlled plan per objective A3. All advantage/accuracy claims require pre-registered sample sizes and 95% confidence intervals; all comparisons at *identical data budgets*.

**Stage 0 — Speck32/64 validation (the cheap kill-point).**
Reproduce: Gohr's distinguisher accuracies (5–8 rounds) [E]; Benamira et al.'s classical distinguisher accuracy [E]; Yuan et al.'s Fourier-reconstructed distinguisher accuracy [E].
Then: GLASSBOX synthesis on identical corpora.
*Pass criteria:* synthesized program within 0.005 accuracy of the best of {Benamira classical, Yuan reconstruction} at the same round and data budget; auditor verdict issued; program's primitives visibly statistic-like (not byte-op soup).
*Metrics:* accuracy/advantage ± CI; program size (primitive count, AST nodes); auditor reducibility verdict; wall-clock and sample complexity of search vs. training+extraction.

**Stage 0.5 — Method head-to-head (the novelty experiment).**
Same oracle, same corpora, four artifact-producers: (a) extraction (Yuan-style), (b) evolution (EACirc-style GP), (c) GLASSBOX synthesis, (d) hand-built classical (Benamira-style, as ceiling reference). Compare accuracy, program size, auditor verdicts, and *stability*: fraction of independent runs (different seeds/keys) recovering the same statistic family. This stage, not the AES stage, is where the paper's method claim lives or dies.

**Stage 1 — AES-128, 4 rounds.**
Baselines: the exact mixture-differential distinguisher (Grassi; probability-1 on its subspace — a different advantage type; the comparison must be framed as *coverage*, i.e., which plaintext-pair populations each method can distinguish, not a single accuracy number) [E]; truncated/integral distinguishers (Bao–Guo–List) [E]; a NeuralCPA-style score-based NN at matched budget [P]; MILP-automated mixture distinguisher (Qiao et al. tool class) [E].
GLASSBOX target: an empirical statistic *outside* the structural families — e.g., key-dependent byte statistics — or an explicit negative result. Merely re-finding a mixture-type property through the DSL is a *validation* result, not a discovery (auditor verdict "reduces to known statistic").

**Stage 2 — AES-128, 5 rounds; then AES-192/256 at the best surviving round count.**
5 rounds is where structural methods still hold exact properties and empirical advantages shrink toward certification limits; pre-register the sample-size/CI plan accordingly. Key-size transfer is a *test*, not an assumption: a program synthesised on AES-128 is evaluated unchanged on AES-192/256 corpora (data-path statistics should transfer; key-schedule-sensitive ones should not — either outcome is informative).

**Generalisation battery (applies at every stage).**
Held-out keys (search on key set A, certify on disjoint key set B); held-out plaintext distributions; seed-stability (≥10 independent synthesis runs); cross-configuration transfer (Speck→AES is *not* expected and is not claimed; AES-128→192/256 is tested as above).

**Interpretability metrics (the paper must quantify its central claim).**
Program size; auditor coverage = fraction of the program's behaviour (measured by ablation) attributable to named known statistics; blinded expert protocol — independent cryptanalysts given the program (not the paper) state the distinguishing property in one sentence, scored for agreement; comparison of all three metrics against the Yuan-reconstruction and EACirc-circuit artifacts on the same target.

**Reproducibility.** DSL specification, corpus hashes, seeds, and search logs published; negative results reported with the same prominence as positive ones (the Peyrin et al. paper is the genre model).

---

## 6. Kill conditions

Specific evidence that invalidates the hypothesis, per objective A4. Any one of K1–K4, if met, demonstrates repackaging or failure; K5–K7 kill specific sub-claims.

- **K1 (extraction dominance).** If, at every target, the Yuan-style extraction baseline matches the synthesized program's advantage at lower total cost (training + GL extraction vs. synthesis search), GLASSBOX is a slower reimplementation of Yuan et al. with extra machinery. *This is the single most likely kill, and Stage 0.5 is designed to detect it first.*
- **K2 (auditor collapse).** If every synthesized program that beats baselines receives the auditor verdict "reduces to known statistic X" — DDT approximation, mixture differential, truncated property — with no new combination and no round extension, the system is an expensive re-derivation engine for known cryptanalysis: repackaging, by its own auditor.
- **K3 (evolution parity).** If the EACirc-style GP baseline over generic byte operations matches DSL synthesis on accuracy and auditor-rated interpretability at the same budgets, then the DSL, the disagreement loop, and the oracle add nothing over 2013-era genetic programming, and the correct paper is a replication study of EACirc.
- **K4 (Stage 0 failure).** If synthesis cannot recover, on Speck32/64, a program within tolerance (0.005 accuracy) of the Benamira/Yuan numbers, the program-synthesis hypothesis fails at its easiest, best-understood test — before AES is touched. Genuine failure of the core hypothesis, full stop.
- **K5 (AES emptiness).** If at 4–5-round AES the synthesizer finds nothing the structural families (mixture, truncated, integral) do not already express, and no key-dependent empirical statistic with certified advantage, the AES half of the premise fails: compactness held for ARX/Speck and does not transfer to the SPN wide-trail setting. (A clean K5 outcome is still a publishable boundary result — but it kills GLASSBOX *as an AES distinguisher-discovery method*.)
- **K6 (certification failure).** If reported advantages do not survive held-out keys / pre-registered confidence intervals — i.e., the synthesizer was fitting corpus noise — every empirical claim collapses. This is the standing failure mode of all data-driven distinguisher work and the reason the CI discipline is non-negotiable.
- **K7 (human-in-the-loop exposure).** If the disagreement loop never proposes a primitive that matters and all effective DSL extensions are human-authored after seeing test results, the discovery agent is the human and the machine is a fitter: the automation claim — the candidate's reason to exist — is falsified even if the final programs are good.

---

## 7. Feasibility

- **Data:** Free and unlimited. Reduced-round AES and Speck corpora are generated locally (chosen plaintexts under fixed differences, the Gohr/AutoND setup). No external dataset, no AES-192-style data gap (that gap belongs to the side-channel workstream; it does not bind here).
- **Compute:** Speck stages are laptop-to-single-GPU scale. The real cost driver is AES advantage *certification*: certifying an advantage of ~2^-k needs on the order of 2^2k samples, so if 5-round AES advantages are small, Stage 2 becomes a compute budget question, not a tooling question. Search cost is the second driver: enumerative synthesis over a rich DSL is exponential without the e-graph dedup and the staged DSL (Speck-validated primitives first) — both are in the design, neither is proven at cryptanalytic scale.
- **Skills:** Three distinct expertises must coincide — program synthesis (enumerative/e-graph search), symmetric cryptanalysis (to build the auditor honestly and to avoid re-deriving known statistics unknowingly), and statistics (advantage certification). The auditor is the staffing bottleneck: a weak auditor manufactures false novelty (K2 evaded by ignorance).
- **Artifacts available:** AutoND is open source (github.com/Crypto-TII/AutoND); EACirc is open source (github.com/crocs-muni/eacirc and predecessors); Zhang et al.'s SKINNY code is public; Gohr/Benamira Speck code is public. Yuan et al.'s reconstruction code availability was **not verified** in this pass — if unavailable, the extraction baseline must be reimplemented from the ToSC paper (feasible: the method is Goldreich–Levin over the trained network, fully specified in principle).
- **Precedent risk (feasibility-relevant):** The two direct historical attempts at evolving programs against ciphers produced a framework its authors rated weaker than statistical batteries with unclear interpretability (EACirc) and an outright negative result on DES (ICCST 2016). The base rate for "program search finds cipher structure" is poor; GLASSBOX's mitigations (statistical DSL, oracle guidance, staged validation) are plausible but unproven. Feasibility scoring reflects this base rate.

---

## 8. Publication potential

- **The defensible paper is not the Phase I paper.** "We synthesised the first interpretable AES distinguisher" is not available — §2 forecloses it. The available paper is a *methods-and-boundary* paper: **"Synthesis, extraction, or evolution? Machine-constructed interpretable distinguishers, compared"** — Stage 0/0.5 head-to-head on Speck (where ground truth exists), then the AES boundary: which statistic families data-driven synthesis can and cannot reach at 4–5 rounds, with auditor verdicts as the organising device. Peyrin et al. (ePrint 2026/1858) demonstrate the venue appetite for exactly this genre of honest, negative-result-bearing analysis.
- **Venues:** IACR Transactions on Symmetric Cryptology (ToSC/FSE) is the natural home — it published Yuan et al., Bao–Guo–List, and the mixture-differential line, so the reviewers are precisely the people who wrote the prior art in §2. CHES is a secondary fit. A pure program-synthesis venue would lack the cryptanalytic refereeing the auditor claims need.
- **Audience:** The symmetric-cryptanalysis and ML-for-cryptanalysis community (the Gohr-lineage authors are the readership *and* the referees — the paper must cite them as prior art, not position against them).
- **Contribution if it works:** A validated (or refuted) answer to a question the interpretability subfield is currently answering three different ways: *can the interpretable distinguisher be obtained by direct search over statistics, better than by extracting it from a network?* Either answer is a contribution; the experimental design (§5) is built so both outcomes are publishable.
- **Contribution if it fails at K5:** A certified boundary — compactness of learned distinguishing functions is an ARX phenomenon that does not transfer to AES's wide-trail structure — is a result the field currently lacks and is implicitly assuming in both directions.

---

## 9. Revised scoring

Engine weights: novelty .30, coherence .20, feasibility .20, redundancy-safety .15, evidence .15. Pass bar: weighted ≥ 0.65 AND novelty ≥ 0.60 AND redundancy-safety ≥ 0.60.

| Dimension | Phase I | Phase II | Basis for the Phase II score |
|---|---|---|---|
| Novelty | 0.85 | **0.62** | The broad claim is dead: synthesised/evolved interpretable distinguishers exist (EACirc 2013 [E]; AutoDiff 2022 [E]; Yuan et al. 2026 [E]). What remains unoccupied is one specific mechanism (§3, qualifiers i–iv). A real, citable delta inside a populated field earns low-0.6s, not 0.85. Scores above the 0.60 floor only because the specific synthesis loop (statistical DSL + complexity-penalised advantage objective + disposable-oracle disagreement mining, on an SPN) has no found occupant. |
| Coherence | 0.66 | **0.66** | Unchanged, re-based. The loop is still one mechanism (explanation-by-construction). Yuan et al. *strengthen* the design's plausibility (compact interpretable reconstructions of neural distinguishers demonstrably exist, at least on ARX), while simultaneously forcing extraction inside the architecture as a baseline — a design complication Phase I did not carry. The two effects offset. |
| Feasibility | 0.55 | **0.50** | Lowered on the historical base rate: both direct precedents for program search against ciphers underperformed or failed (EACirc rated weaker than statistical batteries by its own authors [E]; GP symbolic regression on DES an outright negative [E]). Stage 0 remains a cheap, genuine kill-point, and Yuan et al. de-risk the Speck half specifically — but AES certification costs (§7) and unproven enumerative search at this scale pull the score down. |
| Redundancy-safety | 0.85 | **0.68** | Phase I's "nothing occupies this mechanism" is false at the concept level: the neighbourhood is dense (EACirc, Yuan, AutoDiff, Zhang et al., MILP automation), and a competent reviewer can construct a redundancy argument from Yuan + EACirc alone. The specific cell remains empty, which keeps the score above the 0.60 floor — but 0.85 priced an empty field that does not exist. |
| Evidence | 0.50 | **0.50** | Unchanged net, with movement in both directions. For the premise: Yuan et al. are direct evidence that a neural distinguisher's function admits a compact interpretable reconstruction (Speck/ARX) [E]. Against: Peyrin et al.'s instability/mismatch results [P], the EACirc/DES base rate [E], and still-zero evidence that any learned *AES* distinguishing function is compact or reconstructible (NeuralCPA's AES advantages are score-based and uninterpreted [P]). |

**Weighted score:** 0.30(0.62) + 0.20(0.66) + 0.20(0.50) + 0.15(0.68) + 0.15(0.50) = 0.186 + 0.132 + 0.100 + 0.102 + 0.075 = **0.595**

**Gate outcome under engine rules:** novelty 0.62 ≥ 0.60 ✓ · redundancy-safety 0.68 ≥ 0.60 ✓ · weighted 0.595 < 0.65 ✗ → the candidate as framed in Phase I would be **HELD**, with the failing dimension named: weighted mean, driven by feasibility and evidence.

---

## 10. Next research decision

**REVISE** — do not advance in the Phase I framing; do not discard.

Reason, in engine terms: the failure returned a *mechanism*, not a bare verdict, so recursion is licensed. The mechanism is a moved novelty boundary: the concept family GLASSBOX claimed as empty (machine-constructed interpretable distinguishers) is occupied by extraction (Yuan et al.), evolution (EACirc), symbolic synthesis in an adjacent game (AutoDiff), and analyst-led translation (Benamira; Zhang et al.). The candidate's premise — *learned distinguishing functions are compact enough to be recovered as programs* — was **not** falsified; Yuan et al. actively support it on ARX. What died is the scope of the claim, which is a framing failure, and framing failures are repaired by revision, not by burial.

The revision (a re-synthesis, to be re-gated from scratch — no Phase I or Phase II score carries over):

1. **Re-scope the claim** to the §3 boundary: synthesis over a statistical DSL with a complexity-penalised certified-advantage objective and a disposable neural oracle, on SPN targets. Strike every "first interpretable distinguisher" formulation.
2. **Promote the baselines into the design** (already reflected in §4): Yuan-style extraction and EACirc-style evolution run inside the loop; GLASSBOX's claim becomes comparative or it becomes nothing (K1, K3 are pre-registered kill conditions, not reviewer surprises).
3. **Re-aim the AES stages** at statistics outside the structural families (key-dependent empirical statistics), with mixture/truncated/integral distinguishers treated as the exact-results ceiling to be complemented, not competitors to be beaten on their own ground.
4. **Re-gate** the revised candidate. If the revised framing cannot clear novelty ≥ 0.60 with the comparative design priced in, the honest disposition is HOLD with the §5 Stage 0/0.5 experiments run as a standalone methods-comparison study — the experiments are worth doing even if the candidate, as a candidate, does not survive them.

Discard is not warranted: no premise failure occurred (contrast PF-1/PF-2 in Phase I, which died outright). Advance-as-is is not warranted: the Phase I framing would be dismantled by the first competent referee, citing §2.1 and §2.2 of this report.

---

## FUSION NOTES — GLASSBOX → KEYSMITH (evidence only; no forced integration)

Observations relevant to whether a program-synthesis engine could supply interpretable analytical components to an autonomous cryptanalysis research agent (KEYSMITH, the agent-orchestrated DL side-channel candidate). Each item is labelled; nothing here asserts the integration works.

1. **The transferable component is the Auditor pattern, not the Synthesizer.** [I] What an agent orchestrating side-channel campaigns would plausibly consume is a *distillation/audit service*: compress a trained model into an auditable statistic and check it against known structures. In the distinguisher setting, that service already exists in extraction form (Yuan et al.'s Goldreich–Levin reconstruction produces a transparent-form artifact at comparable accuracy [E]). An agent would rationally call extraction — cheap, model-agnostic, already validated — before it would ever call open-ended synthesis. If a GLASSBOX-derived component enters KEYSMITH, the evidence supports it entering as an *extraction/audit* module, with synthesis as a fallback for cases where extraction's representation fails.
2. **Disagreement mining is a general experiment-selection signal, and it is the loop's most portable idea.** [H] Cases where a cheap interpretable model and an expensive black-box model disagree localise missing structure. Transferred to KEYSMITH's setting: disagreement between a distilled statistic of a trace model and the full DL-SCA model could prioritise where to spend trace-collection and profiling budget. This is a hypothesis about budget allocation; no published work found in this pass tests disagreement-driven experiment selection in SCA or in cryptanalysis agents.
3. **Interpretability artifacts have no current consumer in agent frameworks.** [I, from Phase I record + this pass] Anthropic's Jul 2026 harness (Phase I §1.1) reasons over solver outputs and code, not over synthesised statistics; no agent framework in the searched record consumes interpretable distinguisher artifacts as inputs to further reasoning. The fusion premise — "an agent can evaluate, compare, and incorporate synthesised analytical components" — is therefore untested at the level of the *interface*, independent of whether the components are good.
4. **A caution that transfers with the component.** [P] Peyrin et al. show neural-extracted features can be locally strong and globally misleading when a classical construction consumes them. An agent that incorporated extracted/synthesised statistics into its experimental reasoning would inherit exactly this failure mode, amplified: the agent cannot tell a locally-strong-but-structurally-wrong statistic from a genuine one without an auditor-equivalent check. Any fusion design needs the auditor *inside* the agent loop, not upstream of it.
5. **What would constitute evidence for the fusion (currently absent):** a demonstrated case where an agent, given an interpretable artifact (extracted or synthesised statistic) as an input, makes a measurably better next-experiment decision than the same agent given only the black-box model's scores. No such measurement exists in the record searched. Until it does, the GLASSBOX×KEYSMITH connection is a research question, not an architecture. [I]

---

*End of Workstream A report. Companion volumes: Phase I RUN-REPORT.md and CANDIDATES.md (same run directory); KEYSMITH Phase II report (Workstream B, parallel).*
