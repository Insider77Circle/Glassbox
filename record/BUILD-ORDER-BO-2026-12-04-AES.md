# BUILD ORDER BO-2026-12-04-AES

**Issued:** 2026-12-04, by Darell (commissioning authority). **Issued to:** the research team (the research agent explores · the synthesis agent synthesizes · the scoring gate scores · GPT red team advisory). **Status:** ACTIVE — this order feeds the full residue of the AES run back into the team as its next input (the feedback step: the loop's output becomes the loop's next input, with nothing dropped silently).

## THE GOAL — in the commissioner's words

> **"Building a robust decryption application is our goal here."**

This order pushes that goal at full ambition. The team is directed to pursue the strongest decryption application the evidence and physics allow — and to keep pushing the boundary of what "robust" can honestly mean: more implementations, harder targets (masked, desynchronised, noisy), fewer traces, verified keys, reproducible results. Where the team finds the goal can be pushed further than the current design allows, it says so with evidence and pushes. Where it finds a wall, it names the wall with evidence — it does not quietly shrink the goal, and it does not pretend the wall isn't there.

## SCOPE — what "decryption application" means against this run's evidence

The application's decryption surface is **AES key recovery from physical implementations** — side-channel campaigns (power/EM leakage) against devices running AES-128 and AES-256, governed and measured to the SCOREBOARD standard (FINAL-OUTPUT.md). Robust means: works across implementations and hardening levels, at matched and minimised trace budgets, with independent key verification, a hash-chained campaign ledger, and decision quality graded by full-information replay.

**Standing boundary (not repealed by this order):** premise failure PF-1 is banked and lineage-permanent — full AES key recovery from ciphertext alone is falsified by the record (best full-round attack remains the 2011 biclique line). This order does not authorise claiming, implying, or designing toward ciphertext-only AES decryption. **Push clause:** if the research agent finds NEW primary evidence that genuinely reopens any part of that question, it reports it as a premise challenge with sources — it never assumes it, and the claim enters no document until it survives the gate.

## EVIDENCE BASE — the data being fed back (all of it, nothing cherry-picked)

Run folder: `runs/2026-12-04-ai-aes-cryptanalysis/` (local run archive)
- Phase I: RUN-REPORT.md · CANDIDATES.md · PAPER-BLUEPRINT.md (18 seeds, 9 collision deaths, PF-1/PF-2 banked)
- Phase II: phase2/KEYSMITH-REPORT.md (PARTIALLY NOVEL 0.612) · phase2/GLASSBOX-REPORT.md (PARTIALLY NOVEL 0.595) · phase2/CROSS-CANDIDATE-ASSESSMENT.md (DO NOT FUSE; disagreement mining as one ablation arm)
- GPT red team: phase2/DISPOSITION-GPT-REDTEAM.md (PROCEED WITH NAMED CHANGES; Changes 1–6; five-class novelty taxonomy adopted; no scores carried forward)
- Cycle 2: cycle2/VERIFY-GPT-LEADS.md (AutoProfile verified as mandatory baseline; CEGIS = exact mechanism match; 2 GPT citation errors corrected) · cycle2/SWEEP-KEYSMITH-DOMAINS.md (governor lineage Thompson→Lindley→knowledge-gradient→BALD→FABOLAS; the decision-quality measurement unoccupied in every field; R1–R5) · cycle2/SWEEP-GLASSBOX-DOMAINS.md (PIRL 2018; standard-kit machinery; chunk-aware complexity metric; planted-target sealed evaluation) · cycle2/REGATE.md (KEYSMITH HELD 0.636 · GLASSBOX HELD 0.614 · C1–C4 confirmed unoccupied) · cycle2/FINAL-OUTPUT.md (the SCOREBOARD application definition) · cycle2/BUILD-DIRECTIVE.md (tool pairing + GitHub resources + skill routing as the build route)

## WORK ITEMS

**A1 — the research agent: deep research for the build (push hard).** Everything a robust build needs, found and vetted, not assumed:
- Datasets: ASCAD (fixed/variable key), DPAv4, and any further public AES trace sets (incl. ASCADv2 status) — provenance, licence, sizes, hardening coverage. The AES-192 gap: cost a ChipWhisperer-class capture campaign as a separate line item (first public AES-192 dataset is itself a publishable artifact) — costed, not assumed.
- Frameworks/components on GitHub: AISY, open SCA tooling (e.g. sca-library / lascar-class frameworks), BO libraries (the AutoProfile/FABOLAS patterns), knowledge-gradient/EIG implementations — read the code, note licences, maintenance state, and what each would actually contribute. (Standing rule: GitHub read directly via signed-in browser and/or verified API; a failed API call is never evidence.)
- Controller prior art as build ingredients: AutoProfile's BO customisation, FABOLAS's multi-fidelity rationing, knowledge-gradient acquisition — what is reusable as published method vs what must be implemented.
- The diagnosis layer: what LLM-agent SCA work (Gurram ePrint 2026/1085; DKG ePrint 2026/2838, public code) exposes that the build can legitimately learn from — clean-room, never copied blind.

**A2 — the research agent: MCP + capability reconnaissance for the build.** Through the tool-pairing route (Darell's named stack): which MCP servers pair with this build's needs (GitHub, filesystem/data, compute, databases for trace storage, experiment tracking)? Present pairings as proposals with what each unlocks — installs only on Darell's per-item word via capability-vetting discipline.

**M1 — the synthesis agent: the build specification.** Synthesise A1/A2 into a buildable spec for the application (working name SCOREBOARD): architecture (tournament engine, stochastic governor with propensity logging, replay grader, diagnosis layer, typed analytical-component interface, hash-chained ledger), module list mapped to GitHub/MCP ingredients, a skill-routing composition proposal for the skills the application runs on, build increments ordered so each produces evidence (governor+grader first — the measurement spine before the agent), and per-increment acceptance tests.

**M2 — the synthesis agent: the push annex.** Where can the goal be pushed beyond the FINAL-OUTPUT design — harder target classes, cross-implementation transfer as a headline feature, the AES-192 capture campaign, GLASSBOX Stage 0 feeding C3/C4 — each with its evidence, cost, and the gate it must survive. Ambition is required; unpriced ambition is not.

## ACCEPTANCE TESTS

1. Every component named in the spec exists as cited (repo/paper/dataset verified at the source) — zero phantom ingredients.
2. The spec implements Cycle 2 requirements R1–R5 (raised baselines incl. AutoProfile + FABOLAS-style governor arms; stochastic governor with propensity logging; learn–confirm two-budget accounting; replay-first grading; governor lineage cited in the field's vocabulary).
3. Kill conditions carried forward unchanged: KEYSMITH KC1 (baseline parity ⇒ the agent claim dies, falsification published as the result) and the GLASSBOX K-series as revised; no kill condition relaxed by this order.
4. The five-class novelty label is attached to every capability claim in the spec.
5. Nothing in any output claims or implies ciphertext-only AES decryption (PF-1 boundary).

## AUTHORITY LIMITS

Research and specification only under this order. No installs, no credentialed services, no code execution against third-party systems, nothing published. The build itself starts on Darell's word at the spec. GPT red team gets the spec before any build decision (standing loop discipline).
