# DISPOSITION — GPT focused re-review of GLASSBOX-BLUEPRINT-V2 (2026-12-04)

**GPT verdict: PILOT STILL WITHHELD.** V2 "a substantial improvement"; the eight-component architecture survives; most R1–R10 objections addressed. Delivered by Darell pasting GPT's answer into chat (the browser route was blocked by a Google 2-Step lockout — "too many failed attempts," retry in a few hours — so Darell ran the re-review himself).

**NOTE: the pasted verdict is TRUNCATED** — it ends mid-sentence inside "New Defects Introduced by V2," item 2 ("The Auditor's certification…"). Items 2–3 of the new-defects list and any closing lines were not received. Remainder requested from Darell 2026-12-04; this disposition covers what arrived.

## R-by-R grades
- **CLOSED:** R2 (Yuan baseline corrected) · R4 (Stage 0.5 independent governance) · R6 (chunk complexity demoted) · R9 (registry cannot authorise).
- **PARTIALLY CLOSED:** R1 · R3 · R5 · R7 · R8 · R10.

## Critical remaining corrections (GPT, accepted as the v3 repair list)
1. **R1/K4 cross-track defect (also New Defect #1):** v2 separates Track A (faithful reproductions) from Track B (harmonized head-to-head) but AT-0.1/K4 then compare Track B synthesis against Track A references — equal rounds/sample sizes don't equalise conditions when input differences and data representations differ. Fix: K4 compares synthesis against reference implementations running on the SAME Track B corpus/configuration; Track A stays reproduction-only.
2. **R3 precision:** specify paired comparisons on identical examples; key-level clustering/variance treatment; construction of Holm-adjusted simultaneous CIs; the equivalence vs non-inferiority distinction (also flagged under K4). Freeze the actual inference procedures; recalculate power for the planned comparisons.
3. **R5/R8 boundary:** the Auditor requires certification-distribution equivalence tests but the certification pool is harness/Custodian-only. Fix: define the Auditor's harness-side execution, post-freeze timing, permitted inputs, report-only outputs; freeze numerical false-negative acceptance limits for every headline validation stratum.
4. **R7 residuals:** K3 — interpretability parity margin, rating scale, measurement procedure not numerically specified. K5 — coverage metric + calculation procedure insufficiently defined. K6 — "certification point estimate inside validation CI" is not a specified generalisation test; define explicit tolerance + inference procedure. K4 — per correction 1.
5. **R10 completion:** document the Yuan repo's upstream code and trained-weight origins + dependency-level licence records before execution.

## New defects introduced by v2 (complete — remainder supplied by Darell 2026-12-04)
1. K4 reintroduces the cross-track comparison R1 was designed to eliminate. (Same as correction 1.)
2. The Auditor's certification-data access is not reconciled with the R8 isolation boundary. (Same as correction 3.)
3. K3's interpretability measurement is internally inconsistent: rankings + restatement tasks in one section, mean ratings + a parity margin in another — no unified measurement contract. (Feeds correction 4/K3.)

## What GPT explicitly accepts (genuinely resolved)
R2 (Yuan implementation = primary baseline) · R4 (independent custody, post-freeze construction, inexpressible-target test) · R6 (node count controls optimisation; chunk score demoted pending calibration) · R9 (registry blocks, never authorises) · R1's two-track architecture itself, subject to the K4 correction. "The overall architecture does not need another redesign."

## GPT final recommendation
**PILOT STILL WITHHELD — CORRECT THE PROTOCOL, NOT THE ARCHITECTURE.** Preserve the eight-component design, test-run-first approach, Yuan baseline, EACirc controls, planted-target benchmark, three-pool certification. Next revision concentrates on: K4 repair + track separation · completing the statistical inference procedures · the Auditor/harness interface + error-rate thresholds · K3/K5/K6 fully executable · outstanding provenance records. Then a focused re-review. **"No original research premise has been falsified by this review. GLASSBOX remains a legitimate, narrowly scoped experimental hypothesis."** A successful pilot would establish comparative feasibility on the specified reduced-round targets only — not general discovery, not superiority over all extraction, not full-round AES. **Final position: "Preserve GLASSBOX. Do not kill it."**

## House read
The remaining items are precision defects in the protocol's statistical and boundary machinery, not architectural objections — the shape is settled; what remains is making five procedures numerically exact. This is a bounded v3 patch (adjustment within the same candidate; kill conditions unchanged in substance). No score changes; GLASSBOX remains HELD pending the pilot decision, which remains Darell's after a clean GPT pass.
