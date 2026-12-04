# DISPOSITION RECORD — GPT RED TEAM OF PHASE II (transduction step)

**Date:** 2026-12-04 · **Seat:** ChatGPT, free-tier model, account "Mr Mac" (advisory only; every GPT claim below is UNVERIFIED until checked against primary sources). Conversation: chatgpt.com/c/6b130012-ab68-83ea-8dc3-b3f178780b72. **Inputs:** GLASSBOX-REPORT.md, KEYSMITH-REPORT.md (attachments), CROSS-CANDIDATE-ASSESSMENT.md (pasted in full — Free-plan attachment limit).

## GPT overall verdict: PROCEED WITH NAMED CHANGES

Both candidates retained, neither authorized as framed, no merger. GPT's closing line: the programme "has not yet demonstrated two novel systems. It has identified two potentially valuable research questions."

## Where GPT agreed (house disposition: STANDS)

- Both PARTIALLY NOVEL verdicts and the direction of both score revisions.
- The Gurram (ePrint 2026/1085) and DKG (ePrint 2026/2838) collisions are serious; Phase I's KEYSMITH headline was untenable.
- The no-fusion decision — though for a deeper reason (a six-link dependency chain, every link unverified), and with one correction to Workstream C's reasoning (see item 5).

## GPT pushback → house dispositions

**1. GLASSBOX report too harsh — ACCEPT (framing corrections for the re-gate).**
Extraction ≠ synthesis: Yuan answers "what compact form explains this trained network?"; GLASSBOX asks "what compact program distinguishes these distributions, discoverable without inheriting the network's representation?" Different optimisation problems; Phase II discounted the distinction. Kill condition K2 is too binary — three contribution tiers exist (automatic rediscovery of a known statistic / new combination with measurable advantage / genuinely new statistic); only the third is new cryptanalytic structure, but the first two can still establish a synthesis methodology. The negative-result value (a boundary map for automated cryptanalytic discovery) was underweighted in feasibility/evidence scoring.

**2. GLASSBOX report too generous — ACCEPT as open items.**
Redundancy-safety 0.68 → GPT range 0.55–0.62. The Auditor's novelty is not established (identifying a known statistic post-hoc is not automatically a novel auditing method), and the Auditor has a completeness problem: "no known reduction" currently means "no reduction in our catalogue" — it needs an explicit coverage model.

**3. KEYSMITH report's largest weakness — ACCEPT; becomes the next cycle's main research task.**
The report declared campaign-level control unoccupied without searching the **active experimental design** literature: active learning, adaptive sampling, information-theoretic experimental design, multi-fidelity optimisation, sequential resource allocation. The question is not whether a system calls itself a campaign governor but whether its mechanism already chooses the next experiment to maximise expected information gain under a finite budget. That distinction is undemonstrated.

**4. KEYSMITH missed prior art (GPT-named — ALL UNVERIFIED LEADS until checked):**
- **AutoProfile — Chen et al., "AutoProfile: Automated Profiling in Deep Learning-Based Side-Channel Analysis," Neural Networks 193 (Jan 2026), DOI 10.1016/j.neunet.2025.108009.** BO customised for DL-SCA, expanded architecture search space, real-measurement profiling efficiency. If accurate, it occupies much of KEYSMITH's claimed budget-optimisation territory and becomes a mandatory baseline. GPT called this the report's most important omission.
- Metaheuristic NAS for DL-SCA (GA/PSO/SA/tabu, 2026) — weakens the architecture-selection component. Citation incomplete in GPT's answer; verification required.
- "I Choose You" (Wu, Perin, Picek 2022) — cited but underweighted by Phase II.
- Profiling vs attack budgets are two distinct allocation problems that change with model uncertainty — ACCEPTED as an architecture correction; a governor optimising them jointly is more interesting than architecture selection alone.
- GE-diagnosis novelty overstated — ACCEPTED: the contribution must be diagnoses producing better decisions than a non-agent diagnostic controller, not the diagnosis itself.
- Decision-quality metric has a counterfactual hole (unchosen experiments are unobserved; hindsight oracles are biased) — ACCEPTED as a design requirement: controlled replay, randomised assignment, or a defined counterfactual estimator. Verifier must be able to return "inconclusive."

**5. Cross-candidate — GPT agrees with the verdict, corrects one step, expands the experiment.**
Correction ACCEPTED (house error, logged): Workstream C moved too quickly from DKG's curated-knowledge-graph evidence to plausibility for *synthesised* components — a curated graph of known rules and a synthesised statistic are different epistemic objects (structured knowledge vs candidate hypothesis). Expansion ACCEPTED as the integration experiment's upgraded design: a shared **analytical-component evaluation interface** (any component — extracted, synthesised, conventional, human-authored — enters through one typed interface with confidence/complexity/calibration/provenance, independently validated *inside* the loop before it can steer allocation), tested as a four-arm ablation inside KEYSMITH: C1 scores only · C2 +extracted statistics · C3 +synthesised statistics · C4 +both, matched budgets, measuring decision quality, trace efficiency, key-rank improvement, diagnostic accuracy, stability, false-confidence rate. C3/C4 conditional on GLASSBOX producing valid components; extraction/human-authored controls substitute rather than delay KEYSMITH.

**6. The sharpest methodological hit — ACCEPTED as a standing gate change.**
The two Phase II reports applied inconsistent novelty standards: GLASSBOX was penalised because others produce similar artifacts by different methods; KEYSMITH retained novelty because others perform similar orchestration in a different subdomain. GPT's taxonomy is adopted for all future gates: **exact prior-art collision / functional overlap / domain transfer / novel composition / demonstrated performance improvement** — each claim labelled, with verified-publication vs preprint vs house-inference kept distinct (GPT Change 5).

**7. GLASSBOX missed-art leads (UNVERIFIED until checked):** the broader automated-search ecosystem compared at the level of search *operations*, not terminology — Mouha et al. MILP (Inscrypt 2011; GPT follow-up corrected its own earlier conflation with the SAC 2010 S-functions paper), Sun et al. division property (ePrint 2017/860), Bellini et al. SAT/SMT/MILP/CP comparison (ePrint 2024/105; CANS 2023), Sun et al. ASIACRYPT 2014 (ePrint 2014/747); **CEGIS** (Solar-Lezama et al.) as the disagreement loop's named ancestor — GLASSBOX must claim novelty in the *application* to cryptanalytic statistics, not the mechanism; Pareto/MDL multi-objective synthesis as the complexity objective's comparison class. Also: accuracy is the wrong primary metric — distinguishing advantage, sample complexity, and confidence under the experiment model; and a **sealed evaluation set** is mandatory (no certification keys/distributions visible to the synthesizer).

## GPT reliability note (house observation)

GPT corrected two of its own references in its follow-up (the Mouha conflation; CEGIS described too broadly) and supplied full citations for the rest. That candour raises confidence in the seat's process, not in any individual claim: per engine rules, all GPT-named items above enter the next cycle as LEADs to verify against primary sources, never as findings.

## Score handling

GPT's dimension ranges broadly overlap Phase II's scores (GLASSBOX novelty 0.58–0.63 vs 0.62; KEYSMITH novelty 0.48–0.56 vs 0.52; KEYSMITH feasibility raised to 0.72–0.78; KEYSMITH evidence cut to 0.48–0.55). Per GPT Change 6, ACCEPTED: **no scores carry forward.** Both candidates re-gate from scratch on revised research questions plus experimental evidence.

## Revised research questions (GPT's formulations, adopted as next-cycle inputs)

- **KEYSMITH:** "Can diagnosis-driven, adaptive experiment selection outperform existing automated DL-SCA optimisation at matched physical measurement and compute budgets?" Priority 1 (experimental). Baselines rebuilt: AISY (fixed + BO), AutoProfile, automated architecture search, GPAM, LLM-backbone distinguishers.
- **GLASSBOX:** comparative-methods programme — demonstrate statistical-DSL synthesis beats extraction (Yuan replication) and evolution (EACirc replication) on complexity/stability, with known-statistic recovery and a sealed AES evaluation set. A new AES statistic is a possible outcome, not a prerequisite. Priority 2 (methods).
- **Integration:** the C1–C4 analytical-component experiment, conditional and separately falsifiable. Priority 3.

## Next cycle input list (requires Darell's word to run)

1. Verify GPT's named leads against primary sources (AutoProfile first; metaheuristic NAS; Bellini/Mouha/Sun citations; CEGIS foundations).
2. Active-experimental-design literature sweep for the KEYSMITH governor claim.
3. CEGIS differentiation memo for GLASSBOX (application vs mechanism novelty).
4. Candidate records v2 for both, re-scoped to the revised questions above.
5. Re-gate from scratch under the five-class novelty taxonomy.

*Loop state: Phase I gate → Phase II invalidation → GPT red team → this disposition. Nothing built, nothing published. The next cycle runs only on Darell's commission.*
