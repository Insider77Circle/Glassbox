# CYCLE 2, LEG 2b — CROSS-DOMAIN SWEEP: GLASSBOX (+ shared genus check)

**Workstream:** Research & Innovation Engine, AES run, Cycle 2 Leg 2b
**Subject:** GLASSBOX-revised — comparative-methods programme: enumerative synthesis over a DSL of cryptanalytic statistics, complexity-penalised certified-advantage objective, neural network as disposable disagreement-mining oracle; must beat Yuan-style extraction and EACirc-style evolution, and distinguish itself from CEGIS (application vs mechanism).
**Task:** Hunt *outside* cryptanalysis for the same ideas — collisions, precedents, transferable methods.
**Mode:** Passive research only. Nothing built, published, or deployed.

**Evidence labels:** **[E]** established published result · **[P]** preprint / secondary reporting · **[I]** this report's synthesis or inference · **[H]** untested hypothesis. Dates are original-publication dates (arXiv v1 or proceedings), never repost dates. Every work below was consulted at the source named.

**Five-class lens (GPT taxonomy, DISPOSITION item 6):** each hit is tagged **exact collision** / **functional overlap** / **domain transfer** / **novel composition** / **demonstrated performance** — the class it forces on GLASSBOX's claim.

---

## 0. Headline results

1. **No new exact collision with the Phase II §3 boundary.** Nothing outside cryptanalysis synthesises distinguishers over a DSL of cryptanalytic statistics for an SPN. The narrowed claim survives this sweep. **[I]**
2. **But every component of GLASSBOX's machinery is precedented somewhere outside the field** — synthesis-from-data (symbolic regression, 2009–), oracle-guided program search against a neural network (PIRL, 2018), compression-objective library learning (DreamCoder, 2021; Stitch, 2023), e-graph deduplication (egg, 2021 — and DreamCoder's own refactoring is e-graph-based), Pareto accuracy-vs-complexity objectives (two decades of GP practice; PySR, 2023). Under the GPT taxonomy applied *consistently* (the inconsistency GPT flagged in DISPOSITION item 6), GLASSBOX's surviving claim is **novel composition + domain transfer**, and the re-gate should score it as exactly that — not as mechanism novelty. **[I]**
3. **The strongest single hit is PIRL (ICML 2018).** "Train a neural oracle, then search for a program that imitates it" — GLASSBOX's Beta-branch pattern, including the word *oracle* — was published eight years ago in reinforcement learning, with formal verification of the resulting programs attached. Not a collision with the §3 boundary (different search, different artifact semantics), but it retires any claim that oracle-guided program extraction is a new pattern. **Functional overlap.** **[E]**
4. **GLASSBOX's central objective assumption — description-length penalty ⇒ interpretability — is not supported by the human-subjects evidence as stated.** The best controlled study (Lage et al., HCOMP 2019) finds raw model size is only the *second*-order factor in human simulatability; the first-order factor is the number of *cognitive chunks* (intermediate concepts). This cuts both ways: it invalidates a flat node-count penalty, and it retroactively justifies GLASSBOX's DSL-of-*named*-statistics design — a DDT lookup is one chunk to a cryptanalyst; a shorter program of raw byte-ops may be many. The fix is a chunk-aware complexity metric, and it is evidence-based. **[E]/[I]**
5. **Genus check: no system found combines interpretable-artifact production + catalogue audit + disagreement-driven experiment governance.** The AI-scientist genus is crowded at the *governance* layer (AI Scientist, Co-Scientist, Robin) — so neither candidate may claim agent-governance novelty in the abstract — but the specific triple the C1–C4 integration experiment tests remains unoccupied in the sources consulted. **[I]**

---

## 1. Symbolic regression (physics / engineering)

*Question posed: what does SR establish about (a) synthesis-vs-extraction, (b) complexity penalties vs human interpretability, (c) failure modes, and what sealed/blind evaluation practices should GLASSBOX adopt?*

### 1.1 Schmidt & Lipson — "Distilling Free-Form Natural Laws from Experimental Data," *Science* 324:81–85, 3 Apr 2009 (DOI 10.1126/science.1165893)

- **[E]** Evolutionary symbolic regression over algebraic building blocks recovers Hamiltonians, Lagrangians, and conservation laws from raw motion-tracking data, with no physics knowledge supplied. A "nontriviality" principle filters coincidental fits — an ancestor of GLASSBOX's certification discipline.
- **What it establishes:** Synthesis-from-data of compact interpretable formulas rivalling (here, replacing) any black box is a **17-year-old paradigm**, not a new route. GPT's disposition item 1 is correct that extraction and synthesis are different optimisation problems — but the SR record inverts GLASSBOX's implied history: in this field, *synthesis is the default and the elder*; extraction-from-a-network (§1.2) is the newer hybrid.
- **Consequence:** GLASSBOX cannot rest novelty on "we synthesise rather than extract." The delta must live in the DSL, the certified-advantage objective, and the domain — which is where Phase II §3 already puts it. **Class: functional overlap (paradigm-level); GLASSBOX's move is domain transfer of SR's paradigm into cryptanalysis.**

### 1.2 Cranmer et al. — "Discovering Symbolic Models from Deep Learning with Inductive Biases," NeurIPS 2020 (arXiv:2006.11287, v1 19 Jun 2020)

- **[E]** Train a graph network with sparsity-inducing inductive biases, then apply symbolic regression to its internal components to extract explicit equations. Recovers known force laws and Hamiltonians; on a cosmology simulation, extracts a *new* analytic formula; **the extracted expressions generalised out-of-distribution better than the network itself.**
- **What it establishes:** The extraction route works end-to-end in science and is a strong, published baseline — the direct analogue of Yuan et al. inside the distinguisher line (Phase II §2.1). It also supplies the only outside evidence bearing on GLASSBOX's claim 4 (programs generalise): compact programs *can* beat their source network OOD — favourable to GLASSBOX's premise, but earned by the extraction route, not synthesis.
- **Consequence:** Reinforces Phase II's architecture change (extraction inside the loop as mandatory baseline, kill condition K1). GLASSBOX's Stage 0.5 head-to-head is the right experiment; SR's experience says do not expect extraction to be a strawman. **Class: functional overlap (extraction pipeline); demonstrated performance (OOD generalisation of extracted programs).**

### 1.3 Udrescu & Tegmark — "AI Feynman: A Physics-Inspired Method for Symbolic Regression," *Science Advances* 6:eaay2631, 15 Apr 2020 (arXiv:1905.11481)

- **[E]** Recovers all 100 Feynman-lecture equations (prior best public software: 71%). Key mechanism: a neural network is used *inside* the synthesis pipeline — to detect symmetry/separability and decompose the problem — not as the source of the artifact.
- **What it establishes:** "Network as disposable instrument within a synthesis system" — GLASSBOX's oracle-role design pattern — has a successful published precedent. The roles differ (AI Feynman's network guides decomposition; GLASSBOX's mines disagreements), so this is a design-pattern precedent, not an anticipation of disagreement mining.
- **Consequence:** The oracle role is defensible and precedented; disagreement mining specifically remains GLASSBOX's own (untested) contribution. **Class: functional overlap (oracle-role pattern).**

### 1.4 Cranmer — "Interpretable Machine Learning for Science with PySR and SymbolicRegression.jl," arXiv:2305.01582 (May 2023)

- **[E]** PySR (multi-population evolutionary SR) returns a **Pareto front** over accuracy vs expression complexity (weighted node count), leaving the operating point to the user or a heuristic score. It is the field's standard tool and a consistent SRBench leader.
- **What it establishes:** Accuracy-vs-complexity as a Pareto problem is standard practice, and — significant for domain 4 — the field treats complexity as a *proxy to be traded off explicitly*, not as a validated measure of interpretability. Nobody in the SR line claims node count = human interpretability.
- **Consequence:** GLASSBOX should report a Pareto front (advantage vs complexity), not collapse to a single penalised scalar; and the complexity-penalised objective is standard kit, unavailable as a novelty claim. **Class: functional overlap (objective form).**

### 1.5 La Cava et al. — "Contemporary Symbolic Regression Methods and their Relative Performance" (SRBench), NeurIPS 2021 Datasets & Benchmarks (arXiv:2107.14351, 29 Jul 2021)

- **[E]** 14 SR + 7 ML methods, 252 problems, ground-truth and black-box suites, multiple trials. Findings that transfer: (i) **high predictive accuracy (R² > 0.999) does not guarantee recovery of the true equation** — fit and correct structure come apart; (ii) exact recovery degrades sharply with noise; (iii) GP with parameter estimation leads on real-world problems; deep-learning and GP approaches perform similarly on exact recovery under noise.
- **What it establishes:** The SR field's answer to "how do you know you found structure, not fit" is *ground-truth benchmark suites with known answers and multi-trial reporting* — and its central caution (accuracy ≠ structure) is the same failure GPT flagged in GLASSBOX's metric choice (DISPOSITION item 7: accuracy is the wrong primary metric) and that Phase II encodes as kill condition K6.
- **Consequence:** GLASSBOX's Stage 0 (Speck, where Benamira/Yuan ground truth exists) is exactly SRBench-pattern evaluation — good. SRBench adds two disciplines GLASSBOX should adopt verbatim: report run-to-run variance as a first-class result (SR methods are seed-sensitive; Peyrin et al.'s extraction-instability result, Phase II §2.7, is the same phenomenon inside cryptanalysis), and never let a fit metric stand in for a structure verdict — that is the Auditor's job, which is why the Auditor must be validated, not assumed (§2.2). **Class: domain transfer (evaluation methodology).**

### 1.6 Shojaee et al. — "LLM-SRBench: A New Benchmark for Scientific Equation Discovery with Large Language Models," ICML 2025 (arXiv:2504.10415, Apr 2025)

- **[E]** Benchmarks built on famous equations are compromised: LLMs solve them by memorisation, not discovery. LLM-SRBench's fix is twofold — **LSR-Transform** (known physics in unfamiliar mathematical representations) and **LSR-Synth** (synthetic problems with no published answer). On non-memorisable problems, the best system achieves only 31.5% symbolic accuracy.
- **What it establishes:** A concrete, published method for building a *sealed* evaluation set — the thing GPT's disposition (item 7) mandated for GLASSBOX without specifying how.
- **Consequence — adopt directly:** GLASSBOX's Speck validation has the same contamination structure (the Gohr/Benamira answers are famous, and the DSL design itself can leak them — Phase II K7). The sealed set should include (i) a *transformed* target — e.g., a re-parameterised/renamed Speck variant or a reduced-round variant cipher whose distinguishing statistics are not in any corpus — and (ii) *synthetic* targets with planted, known statistics. A synthesis result counts only if it survives the sealed set. **Class: domain transfer (sealed-evaluation design).**

### 1.7 Failure-mode record (bloat, instability, corpus fitting)

- **[E]** *Bloat* — program growth without fitness gain, via introns — is the canonical GP failure mode, with a decades-old control taxonomy: depth/size limits, linear and lexicographic parsimony pressure, Tarpeian method, double tournament, NSGA-II multi-objective selection (surveyed and compared in Naik & Dabhi, arXiv:1304.3779, 2013, and the GP/XAI survey literature consulted). GLASSBOX's *enumerative* search is bloat-immune by construction (bounded enumeration) but inherits the dual failures: search explosion, and corpus fitting — SR's overfitting-to-noise, which SRBench §1.5 shows can coexist with near-perfect fit scores.
- **[E]** *Instability across runs* is treated by the SR field as a reporting obligation (multi-trial benchmarks), not an embarrassment — the posture Phase II §5 already adopts (≥10 independent runs) and should keep.
- **Consequence:** Nothing here kills GLASSBOX; it prices the failure modes honestly and confirms the mitigations are the standard ones. **Class: functional overlap (parsimony machinery); the specific failure-mode transfer to distinguisher synthesis is [I].**

**Domain 1 verdict:** SR establishes that synthesis and extraction are genuinely different problems with different failure modes, that neither dominates (SRBench), and that the synthesis side is the older paradigm. GLASSBOX's comparative-methods reframing is *exactly* the question SR has been running for a decade — which validates the reframing and simultaneously caps its novelty: the contribution is running that comparison where it has never been run (SPN distinguishers, certified advantage), not inventing the comparison. **[I]**

---

## 2. Mechanistic interpretability

*Question posed: has anyone extracted executable programs from networks (not just features/circuits)? What transfers to extracting distinguisher programs, or already does the Auditor's job?*

### 2.1 Verma, Murali, Singh, Kohli & Chaudhuri — "Programmatically Interpretable Reinforcement Learning" (PIRL), ICML 2018 (arXiv:1804.02477, Apr 2018)

- **[E]** Policies are programs in a human-readable DSL. The search method, **Neurally Directed Program Search (NDPS)**, first trains a neural policy network, then performs local program search *minimising distance to the neural "oracle."* The resulting programs are human-readable, transfer better to unseen environments than the network, and — unlike any distinguisher artifact — are amenable to **formal symbolic verification** against correctness properties.
- **What it establishes:** Executable-program extraction guided by a neural oracle is established prior art (2018), in the field adjacent to interpretability. Two transferable lessons: (i) NDPS needed a human-provided program *sketch* to make search tractable — the direct parallel of GLASSBOX's dependence on DSL design, and of Phase II kill condition K7 (if the effective design choices are the human's, the automation claim is falsified); (ii) PIRL shows what a mature version of the pattern buys — verification — which GLASSBOX's Auditor only partially matches (reducibility verdicts, not proofs).
- **Consequence:** The strongest hit in this domain. GLASSBOX's Beta branch (probe network → hypothesise statistic → build program) is an *application* of the PIRL pattern to a new domain — GPT taxonomy: domain transfer of an established mechanism. Any GLASSBOX text implying the oracle-guided pattern itself is new is falsified by this citation. **Class: functional overlap (mechanism); GLASSBOX = domain transfer.**

### 2.2 Lindner, Kramár, Rahtz, McGrath & Mikulik — "Tracr: Compiled Transformers as a Laboratory for Interpretability," NeurIPS 2023 (arXiv:2301.05062, v1 12 Jan 2023); building on Weiss et al.'s RASP (2021)

- **[E]** Tracr compiles human-readable RASP programs *into* transformer weights, producing models whose true mechanism is known by construction — ground truth against which interpretability tools can be evaluated.
- **What it establishes:** The direction is reversed (program → network), so Tracr extracts nothing. Its transferable content is *methodological*: it is the field's solution to "how do you validate an interpretability method when you never know the true mechanism?" — manufacture cases where you do.
- **Consequence — adopt directly:** This answers GPT's Auditor-completeness objection (DISPOSITION item 2: "no known reduction" currently means "no reduction in our catalogue"). Coverage over all statistics is unprovable, but the Auditor's *recovery rate* is measurable: build distinguisher targets with planted, known statistics (cf. §1.6 synthetic set), run the Auditor, and report how often it issues the correct verdict. An Auditor with a measured recovery rate on planted ground truth is a defensible instrument; an unvalidated one is not. RASP also carries a DSL-design lesson: its primitives were chosen to match what the target architecture can compute — GLASSBOX's primitives should likewise be matched to what AES's structure can express, not to what is convenient to enumerate. **Class: domain transfer (validation methodology).**

### 2.3 The sparse-autoencoder line — Bricken et al., "Towards Monosemanticity" (Anthropic, Oct 2023); Templeton et al., "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet" (Transformer Circuits, 21 May 2024)

- **[E]** Dictionary learning over activations yields millions of individually interpretable *features* (concepts), steerable and human/LLM-labelled. The artifacts are directions in activation space — not executable, not independently checkable, and labelled post-hoc.
- **What it establishes:** Within LLM mechanistic interpretability proper, the dominant extraction artifact is the *feature*, and the field's "explanation" is a label attached to a feature, not a mechanism stated in checkable form. Nobody in this line is extracting distinguisher-like executable programs, and nobody is issuing reducibility verdicts against a catalogue of known mechanisms — the Auditor's specific job is not being done here.
- **Consequence:** Mild, scoped support for the Auditor as a differentiated artifact type — with the §2.1 caveat: program *extraction* is occupied (PIRL; MIPS, Phase II §2.8), so the Auditor's novelty, if any, is the **reducibility verdict against a cryptanalytic catalogue**, not extraction and not program synthesis. This matches Phase II §3 row 5's conclusion from the outside. **Class: no collision; scoping evidence for where the Auditor's delta must sit. [I]**

### 2.4 Cross-reference — MIPS program distillation

- **[E]** (Established in Phase II §2.8, not re-derived here.) "Opening the AI Black Box: Distilling Machine-Learned Algorithms into Code," *Entropy* 2024 — mechanistic-interpretability-framed synthesis of Python code from RNN-learned algorithms. Together with PIRL, this closes the question posed to this domain: **yes, executable programs have been extracted from networks, in at least two independent lines, since 2018.** GLASSBOX is an application of a known pattern. **[E]**

**Domain 2 verdict:** The extraction-into-programs pattern is occupied; the transformer-interpretability mainstream does something weaker (features/circuits) and does not do the Auditor's job; Tracr hands GLASSBOX the validation method its Auditor currently lacks. Net effect: narrows the Auditor's claim to catalogue-reduction verdicts, and upgrades its experimental design. **[I]**

---

## 3. Program synthesis beyond CEGIS

*Question posed: is GLASSBOX's machinery (enumerative search, e-graph dedup, MDL/Pareto objectives, library learning) standard kit or itself novel? Short answer: standard kit, almost without remainder — which the revised framing should claim as composition, per GPT.*

### 3.1 Ellis et al. — "DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning," PLDI 2021 (arXiv:2006.08381, Jun 2020)

- **[E]** Enumerative synthesis guided by a learned neural recognition model, over a DSL that *grows*: a wake-sleep loop learns a library of abstractions by compressing the corpus of solved programs (a Bayesian/MDL-style objective — programs + library are jointly scored by description length). Domains include equation discovery. Two details matter for GLASSBOX:
  - Its refactoring algorithm for library learning is **based on E-graph matching** — e-graphs are already load-bearing inside the flagship enumerative synthesizer.
  - Its search is *neurally guided enumeration* — the same broad shape as GLASSBOX's oracle-informed synthesis, with the network guiding search rather than supplying the artifact.
- **Consequence:** Enumerative synthesis + compression objective + learned DSL extensions + e-graph machinery is a single, published, integrated system from 2021. GLASSBOX's architecture is a domain instantiation of this template with a different fitness semantics (certified advantage instead of example-matching). **Class: functional overlap (architecture template); GLASSBOX = novel composition in a new domain.**

### 3.2 Bowers et al. — "Top-Down Synthesis for Library Learning" (Stitch), POPL 2023 (arXiv:2211.16605, 29 Nov 2022)

- **[E]** Corpus-guided top-down synthesis learns library abstractions by directly optimising corpus compression; 3–4 orders of magnitude faster and ~2 orders less memory than DreamCoder's deductive learner at comparable or better compressivity.
- **What it establishes:** Compression-objective synthesis is a competitive, actively developed area — and it supplies the obvious off-the-shelf mechanism for GLASSBOX's one sanctioned route to new primitives (Phase II §4: DSL-extension proposals from disagreement cases). If GLASSBOX ever automates primitive proposal, Stitch-style abstraction learning over its own corpus of synthesized programs is the precedented way to do it — and using it would further confirm that the machinery is kit.
- **Class: functional overlap (compression objective); domain transfer (candidate mechanism for DSL extension).**

### 3.3 Willsey et al. — "egg: Fast and Extensible Equality Saturation," POPL 2021 (arXiv:2004.03082, Apr 2020)

- **[E]** E-graphs compactly represent congruence classes of expressions; equality saturation rewrites non-destructively, then *extracts* the cheapest program under a user cost model. egg's e-class analyses let domain analyses ride inside the e-graph. The technique is mature infrastructure (CACM Research Highlight; annual EGRAPHS workshop).
- **The posed question — is e-graph dedup effective for *statistical* semantics? — answered:** Equality saturation dedups modulo an *equational theory*: it collapses programs that are provably equal under algebraic rewrites. GLASSBOX's DSL has two strata. The algebraic stratum (linear/threshold combiners, projections, histogram arithmetic identities) has genuine equational structure — e-graph dedup works there, and "extract the minimum-complexity representative of an equivalence class" is precisely egg's standard workflow, i.e., GLASSBOX's complexity-penalised selection is precedented mechanics. The statistical stratum (DDT lookups, truncated-difference counters) has *distributional* semantics: two programs are "the same statistic" only relative to a cipher and a data distribution — an empirical, falsifiable relation, not an equality an e-graph can certify. E-graph dedup therefore **cannot** do the Auditor's reducibility job, and cannot collapse statistically-equivalent-but-syntactically-distinct programs. It prunes the search space; it does not certify sameness of statistics. **[I, grounded in egg's stated semantics]**
- **Consequence:** Phase II §5's "e-graph-style deduplication" should be scoped in the revised design to the algebraic stratum, with the statistical stratum's dedup explicitly assigned to the Auditor (empirical equivalence testing on held-out data). Claiming e-graph dedup as a mechanism contribution is not available. **Class: functional overlap (dedup/extraction mechanics); the statistical-semantics limitation is a boundary GLASSBOX must state, [I].**

### 3.4 Pareto / MDL objectives — the GP inheritance

- **[E]** Accuracy-vs-size as twin objectives — via parsimony pressure, lexicographic selection, or NSGA-II Pareto fronts — is textbook genetic-programming practice dating to the early 2000s (see §1.7), and MDL-style scoring of programs-plus-library is DreamCoder's core (§3.1). FlashMeta/PROSE-style ranked synthesis (Polozov & Gulwani, 2015) likewise ranks candidate programs by simplicity priors as standard industrial practice.
- **Consequence:** GLASSBOX's "complexity-penalised certified-advantage objective" decomposes into two precedented parts (Pareto/MDL complexity handling; empirical advantage estimation with CIs, which is cryptanalysis's own discipline). The *conjunction* — description length traded against a **certified statistical advantage with confidence intervals**, where the "fitness" is itself a hypothesis test — is the part with no found occupant, in or out of the field. That conjunction is the honest residue of the objective claim. **Class: novel composition (the conjunction); functional overlap (each part). [I]**

**Domain 3 verdict:** The machinery is standard kit — enumerative search, neural guidance, compression objectives, library learning, e-graph dedup, Pareto selection, and (per GPT) CEGIS-style counterexample refinement all have named, dated occupants. This is not a defect in the revised framing; it is a instruction for how to score it. Under a consistent novelty standard, GLASSBOX's synthesis mechanism earns **novel composition**, and its evaluation should be about whether the composition *performs* (GPT's fifth class, demonstrated performance) — which is precisely what the comparative-methods programme (Stage 0/0.5) measures. **[I]**

---

## 4. MDL / complexity-as-interpretability: the human evidence

*Question posed: does description-length penalty predict human-judged interpretability? GLASSBOX's objective assumes it. The evidence is mixed, specific, and directly actionable.*

### 4.1 Lage, Chen, He, Narayanan, Kim, Gershman & Doshi-Velez — "Human Evaluation of Models Built for Interpretability," HCOMP 2019 (Proc. AAAI HCOMP 7(1):59–67)

- **[E]** Carefully controlled human-subject experiments (two domains, three simulatability tasks) varying three kinds of decision-set complexity. The ranking is consistent across tasks and domains: **introducing intermediate concepts ("cognitive chunks") degrades human simulatability more than increasing model size, which degrades it more than repeating terms.** All complexity increases response time, but the *type* of complexity dominates the *amount*.
- **What it establishes:** Raw description length is, at best, the second-order term in human interpretability. The first-order term is how many *unfamiliar composite concepts* the reader must hold. Interpretability is relative to the reader's chunk vocabulary.
- **Consequence — the most actionable finding in this sweep:** (i) GLASSBOX's flat program-size penalty is measuring the wrong thing; replace it with a **chunk-aware complexity metric**: cost counted in *named-statistic primitives and their compositions*, where a primitive that is a standard cryptanalytic concept (DDT lookup, truncated counter) costs ~1 chunk for the expert audience, and novel composites cost more. (ii) This retroactively converts GLASSBOX's DSL design from an engineering convenience into its strongest interpretability argument: programs over named statistics are chunk-aligned for cryptanalysts in a way EACirc's byte-op circuits (Phase II §2.2 — "unclear interpretation of results," by the authors' own assessment) are not, *at equal or even larger node counts*. (iii) Scope caveat: Lage's subjects were lay crowdworkers and the model class was decision sets; the claim that the chunk effect strengthens for experts (whose chunk vocabulary is exactly the DSL's primitives) is plausible but is **[I]**, not [E] — GLASSBOX's blinded-expert protocol (Phase II §5) is the instrument that would test it, and should report chunk-count alongside node-count so the field gets the data point.

### 4.2 Poursabzi-Sangdeh, Goldstein, Hofman, Wortman Vaughan & Wallach — "Manipulating and Measuring Model Interpretability," CHI 2021 (arXiv:1802.07810, v1 Feb 2018)

- **[E]** Pre-registered experiments, N = 3,800, functionally identical models varying only in feature count and transparency. Clear models with few features were simulated better — but transparency did **not** improve appropriate reliance, and participants shown the clear model were **less able to detect and correct its sizable mistakes**, apparently from information overload.
- **What it establishes:** Interpretability of an artifact does not entail that its consumers catch its errors; transparency can actively impair error detection.
- **Consequence:** Two design requirements. (i) GLASSBOX's interpretability claim must be stated as a *measured human outcome* (the Phase II §5 blinded-expert protocol), never as a property inherited from the objective — the objective is a search heuristic, not an interpretability guarantee. (ii) The expert protocol should include **adversarial trials** — deliberately wrong or subtly-reduced programs mixed in — measuring whether experts catch them, since that (not one-sentence restatement alone) is the outcome the CHI evidence says is at risk. This also bears on the fusion design (Phase II Fusion Note 4): an agent consuming interpretable artifacts inherits the human failure mode in machine form — locally plausible, globally wrong components get trusted — reinforcing that the Auditor must sit *inside* any consuming loop. **Class: domain transfer (evaluation requirements).**

### 4.3 Framing anchors

- **[E]** Lipton, "The Mythos of Model Interpretability" (arXiv:1606.03490, 2016; *ACM Queue*/*CACM* 2018): names *simulatability* — a human can step through the model's computation — as the strictest transparency notion. GLASSBOX's interpretability claim should be specified as **simulatability by a cryptanalyst**, an expert-relative claim; unstated, "interpretable" is doing unearned work in the candidate's text.
- **Net for the posed question:** No consulted work validates description length as a predictor of human-judged interpretability. The supported statement is narrower: size matters second, chunk-structure matters first, and transparency's benefits are task-dependent and can reverse for error detection. GLASSBOX's objective survives as a *search* device; as an *interpretability* device it must be re-specified per §4.1 and validated per §4.2. **[I]**

**Domain 4 verdict:** The assumption as stated in the candidate ("complexity-penalised ⇒ interpretable") is **not supported**; a chunk-aware, expert-relative re-specification is supported and happens to favour GLASSBOX's DSL design over its evolutionary baseline — a point in GLASSBOX's favour that Phase II did not know it had. **[I]**

---

## 5. Shared genus check — "AI scientist" / autonomous research systems

*Question posed: does any end-to-end system already combine interpretable-model production with experiment governance? If a general system does both halves, both candidates' framing changes.*

### 5.1 Lu et al. — "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery," arXiv:2408.06292 (12 Aug 2024); Yamada et al., "The AI Scientist-v2," arXiv:2504.08066 (Apr 2025)

- **[E]** End-to-end pipeline: ideation (with Semantic Scholar novelty checks), code-writing, experiment execution, paper writing, and an LLM-based automated reviewer whose scores feed iteration; v2 replaces templates with agentic tree search. Domain: ML research itself.
- **Governance present; interpretable-artifact production absent.** The system's artifacts are papers and experimental code; its governor is a reviewer scoring prose. Nothing produces an interpretable model of a target system, audits it against known structures, or selects experiments by model disagreement.
- **Class: functional overlap (governance shell only).**

### 5.2 Gottweis et al. — "Towards an AI Co-scientist," arXiv:2502.18864 (26 Feb 2025); journal version "Accelerating scientific discovery with Co-Scientist," *Nature* (2026)

- **[E]** Multi-agent system (Generation, Reflection, Ranking, Proximity, Evolution, Meta-review agents under a Supervisor) running a generate–debate–evolve **tournament** over natural-language hypotheses, with Elo-style ranking; validated in three biomedical applications with in-vitro follow-up.
- **What it establishes:** Hypothesis *governance* — critique, ranking, evolution, resource allocation across a population of candidate explanations — is built and validated at frontier-lab scale. But the hypotheses are prose; the system proposes experiments for humans to run; there is no interpretable-model artifact and no catalogue-reduction audit.
- **Consequence for both candidates:** Any claim of the form "first agent system to govern a research programme" is dead at the genus level (this also binds KEYSMITH — consistent with GPT disposition item 3's demand that KEYSMITH's claim be mechanism-specific). What Co-Scientist does *not* occupy: governance *of interpretable artifacts by their measured properties*. **Class: functional overlap (hypothesis governance); the artifact-level governance remains unoccupied in this record. [I]**

### 5.3 Ghareeb et al. (FutureHouse) — "Robin: A multi-agent system for automating scientific discovery," arXiv:2505.13400 (19 May 2025); *Nature* (2026)

- **[E]** The closest genus member to the full loop: literature agents (Crow/Falcon) + data-analysis agent (Finch) generate hypotheses, propose experiments, analyse returned wet-lab data, and revise hypotheses — lab-in-the-loop, semi-autonomous. Produced a validated discovery: ripasudil (and KL001) as candidates for dry age-related macular degeneration, with a Robin-proposed RNA-seq follow-up identifying ABCA1 upregulation. All main-text hypotheses, analyses, and figures were system-produced.
- **What it establishes:** Experiment *proposal* driven by analysis of prior results, iterated to a real discovery, exists. But Finch's analyses are LLM-driven statistical analyses yielding conclusions and figures — not interpretable model artifacts audited against a catalogue of known mechanisms, and experiment selection is agent judgement, not a measured disagreement signal between an interpretable model and a black box.
- **[P]** Robin's successor Kosmos (Edison Scientific/FutureHouse, arXiv:2511.02824, Nov 2025, per secondary reporting) adds structured world models and much longer research cycles. Not load-bearing here; flagged for a verification pass if the integration claim is ever made externally.
- **Class: functional overlap (closed hypothesis–experiment loop); the interpretable-artifact + audit + disagreement-selection triple remains unoccupied in this record. [I]**

### 5.4 Genus verdict

Across the systems consulted, the genus decomposes as: **governance of prose hypotheses** — occupied (Co-Scientist, AI Scientist); **closed lab-in-the-loop iteration** — occupied (Robin); **interpretable-artifact production** — occupied in other fields (§§1–2) but never as the *object being governed*; **audit of an artifact against a catalogue of known structures, with the verdict steering the next experiment** — **not found in any consulted system.** Honest scope: these systems are large and fast-moving, several are only partially public, and "not found in this sweep" is the claim — not "does not exist." A targeted audit of Robin/Kosmos analysis trajectories (public on GitHub) is the follow-up if this point becomes load-bearing for the integration experiment.

**Consequence for the programme:** The C1–C4 analytical-component experiment (DISPOSITION item 5) tests the one combination the genus has not demonstrated — whether an interpretable component, independently validated in-loop, improves an agent's next-experiment decisions. The genus check therefore *supports* running that experiment as the integration probe, while forbidding both candidates from claiming genus-level novelty for "agent-governed research" as such. **[I]**

---

## 6. Consolidated consequences for GLASSBOX-revised (input to re-gate)

1. **Novelty class, restated:** No exact collision found outside the field; the §3 boundary stands. But the mechanism inventory is fully precedented piecewise (SR synthesis paradigm 2009; oracle-guided program search 2018; compression-objective library learning 2021/2023; e-graph dedup 2021; Pareto complexity objectives, GP-standard). Score the revised candidate as **novel composition + domain transfer**, with its fate resting on GPT's fifth class — **demonstrated performance** in the Stage 0/0.5 comparison. This applies GPT's taxonomy consistently, repairing the inconsistency GPT flagged. **[I]**
2. **Objective re-specification (from §4.1):** replace the flat size penalty with a chunk-aware complexity metric (named-statistic primitives ≈ 1 chunk each for the expert audience; novel composites cost more), and report the full Pareto front (§1.4) rather than a single scalarised score.
3. **Sealed evaluation (from §1.6):** add transformed and synthetic/planted targets to the validation battery; Speck-as-published is a contaminated benchmark for any method whose designers know the published answers.
4. **Auditor validation (from §2.2):** measure the Auditor's verdict-recovery rate on planted ground truth (Tracr-pattern) before any "no known reduction" verdict is allowed to support a discovery claim; scope e-graph dedup to the algebraic stratum and assign statistical equivalence to empirical Auditor testing (§3.3).
5. **Expert protocol upgrade (from §4.2):** add adversarial (wrong-program) trials measuring error detection, not only property restatement.
6. **Claims hygiene:** strike any phrasing implying the oracle-guided pattern, the synthesis paradigm, or the complexity objective is new (PIRL 2018; Schmidt & Lipson 2009; GP/PySR respectively). The defensible sentence is the Phase II §3 boundary with "novel composition" substituted for any mechanism-novelty implication.
7. **One favourable transfer, recorded:** extracted compact programs generalising better than their source network (Cranmer et al. 2020, §1.2) is genuine outside evidence *for* GLASSBOX's compactness premise — from the extraction route. The comparative programme is well-posed precisely because both routes have outside evidence in their favour and neither has been run on an SPN distinguisher. **[E]/[I]**

*End of Cycle 2 Leg 2b sweep. Companion volumes: phase2/GLASSBOX-REPORT.md, phase2/DISPOSITION-GPT-REDTEAM.md (same run directory).*
