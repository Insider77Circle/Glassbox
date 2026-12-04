# CYCLE 2, LEG 1 — VERIFICATION OF GPT'S NAMED LEADS

**Date:** 2026-12-04 · **Agent:** verification (passive research only; sources opened, nothing executed). **Method:** each lead checked against the primary source or an authoritative index (publisher/DOI record, dblp, IACR ePrint, PubMed/OpenAlex). Verdicts: VERIFIED / VERIFIED-WITH-CORRECTION / NOT FOUND / CONTRADICTED. Depth labelled per item — where full text is paywalled, the verdict rests on the published abstract + indexing records and says so.

**Headline:** 5 of 6 leads check out in substance. GPT's single most important claim (AutoProfile) is real and accurately described. Two citation-level conflations were found — one of them GPT's own, in the very follow-up where it corrected itself. One lead (the four-algorithm metaheuristic NAS paper) could not be found as described and is scored accordingly.

---

## 1. AutoProfile — VERIFIED (abstract + indexing depth; full text paywalled)

**Source as checked:** Yimeng Chen, Bo Wang, Changshan Su, Ao Li, Gen Li, Yuxing Tang, An Wang, "AutoProfile: Automated profiling in deep learning-based side-channel analysis," *Neural Networks* 193: 108009 (2026). DOI 10.1016/j.neunet.2025.108009 — confirmed in the dblp record for *Neural Networks* vol. 193 and on An Wang's dblp author page; OpenAlex gives online-first publication 2025-08-21 and PMID 40882410. (GPT's "Chen et al." is correct but underspecified: first author is Yimeng Chen.)

**What it actually does (from the published abstract, via JoVE Visualize's record of the ScienceDirect article):** AutoProfile customises two components of Bayesian optimisation for DL-SCA — the surrogate **modelling strategy** and the **acquisition function** — and uses that BO to search for effective profiling networks. Evaluated on publicly available datasets consisting of **real side-channel measurements**. Reported results: ~78.4% average performance enhancement over the state-of-the-art baseline; on hardened targets combining masking, random delay and key variation, the traces required to break the target fall **from thousands to dozens**; and it identifies effective networks **faster** than baselines across all tested datasets.

**The decisive distinction:** AutoProfile's BO chooses the next *network configuration to evaluate* inside a profiling-model search. It does not diagnose leakage results (guessing-entropy dynamics, bias/fool's-gold checks), does not allocate between profiling and attack budgets, does not transfer campaign experience across targets, and has no agent/reasoning layer. It is best-in-class automated optimisation **within** the profiling step — the level Phase II characterised as "within-run."

**Consequence for KEYSMITH:** GPT's characterisation is accurate, and AutoProfile becomes a **mandatory baseline** — any KEYSMITH efficiency claim must beat AutoProfile (or AISY+BO) at matched budgets, not a hand-tuned network. But it does **not** occupy the surviving KEYSMITH claim (diagnosis-driven, cross-phase experiment selection): the genus overlap is real, the mechanism is different. Classification under the five-class taxonomy: **functional overlap** on architecture/hyperparameter selection and trace-efficiency outcomes; **no collision** on campaign-level control. GPT's "most important omission" framing stands; its implied threat to the surviving claim does not.

## 2. Metaheuristic NAS for DL-SCA (GA/PSO/SA/tabu, "2026") — NOT FOUND as cited

GPT named no authors, title, or venue — only that a 2026 work "investigates genetic algorithms, particle swarm optimization, simulated annealing, and tabu search for automatically designing and optimizing SCA neural architectures." Multiple targeted searches (web + scholarly indexes) found **no such single paper**. What does exist, verified:

- **NASCTY** — Schijlen, Wu, Mariot, "NASCTY: Neuroevolution to Attack Side-channel Traces Yielding Convolutional Neural Networks," arXiv:2301.10802 (Jan 2023); *Mathematics* 11(12): 2616 (2023). A **genetic algorithm** evolving CNN architectural hyperparameters for profiling SCA; near-SOTA on desynchronised, masked targets. GA only.
- **NeuroSCA** — Knezevic, Jakobović, Picek, Đurasević, "NeuroSCA: Evolving Activation Functions for Side-Channel Analysis," *IEEE Access* 11: 284–299 (2023; DOI 10.1109/ACCESS.2022.3232064). **Genetic programming** evolving activation functions; ASCAD results beating standard activations. GP only, and it evolves a component, not architectures.
- **Hameed & Alkhzaimi** — "Hybrid genetic algorithm and deep learning techniques for advanced side-channel attacks," *Scientific Reports* (2025; DOI 10.1038/s41598-025-06375-1). A **GA framework for hyperparameter optimisation** of SCA models, benchmarked against BO, RL and TPE; 100% key recovery on protected AES test cases vs 70% for random search. GA only.

No PSO-, SA- or tabu-based SCA architecture-search paper surfaced at all. The four-algorithm bundle reads as a **conflation**: GPT appears to have merged the real GA/GP line (NASCTY, NeuroSCA, Hameed–Alkhzaimi) with the generic metaheuristic catalogue. An unfindable citation is itself the finding: on this item GPT's recall was genus-right and instance-wrong.

**Consequence for KEYSMITH:** The architecture-selection component is indeed occupied — by GA/GP methods (2022–2025), now citable precisely — so KEYSMITH cannot claim architecture selection as novel, same conclusion Phase II reached. But the specific 2026 four-method paper must **not** be cited anywhere downstream; the correct citations are the three above. Classification: **functional overlap** (architecture/hyperparameter search), established by other papers than the one GPT described.

## 3. Bellini et al., SAT/SMT/MILP/CP comparison — VERIFIED

**Source as checked:** Emanuele Bellini, Alessandro De Piccoli, Mattia Formenti, David Gerault, Paul Huynh, Simone Pelizzola, Sergio Polese, Andrea Visconti, "Differential cryptanalysis with SAT, SMT, MILP, and CP: a detailed comparison for bit-oriented primitives," *CANS 2023* (LNCS, pp. 268–292); IACR ePrint 2024/105. Abstract confirmed from the ePrint mirror and the CANS 2023 programme: a review of modelling techniques for **differential characteristic search** in the four formalisms, plus a systematic comparison over **20+ primitives and 16 solvers** across optimisation, enumeration and differential-probability-estimation tasks.

**Scope check:** it is entirely about searching for differential *characteristics* (trails) with solver encodings. It does not touch statistical-program synthesis, learned/neural distinguishers, or interpretable-program extraction.

**Consequence for GLASSBOX:** Exists exactly as GPT described, and GPT's own qualification was correct — it is **not** an anticipation of statistical-DSL synthesis. Its force is methodological, as GPT said: GLASSBOX's prior-art defence must compare *search operations*, not terminology, and Bellini et al. is the map of the solver-based search operations. Classification: **functional overlap at the level of "automated search over cipher structure" only; no collision.**

## 4. Mouha et al. — both papers VERIFIED; GPT's self-correction VERIFIED

**(a) The MILP paper.** Nicky Mouha, Qingju Wang, Dawu Gu, Bart Preneel, "Differential and Linear Cryptanalysis Using Mixed-Integer Linear Programming," *Inscrypt 2011* (LNCS 7537, pp. 57–76; DOI 10.1007/978-3-642-34704-7_5). Confirmed via dblp record conf/cisc/MouhaWGP11, the author's own publication page, and the paper PDF: MILP technique to prove bounds against differential and linear cryptanalysis (Enocoro-128v2 analysis; AES active-S-box counting in the appendix).

**(b) The S-functions paper.** Nicky Mouha, Vesselin Velichkov, Christophe De Cannière, Bart Preneel, "The Differential Analysis of S-Functions," *SAC 2010* (LNCS 6544, pp. 36–56; DOI 10.1007/978-3-642-19574-7_3). Confirmed via the author's page, Crossref and the paper PDF: a graph-theoretic framework for differential properties of S-functions (ARX-style operations) — **no MILP content**, different author set, different problem.

**GPT's follow-up correction is therefore accurate in every particular**: the two papers are distinct, the SAC 2010 paper is about S-functions/ARX (not "differential analysis of AES"), and the MILP reference is the Inscrypt 2011 paper. GPT's *original* shorthand ("Mouha et al., Differential Analysis of the Advanced Encryption Standard, and related MILP-based work") was indeed misleading, as GPT itself said.

**Consequence for GLASSBOX:** Both belong in the automated-search comparison class (item 3's point). Neither synthesises empirical statistical programs. Classification: **functional overlap (automated characteristic/bound search); no collision.** And a process note for the re-gate: GPT's bibliographic self-correction survives independent checking — the seat's corrections can be trusted more than its first drafts.

## 5. Sun et al. — 2017/860 VERIFIED; the "ASIACRYPT 2014 = ePrint 2014/747" pairing is a CONFLATION (VERIFIED-WITH-CORRECTION)

**(a) Division property.** Ling Sun, Wei Wang, Meiqin Wang, "Automatic Search of Bit-Based Division Property for ARX Ciphers and Word-Based Division Property," IACR ePrint **2017/860** (published at Inscrypt 2017, LNCS 10624, pp. 128–157). Abstract read on the ePrint record itself: SAT-based bit-level division-property search for ARX ciphers, SMT-based word-level search; new distinguishers (17-round SHACAL-2, 8-round LEA, 10-round CLEFIA, 6-round Rijndael-192/256). Exactly as GPT described.

**(b) The ASIACRYPT 2014 paper is real — but its ePrint number is 2013/676, not 2014/747.** Siwei Sun, Lei Hu, Peng Wang, Kexin Qiao, Xiaoshuang Ma, Ling Song, "Automatic Security Evaluation and (Related-Key) Differential Characteristic Search: Application to SIMON, PRESENT, LBlock, DES(L) and Other Bit-Oriented Block Ciphers," *ASIACRYPT 2014* (LNCS 8873, pp. 158–178; DOI 10.1007/978-3-662-45611-8_9); ePrint record **2013/676** ("Accepted by Asiacrypt 2014").

**(c) ePrint 2014/747 is a different paper.** Siwei Sun, Lei Hu, Meiqin Wang, Peng Wang, Kexin Qiao, Xiaoshuang Ma, Danping Shi, Ling Song, Kai Fu, "Towards Finding the Best Characteristics of Some Bit-Oriented Block Ciphers and Automatic Enumeration of (Related-Key) Differential and Linear Characteristics with Predefined Properties," ePrint 2014/747. Its abstract explicitly contrasts its exact method with "Sun et al.'s *heuristic* method presented in Asiacrypt 2014" — i.e., 2014/747 is a **follow-up to** the ASIACRYPT 2014 paper, not that paper. GPT's follow-up cited the ASIACRYPT 2014 title and attached ePrint 2014/747 to it: a second conflation, committed inside the same follow-up that corrected the Mouha one.

**Consequence for GLASSBOX:** Substantively nothing changes — both papers are MILP-based automated characteristic search/bounding, squarely in the comparison class, neither touches statistical-program synthesis. But the citation record must be corrected before any downstream use: **ASIACRYPT 2014 ↔ ePrint 2013/676; ePrint 2014/747 is the separate "Towards Finding the Best Characteristics" follow-up.** Classification: **functional overlap; no collision.** Process note: GPT's follow-up bibliography is not clean either — two conflations found across the two answers (Mouha in answer 1, self-corrected; Sun in answer 2, not corrected).

## 6. CEGIS foundations — VERIFIED, with the lineage stated precisely

**Source as checked:** Armando Solar-Lezama, Liviu Tancau, Rastislav Bodík, Sanjit A. Seshia, Vijay A. Saraswat, "Combinatorial Sketching for Finite Programs," *ASPLOS 2006*, pp. 404–415 (DOI 10.1145/1168857.1168907). The paper's own abstract (SKETCH system): the programmer supplies a partial program (a *sketch*, with holes) plus a specification; the synthesizer completes the sketch by combinatorial search over generalised Boolean satisfiability, complete for finite programs — demonstrated by synthesising the complex core of an AES implementation. Solar-Lezama's 2008 Berkeley PhD thesis, *Program Synthesis by Sketching*, is the extended account; the approach was later generalised and named in the syntax-guided synthesis (SyGuS) literature.

**What the CEGIS loop is, precisely:** Counterexample-Guided Inductive Synthesis splits the ∃∀ synthesis problem ("find a program correct on *all* inputs") into two alternating solver calls over a *growing finite set* of inputs E:
1. **Inductive synthesis step:** find a candidate program consistent with the specification on every input in E (initially small).
2. **Verification step:** check the candidate against the specification on *all* inputs; if it fails, the checker returns a concrete **counterexample input**, which is added to E.
3. Repeat. The loop ends when a candidate passes verification (correct within the bounded domain) or the synthesis step becomes unsatisfiable (no completion exists). In the 2006 SKETCH instantiation, both sides are SAT-based: the generator is a SAT solver over hole assignments, the verifier a SAT-based bounded check.

**Consequence for GLASSBOX:** GPT's assertion is correct — a candidate-generation loop refined by failure witnesses *is* CEGIS, an established architecture since 2006, and GLASSBOX's disagreement loop is structurally an instance of it (candidate statistic → inputs/samples where it fails → refine). GLASSBOX therefore cannot claim the loop mechanism as novel. The defensible claim is exactly where GPT located it: the **application and the objects** — the "counterexamples" are distributional disagreements against a black-box neural distinguisher rather than spec violations, the candidate space is a DSL of cryptanalytic statistics rather than program completions, and the objective is certified distinguishing advantage under a complexity penalty rather than correctness. Under the taxonomy: **the mechanism is an exact prior-art match (CEGIS); the application to cryptanalytic statistics is a domain transfer / novel composition claim** — and must be labelled as such at the re-gate, with CEGIS cited as the ancestor.

---

## Scoreboard

| # | Lead | Verdict | Net effect |
|---|------|---------|-----------|
| 1 | AutoProfile (Neural Networks 193, 2026) | **VERIFIED** | Mandatory KEYSMITH baseline; occupies within-profiling optimisation, not campaign control |
| 2 | Metaheuristic NAS, GA+PSO+SA+tabu (2026) | **NOT FOUND** as cited | Real genus is GA/GP only: NASCTY (2023), NeuroSCA (2023), Hameed–Alkhzaimi (2025); cite those, never GPT's bundle |
| 3 | Bellini et al., ePrint 2024/105 / CANS 2023 | **VERIFIED** | Comparison-class map for GLASSBOX; no synthesis content, no collision |
| 4 | Mouha MILP (Inscrypt 2011) + S-Functions (SAC 2010) | **VERIFIED** (both; GPT's self-correction accurate) | Comparison class; no collision |
| 5 | Sun division property 2017/860 | **VERIFIED** | Comparison class; no collision |
| 5b | Sun ASIACRYPT 2014 ↔ ePrint 2014/747 | **VERIFIED-WITH-CORRECTION** | ASIACRYPT 2014 is ePrint **2013/676**; 2014/747 is a distinct follow-up — GPT conflated them |
| 6 | CEGIS / Solar-Lezama ASPLOS 2006 | **VERIFIED** | GLASSBOX's loop = CEGIS mechanism (exact match); novelty only in application/objects |

**GPT reliability, updated:** of the claims checked, the substantive technical assertions were right every time (AutoProfile's method and results, Bellini's scope, both Mouha papers, Sun 2017/860, the CEGIS lineage, and its own Mouha self-correction). The failures are bibliographic, not technical: one unfindable citation (item 2) and one wrong ePrint pairing (item 5b). Working rule for the re-gate: trust GPT's *technical characterisations* as strong leads; never transcribe a GPT citation without an independent index check.

*Leg 1 complete. Inputs to Leg 2 / candidate records v2: AutoProfile + AISY+BO as KEYSMITH baselines; NASCTY/NeuroSCA/Hameed–Alkhzaimi as the architecture-search record; Bellini/Mouha/Sun as GLASSBOX's automated-search comparison class; CEGIS named as GLASSBOX's loop ancestor with the application-level differentiation stated above.*
