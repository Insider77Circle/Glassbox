# GLASSBOX — the interpretable distinguisher engine

![What GLASSBOX does](assets/glassbox-explained.webp)

## Why this exists — the "so what"

Neural networks are the most interesting development in cryptanalysis in a decade — and every one of them is a black box. When a neural distinguisher beats classical statistics on a reduced-round cipher, it is claiming to have found a statistical weakness in the cipher. But the claim lives inside millions of weights. Nobody can read it, name it, or check it — and nobody can tell apart the two possibilities that matter:

- the network discovered a **genuinely new weakness** in the cipher — a result the whole field would build on, or
- it **re-learned a known statistic** in an unreadable form — and the "advance" is an illusion.

Right now, the field cannot tell these apart. It takes the black box on faith.

**GLASSBOX is the machine built to settle that question.** It trains a neural distinguisher, then forces what the network knows into small, human-readable programs — under a protocol designed to survive hostile review: published baselines the synthesis has to beat (extraction and evolution), an Auditor whose entire job is to prove the "new" statistic is really an old one in disguise, certification data sealed away from the search process, statistics frozen before any run, and kill conditions registered in advance that can end the programme on the record.

Either outcome is a result worth having. If synthesis survives the Auditor and certification, the field gets the first neural distinguisher it can actually **read, name, and build on**. If it doesn't, the record shows — with receipts — that there was nothing new in the box. Both are answers. What GLASSBOX refuses to produce is a third thing: another claim nobody can check.

That is the bet. Everything below is the governed research run that produced this design — and the design itself.

## Where this leads — the application

The destination named by the commission behind this work is an open-source application that attempts decryption — in the only forms the evidence supports: **side-channel key recovery** against physical implementations (the power and electromagnetic traces a device leaks while it encrypts) and **reduced-round cryptanalysis** in the laboratory. Not ciphertext-only attacks on full AES: this run tested that premise and falsified it on the record (PF-1, below).

GLASSBOX is that application's core — the part that decides whether an attempt produced knowledge or noise. The application supplies the traces and runs the attempts; GLASSBOX turns a neural network's success into a small, readable program, audited against the known statistics and certified on sealed data. An application without that core is a claim machine — it announces weaknesses nobody can check. With it, every successful attempt becomes a named, reproducible recipe that any other researcher can run, verify, or refute. That is what makes the application worth building in the open: not that it attempts decryption, but that its results arrive with receipts.

## Built to be extended — recursively

The architecture is modular by design: every stage of the pipeline — trace sources, neural oracles, synthesisers, extraction and evolution baselines, auditors, certification — is a plug-in module behind a defined interface, swappable without touching the rest. It is built for **external AI researchers** as much as for its authors: bring a better oracle, a stronger synthesiser, a harsher auditor, plug it in, and the gate scores it against the same baselines and kill conditions as everything else.

And the loop is **recursive**. A certified recipe is not an endpoint — it becomes a baseline the next synthesis has to beat, a statistic the next Auditor has to reckon with, an input to the next cycle. Each verified result raises the floor for everything that follows, so the system is designed to accelerate as outside researchers feed it: modules in, certified knowledge out, and that knowledge re-enters as the next round's starting point. The programme compounds — or it falsifies itself trying, on the record.

> **Disclaimer — defensive research only.** This repository is published for defensive security research purposes: understanding how AI systems interact with encryption is how defenders measure, test, and strengthen the cryptography everyone depends on. It documents a design-stage research programme. There is no operational tooling here, nothing in it attacks any system, and the methods described concern reduced-round research ciphers and authorised laboratory settings only.

> **What this is:** GLASSBOX is a modular de-encryption research system. A neural oracle learns to read the statistical traces encryption leaves behind; GLASSBOX extracts what it knows into small, human-readable programs — so weaknesses in a cipher can be found, named, and independently checked. It is built from plug-in modules — trace sources, extraction baselines, program synthesis, audit, sealed certification — each swappable and extensible. **Status: design stage. This is a research programme, not a finished tool — nothing is built yet, and no capability is demonstrated.**

> **STATUS: PROOF OF CONCEPT — DESIGN-STAGE RECORD.**
> **Nothing in this repository has been built.** No code, no experiments run, no results measured.
> **Demonstrated performance: NONE** — for every candidate and artifact named below.
> GLASSBOX is **reduced-round research cryptanalysis only**. **No claim about full-round AES appears anywhere in this repository**, and none should be read into it.

## The run that produced it

![The run at a glance](assets/hero-diagram.webp)

On 2026-12-04, an autonomous research agent — working a governed loop of exploration, synthesis, and scoring against a fixed gate, with **ChatGPT seated as an external adversarial red team** — ran a one-day investigation into a single question:

**Can AI systems genuinely advance AES cryptanalysis — and what survives when every claim is checked against the published record?**

This repository is the complete record of that run: what was proposed, what was killed, what the red team withheld, what the house got wrong, and the two build artifacts that remain standing. It is published as a proof of concept of the *method* — the applications themselves are follow-on work, gated on decisions that have not yet been taken.

---

## The commission

The commissioner's goal, verbatim:

> **"Building a robust decryption application is our goal here."**

Scoped against the evidence the run itself produced, that goal means one thing: **AES key recovery from physical implementations** — side-channel campaigns (power / EM leakage) against devices running AES, governed and measured to a standard the field does not currently have. It does not mean, and this run falsified, key recovery from ciphertext alone (premise failure PF-1, below).

## The method

The loop is the product as much as any candidate:

1. **Synthesis** — surviving seeds are fused into candidates with named mechanisms and pre-registered kill conditions.
2. **The scoring gate scores** — novelty .30 / coherence .20 / feasibility .20 / redundancy-safety .15 / evidence .15; a pass requires weighted ≥ 0.65 **and** novelty ≥ 0.60 **and** redundancy-safety ≥ 0.60.
3. **GPT red-teams** — an external model, advisory only, whose named changes are dispositioned one by one. Its claims enter as *leads to verify*, never as findings; this run caught it in two bibliographic errors and corrected them against primary sources.
4. **The feedback step** — each cycle's output becomes the next cycle's input through an auditable conversion, not an automatic handoff.

Discipline that does not bend: **kill conditions are fixed in advance and never relaxed**; a falsified premise is *banked as a product*, not quietly dropped; every novelty claim carries a label from the five-class taxonomy the red team imposed — **exact collision / functional overlap / domain transfer / novel composition / demonstrated performance**.

---

## Phase I — two passes, two falsifications banked

18 seeds were generated across eleven constituent domains. Nine died on collision with published work. Four were synthesized; the gate returned:

| Candidate | Idea | Gate |
|---|---|---|
| **KEYSMITH** | An agent that orchestrates deep-learning side-channel campaigns across AES-128/192/256 implementations — diagnosis-driven experiment selection under a budget | **PASS — 0.736** |
| **GLASSBOX** | Program synthesis of compact, interpretable distinguishers for reduced-round AES | **PASS — 0.700** |
| TWINLEAK | Joint trace + fault posterior fusion | HELD — 0.628 |
| SCHEDULESCOPE | Key-schedule-trajectory neural distinguishers, AES-192/256 | HELD — 0.636 |

Two premise failures were banked at seeding — they are results, and they bound everything after them:

- **PF-1 — "AI recovers full AES-128/192/256 keys from ciphertext alone." FALSIFIED.** After 25 years of public cryptanalysis, the best single-key attack on full AES remains the 2011 biclique attack (2^126.1 / 2^189.7 / 2^254.4) — a ~4× speedup over brute force with infeasible data requirements. No ML result has improved any full-round AES bound. The strongest 2026 AI result on AES mathematics reaches 7 of 10 rounds at ~2^105 chosen plaintexts. The gap is the cipher's design margin working as designed.
- **PF-2 — "An LLM can serve as the distinguisher itself." FALSIFIED** in the literature (Sakagami et al., 2026): prompted LLM distinguishers do not beat a ResNet. Standing role rule adopted for all later work: **LLMs orchestrate, networks discriminate, optimizers ration budget.**

Full record: [`record/RUN-REPORT.md`](record/RUN-REPORT.md) · [`record/CANDIDATES.md`](record/CANDIDATES.md)

## Phase II — adversarial verification cut both passes down

Phase II's charter was *do not defend the PASS scores*. It didn't:

- **Both candidates were cut to PARTIALLY NOVEL** — KEYSMITH to 0.612, GLASSBOX to 0.595.
- **Phase I's KEYSMITH headline — that no agent runs the side-channel loop — was false.** Gurram et al. (IACR ePrint 2026/1085) had already published a ReAct agent that orchestrated a DPA campaign and extracted a full key; DKG (ePrint 2026/2838) had published autonomous key recovery across 8 datasets. The miss mechanism is recorded in the reports: the colliders were indexed under non-profiled/DPA vocabulary while Phase I searched DL-SCA vocabulary.
- GLASSBOX's disagreement loop turned out to be CEGIS (Solar-Lezama, 2006) — the mechanism is domain transfer; only the application could be new.
- **Fusion of the two candidates: DO NOT FUSE.** The attack families don't meet; each candidate carries one clean re-scoped question. Disagreement mining survives as one ablation arm inside KEYSMITH.

The GPT red team of Phase II returned **PROCEED WITH NAMED CHANGES**: it agreed with both partial-novelty verdicts and the no-fusion call, named **AutoProfile** (Chen et al., *Neural Networks* 193, 2026) as the mandatory baseline Phase II had missed, caught a house reasoning error in the fusion assessment, and imposed the five-class novelty taxonomy as a standing gate rule — with **no scores carried forward**.

Full record: [`record/KEYSMITH-REPORT.md`](record/KEYSMITH-REPORT.md) · [`glassbox/GLASSBOX-REPORT.md`](glassbox/GLASSBOX-REPORT.md) · [`record/CROSS-CANDIDATE-ASSESSMENT.md`](record/CROSS-CANDIDATE-ASSESSMENT.md) · [`record/DISPOSITION-GPT-REDTEAM.md`](record/DISPOSITION-GPT-REDTEAM.md)

## Cycle 2 — the centre of gravity moved to a measurement nobody has taken

Cycle 2 verified GPT's leads against primary sources (5 of 6 in substance; AutoProfile confirmed as a functional overlap, not a collision — a mandatory baseline) and swept five outside domains for each candidate's surviving claim. Findings:

- The adaptive-experiment-selection mechanism behind KEYSMITH is roughly **ninety years old** — Thompson sampling (1933), Lindley's expected information gain, the knowledge gradient, BALD, and FABOLAS (2017), which nearly collides with the governor outright. Domain transfer, not invention.
- GLASSBOX's machinery is standard kit (PIRL 2018 retires its oracle pattern; DreamCoder / Stitch / e-graphs / PySR supply the rest). What survives is a novel composition, a chunk-aware complexity metric with real human-factors evidence behind it, and a validation method — planted-ground-truth recovery — borrowed honestly from Tracr.
- **The one contribution found unoccupied in every field swept is a measurement:** *does an AI's experiment decisions beat a plain optimizer's, at matched budgets, graded by full-information replay?* Diagnosis-driven replanning is demonstrated anecdotally across chemistry and robotics; decision quality against an optimizer-only controller has been measured **nowhere**. The prior is not friendly — in chemistry, plain Bayesian optimization beat 50+ expert humans at experiment selection — which is exactly why the measurement is worth taking.
- The C1–C4 analytical-component integration experiment was likewise confirmed unoccupied, and runs as arms inside the tournament — not as a merger.

**Re-gate, from scratch, no scores carried: KEYSMITH HELD at 0.636** (novelty floor met; evidence is the binding constraint — it is one experiment short). **GLASSBOX HELD at 0.614** (novelty floor missed). Neither is dead; both are precisely-scoped questions with falsifiers named.

Full record: [`record/VERIFY-GPT-LEADS.md`](record/VERIFY-GPT-LEADS.md) · [`record/SWEEP-KEYSMITH-DOMAINS.md`](record/SWEEP-KEYSMITH-DOMAINS.md) · [`record/SWEEP-GLASSBOX-DOMAINS.md`](record/SWEEP-GLASSBOX-DOMAINS.md) · [`record/REGATE.md`](record/REGATE.md) · [`record/FINAL-OUTPUT.md`](record/FINAL-OUTPUT.md)

---

## The two build artifacts

### SCOREBOARD — the decision-quality tournament · [`scoreboard/`](scoreboard/)

The buildable artifact the programme converged on: an application that runs the matched-budget tournament over stored side-channel traces (ASCAD AES-128, DPAv4 AES-256) — a stochastic governor with mandatory propensity logging, a diagnosis layer, frozen baseline arms (including an honestly-labelled *AutoProfile-inspired proxy*), a three-tier replay grader, and a hash-chained campaign ledger. Ten modules; the measurement spine is specified before the agent, because an agent whose decisions cannot be graded is the Phase I error rebuilt in code.

**GPT red team verdict: PILOT WITHHELD.** Central risk named: *false confidence* — a tournament that manufactures an agent victory through trace reuse, weak baselines, or kill conditions that are labels rather than executable rules. Seven P0 contracts were imposed (replay estimand, trace-use ledger, governor objective, baseline reproducibility, power plan, kill-condition execution table, full-key scope correction) and accepted as a spec-repair list. GPT also re-priced the ambitions: the AES-192 capture campaign is **deferred** until the measurement core works, cross-implementation transfer is demoted from headline to hypothesis, and if the budget halves, the component-interface increment defers first — recorded as a standing descope order. GPT's closing position on the candidate: *"I would not kill SCOREBOARD."*

*Publication note: the spec-repair cycle (BUILD-SPEC v2, implementing the seven P0 contracts) was in flight when this record was published; v2 will be added to `scoreboard/` when it lands.*

### GLASSBOX — the synthesis blueprint · [`glassbox/`](glassbox/)

A build blueprint for the comparative synthesis-methods programme: enumerative synthesis over a DSL of named cryptanalytic statistics vs. Yuan-style extraction vs. EACirc-style evolution, on reduced-round targets, test-run first — Stage 0 replicates the published Speck32/64 results, Stage 0.5 runs a planted-target sealed benchmark, and the kill conditions K1–K7 are wired to fire at Speck scale before AES is touched.

![GLASSBOX architecture — the interpretable distinguisher engine](diagrams/glassbox-architecture.svg)

*The engine: reduced-round ciphertext in, a readable program out, a certified recipe as the receipt — with the PF-1 boundary drawn on the diagram, where it belongs.*

![How GLASSBOX works](assets/glassbox-how-it-works.webp)

*How GLASSBOX works*

![What GLASSBOX is designed to do](assets/glassbox-ability.webp)

*What GLASSBOX is designed to do — design-stage abilities, none yet demonstrated*

![GLASSBOX terminal concept animation](assets/glassbox-terminal.gif)

*Concept animation — GLASSBOX is a design-stage programme; nothing has run yet.*

The blueprint went through the loop three times in one day:

- **v1 → GPT: PILOT WITHHELD** — ten named changes (R1–R10): the test run could pass without proving the synthesis claim; reproduction and comparison were conflated; the certification set and the search objective contradicted each other.
- **v2 → GPT focused re-review: PILOT STILL WITHHELD** — R2, R4, R6, R9 **CLOSED**; the two-track architecture explicitly accepted; final position: *"correct the protocol, not the architecture — preserve GLASSBOX, do not kill it."*
- **v3 (included here)** implements exactly the five remaining corrections: K4 repaired so comparisons never cross tracks, the statistical inference procedures completed, the Auditor/harness interface defined, K3/K5/K6 made fully executable, and the provenance record completed. A focused GPT re-review of v3 is the next step; the pilot decision sits at the commissioner's desk. **No increment is authorised by any version of this document.**

![GLASSBOX blueprint v3 — the pipeline](diagrams/pipeline.svg)

*The pipeline: three blueprint versions, two GPT withholdings, one decision seat — and the pilot, if it is ever cleared, is Increments 0–4 on Speck only.*

Full record: [`glassbox/GLASSBOX-BLUEPRINT.md`](glassbox/GLASSBOX-BLUEPRINT.md) · [`glassbox/GLASSBOX-BLUEPRINT-V2.md`](glassbox/GLASSBOX-BLUEPRINT-V2.md) · [`glassbox/GLASSBOX-BLUEPRINT-V3.md`](glassbox/GLASSBOX-BLUEPRINT-V3.md) · [`glassbox/DISPOSITION-GPT-GLASSBOX.md`](glassbox/DISPOSITION-GPT-GLASSBOX.md) · [`glassbox/DISPOSITION-GPT-GLASSBOX-V2.md`](glassbox/DISPOSITION-GPT-GLASSBOX-V2.md)

## The house error, owned in the open

GLASSBOX blueprint v1 declared the Yuan et al. extraction code **"NOT FOUND"** and specified the programme's strongest baseline as a reimplementation from the paper. **That was wrong.** GPT flagged it; the house verified it independently against the GitHub API: the repository **`YuanYufeiISCAS/FourierNeuralDistinguishers`** exists, is named by the paper itself, and is now the primary extraction baseline (pinned, with licence/dependency inspection as a named pre-build step — no licence was detected on the repo, so the reuse fencing stands). The miss mechanism is on the record: the ingredient search queried GitHub's index with variants that never surfaced the repo, instead of following the paper's own artifact pointer. The lesson is banked as a standing rule — *check the paper's own pointers before declaring NOT FOUND; a search absence is not an existence result* — and the v1 error is carried visibly in the v2/v3 errata rather than silently rewritten. The full correction lives in [`glassbox/DISPOSITION-GPT-GLASSBOX.md`](glassbox/DISPOSITION-GPT-GLASSBOX.md).

---

## Modules

**WEAKFIELD** — [`weakfield/`](weakfield/) — a module that transplants GLASSBOX's nominator machinery and certified-recipe measurement spine into a different problem: a standing observatory that screens public RSA key corpora and factors only the keys produced by flawed generators (its scope is stated in full on its own page; no claim is made on properly generated keys). The AES distinguisher engine does not transfer — RSA has no rounds to read — and is not used. Gate record: v1 HELD (0.704, the learned screen sat in the judge's seat — PF-2's pattern), v2 **PASS (0.734)** after a role adjustment demoted it to nominator and certifier. Design only — nothing built, nothing executed against any key.

![The GLASSBOX programme — family map](diagrams/programme-map.svg)

*The family, with its gate record on its face: two premises falsified and banked, two candidates held, one pilot withheld, one module passed — design only.*

## Repository inventory

| Path | Contents |
|---|---|
| `README.md` | This narrative |
| `assets/` | The run's own generated artwork (hero diagram, launch poster) |
| `diagrams/` | GLASSBOX architecture · blueprint pipeline · programme map (SVG) |
| `glassbox/` | Blueprint v1, v2, v3 · both GPT dispositions · Phase II GLASSBOX report |
| `scoreboard/` | BUILD-SPEC v1 · GPT spec disposition *(v2 in flight at publication)* |
| `weakfield/` | WEAKFIELD module — weak-key observatory design: module README · architecture diagram (design only) |
| `record/` | RUN-REPORT · CANDIDATES · KEYSMITH-REPORT · CROSS-CANDIDATE-ASSESSMENT · DISPOSITION-GPT-REDTEAM · VERIFY-GPT-LEADS · both domain sweeps · REGATE · FINAL-OUTPUT · BUILD-ORDER-BO-2026-12-04-AES · BUILD-RESEARCH |

**Documents only.** Every file here is text authored by this run. There is no third-party code, data, or model weight in this repository — the provenance fencing specified in the blueprints applies to this repo too. No licence file is included; default copyright applies.

## What happens next

Nothing here builds itself. The standing queue, in order: GPT's focused re-review of GLASSBOX v3 → the pilot decision at the commissioner's desk → BUILD-SPEC v2 lands and takes its own re-review → any build starts only on the commissioner's word. If the tournament ever runs and the optimizer wins, that falsification is the publishable product — the same rule that made PF-1 and PF-2 entries in this record instead of embarrassments outside it.

![Launch poster](assets/launch-poster.webp)

*Run: 2026-12-04 · Method: research agent × synthesis agent × scoring gate · Red team: ChatGPT (advisory) · Commissioner: Darell (Insider77Circle / Redstorm Research)*
