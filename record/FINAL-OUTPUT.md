# FINAL OUTPUT — AES RUN, CYCLE 2 (2026-12-04)

## The programme after two cycles, honestly stated

Two candidates entered. Neither passed the re-gate. Both survive as precisely-scoped research questions with their falsifiers named, their baselines raised twice, and their first experimental stages fully specified:

- **KEYSMITH — HELD at 0.636** (novelty floor met; evidence is the binding constraint). Its mechanism is 90-year-old adaptive design transferred to a new domain; its unoccupied contribution is the *measurement*: does a diagnosis-driven agent make better experiment decisions than the best automated optimizers, at matched budgets, graded by full-information replay?
- **GLASSBOX — HELD at 0.614** (novelty floor missed). Its machinery is standard kit and its oracle pattern dates to PIRL (2018); what survives is a novel composition on an unoccupied target, a chunk-aware complexity metric with real human-factors evidence behind it, and a methods study whose value only demonstrated performance can settle.
- **The C1–C4 integration experiment** — confirmed unoccupied across every field swept; runs as arms inside KEYSMITH Stage 1, not as a merger.

Full scoring and reasoning: REGATE.md. GPT's verdict stands as the programme summary: two valuable research questions, not two validated systems.

## The application to build (per Darell's build directive, 2026-12-04)

The final output converges on one buildable artifact — the thing both candidates need and neither field has:

### THE TOURNAMENT — a decision-quality measurement application for DL-SCA campaigns

A working application that runs the matched-budget experiment tournament over stored side-channel traces (ASCAD AES-128, DPAv4 AES-256):

- **Controllers (arms):** static schedule · AISY+BO · AutoProfile-style BO · FABOLAS-style multi-fidelity governor · full agent (diagnosis layer + governor) · agent-minus-LLM and agent-minus-governor ablations · C1–C4 analytical-assistance arms.
- **Governor core:** stochastic experiment selection over an expected-key-rank-reduction objective, **propensity logging on every decision** (without it, grading is mathematically impossible — Cycle 2 requirement R2).
- **Grader:** full-information replay over stored traces (Shields-style) as the primary decision-quality estimator; injected-failure ground truth for diagnosis accuracy; doubly-robust fallback for any irreplaceable captures.
- **Ledger:** every decision, diagnosis, budget debit, and outcome hash-chained — the campaign record *is* the publishable evidence.
- **Component interface:** the typed analytical-component slot (statistic · confidence · complexity · calibration · provenance) with in-loop validation — GLASSBOX's Stage 0 synthesiser plugs in here when it exists; extraction and human-authored statistics are the standing controls.

This application *is* KEYSMITH Stage 1 as software. Building it produces the evidence the re-gate is waiting on, whichever way the result falls — including if the answer is "the optimizer wins," which is itself a publishable falsification.

**Build route (Darell's named stack):** a tool-pairing step to discover/pair the MCP servers the build needs (data handling, compute, GitHub, storage); GitHub resources as ingredients (ASCAD tooling, existing SCA frameworks such as AISY/sca-library ecosystems, BO libraries — read and vetted, never blindly executed); a skill-routing step to compose the build's skill set through its gated composition process. Prototype scope: local, stored traces only, no hardware capture, no live targets — a measurement instrument, not an attack tool aimed at anything.

**What the build does NOT do:** no AES-192 claims (no dataset exists; a capture campaign is a separate, costed decision), no wagering-style shortcuts, no publishing — results return to Darell's desk and the re-gate.
