# WEAKFIELD — a standing observatory for RSA keys from flawed generators only

> **STATUS: DESIGN ONLY — PROOF OF CONCEPT RECORD.**
> **Nothing in this module has been built. No code, no runs, no keys tested.**
> **Nothing has been executed against any key — real, test, or anyone else's.**
> WEAKFIELD is a design produced by the same governed research method as the rest of this repository, published the same way: as a paper, with its gate record and its kill conditions attached.

## What this is, in plain English

Almost every RSA key in the world was generated correctly, and those keys are untouchable — the arithmetic on that is in the scope section below, and this module does not pretend otherwise.

But a small fraction of RSA keys were **born broken**. A router with a starving random-number generator. A smartcard whose primes were built following a pattern. Two devices, on opposite sides of the world, that accidentally generated the *same* prime number. Keys like that look identical to good keys — same length, same format — but they can be factored, sometimes in seconds, with published mathematics and ordinary computers.

**WEAKFIELD is a system for finding those keys, continuously, and proving what it found.** It sweeps the public key corpora (Certificate Transparency logs, public SSH scan data — keys that are public by design), runs a battery of proven deterministic tests over them, factors the keys that fall, and publishes a certified, replayable record of every run: which battery version, which corpus, what hit-rate per flaw class. A small learned component — inherited from GLASSBOX — watches the keys the battery *cannot* explain and proposes candidate fingerprints for **new** families of broken generators. It proposes. It never decides. Only arithmetic decides.

The one-sentence version: **a metal detector for the small population of RSA keys that were manufactured wrong, swept across the whole public beach — with a machine that suggests where to dig next, and plain math that decides whether anything is actually buried there.**

## The scope, stated in full — never abbreviated

**Target class: RSA keys of any size, including 2048-bit, that were produced by flawed generators** — the shared-prime class, the structured-prime (ROCA) class, the close-prime (Fermat) class, the small-factor class, and the known-blocklist classes. That is the whole claim.

**No claim is made on properly generated keys, and general factoring is explicitly out of scope.** The wall, in numbers: factoring RSA-250 (829 bits) cost **2,700 core-years** (Boudot et al., 2020). The standard complexity heuristic puts a general 2048-bit modulus near **10^14 core-years** — a million sustained volunteer cores would need on the order of 10^8 years. No mechanism found in this run's thirteen-domain sweep touches that exponent. Any future proposal claiming otherwise gets the treatment PF-1 taught this programme: *produce the two primes, or it is filed as a rumor.*

## Architecture

![WEAKFIELD v2 architecture](diagram.svg)

Six components, two invariants — **deterministic confirmation or nothing**, and **every claim ships its recipe**:

1. **Corpus ingest + dedup** — CT log deltas and public SSH corpora, collapsed to a deduplicated modulus set with provenance per key.
2. **Deterministic battery** — per-key checks for the known classes (the badkeys battery: Debian, ROCA fingerprint, Fermat, Wiener, blocklists). Judge for known classes.
3. **Batch layer** — product/remainder-tree batch GCD over the whole corpus (shared primes), prefix-bucketed neighbour Fermat tests over sorted moduli (only same-bucket moduli are ever compared), bounded ECM on small-factor suspects. Judge for relational classes.
4. **Nominator (GLASSBOX, transplanted)** — consumes the residuals: the keys and clusters components 2–3 leave unexplained. Clusters them by generator "accent" — modulus metadata, certificate features, vendor clustering — and emits *readable* candidate fingerprints for new generator families. A candidate enters the battery only after deterministic confirmation on labelled keys.
5. **Certified-recipe spine (GLASSBOX, transplanted)** — every run publishes its recipe: battery version, nominator version, corpus hash, per-class counts and hit-rates, and a replay bundle, so any third party can re-run the run and audit the claims.
6. **Disclosure queue** — factored keys clustered by vendor/device family (a shared prime is a shared exposure; the clustering is outbreak investigation) for coordinated notification, following the 2012 protocol: notify the vendor, never publish private keys.

Data flow: corpus → (2) + (3) judge → residuals → (4) nominates → deterministic confirmation → the battery grows → (5) certifies the whole run → (6) discloses.

## What it inherits from GLASSBOX — and what it does not

**Inherited, as modules:**

- **The nominator machinery.** GLASSBOX's interpretable-synthesis artifact class — a small, readable program whose reasoning can be audited — re-pointed from reduced-round cipher output to key-corpus metadata. Interpretability survives in the only seat where it is safe: a nominated fingerprint must be a readable, testable statement about modulus structure, or it cannot enter the battery.
- **The certified-recipe measurement spine.** GLASSBOX's discipline that a result is a recipe with measured rates on a named corpus, replayable by anyone — transplanted whole. The hit-rate time series is the observatory's real product: it measures whether the flawed-generator population is shrinking toward zero.
- **The falsification discipline.** Pre-registered kill conditions, scoped claims written in full, falsifications banked as products. Below, in writing.

**Not inherited:**

- **The AES distinguisher engine.** GLASSBOX's core object — an interpretable distinguisher over reduced-round cipher output — has **no RSA analogue**. RSA has no rounds, no diffusion, no per-round margin to strip. It stays in AES land; nothing in this module uses it, and the architecture is designed so nothing needs to.
- **Any learned component in the judge's seat.** That was v1's error (see the gate record) and PF-2's falsified pattern before it: a learned component credited with discrimination that the deterministic layer performs. In v2 the learned layer nominates and certifies. Arithmetic judges.

## The judge is prior art — credited, not claimed

Every test that is allowed to declare a key weak already exists, is published, and is inherited here by name:

- **Batch GCD** (Bernstein's product/remainder trees) — Heninger, Durumeric, Wustrow & Halderman, *"Mining Your Ps and Qs,"* USENIX Security 2012: one batch computation over ~6 million moduli factored the private keys of **0.50% of TLS hosts** in ~1.3 hours of compute, because different keys secretly shared a prime.
- **ROCA** — Nemec, Sýs, Švenda, Klinec & Matyáš, ACM CCS 2017: Infineon-generated primes carry a fingerprint readable from the public key alone; ~760,000 keys confirmed vulnerable; factoring priced at ~$76 (1024-bit) to ~$40k (2048-bit worst case) at 2017 cloud prices. Properly random primes are unaffected — the authors say so themselves.
- **badkeys** — Böck, 2022–present: the maintained open-source battery for the known classes (Debian weak keys, CVE-2008-0166; ROCA; keypair/GitKraken; Fermat; blocklists). In 2022 badkeys' screening surfaced an entirely new flaw class — Rambus printer firmware generating primes too close together (CVE-2022-26320), factorable by Fermat's method. That discovery was **human-driven**: a person noticed, through a screening tool. Automating that noticing is WEAKFIELD's open ground.
- **Bäumer et al.**, ACM CCS 2025: a 31.6-million-key re-run over SSH client keys (batch GCD extended with ECM follow-up) — hundreds of broken keys. The population is real, and far thinner than 2012's. This module's framing accepts that measurement rather than assuming 2012 rates.

## Collision result — what is actually new here

Checked against the record in the originating run's sweep:

- **One-shot batch screening at scale: EXISTS** (2012; re-run 2025). Inherited.
- **Per-key known-flaw checking: EXISTS** (badkeys). Inherited — its corpus is an input here, not a competitor.
- **A standing weak-key observatory with certified, replayable per-run rates: NOT FOUND.** The studies are one-shot; the services are lookups. Nobody publishes measured hit-rates per flaw class, per corpus, run over run.
- **Automated discovery of new generator families: NOT FOUND.** The one precedent (the Fermat class, 2022) was a human discovery through a screening tool.

The novelty claimed is the configuration — observatory + nominator loop + certified recipes — not any factoring mechanism. Novelty class, in this repo's taxonomy: **novel composition** over inherited parts.

## Gate record

Scored by the programme's gate (novelty .30 / coherence .20 / feasibility .20 / redundancy-safety .15 / evidence .15; pass requires weighted ≥ 0.65 **and** novelty ≥ 0.60 **and** redundancy-safety ≥ 0.60):

| Version | Novelty | Coherence | Feasibility | Redundancy-safety | Evidence | Weighted | Verdict |
|---|---|---|---|---|---|---|---|
| WEAKFIELD v1 | 0.55 | 0.72 | 0.85 | 0.70 | 0.80 | 0.704 | **HELD** — novelty below the 0.60 floor |
| WEAKFIELD v2 | 0.63 | 0.75 | 0.85 | 0.72 | 0.78 | **0.734** | **PASS** |

**Why v1 was held, on the record:** the design placed the learned Glassbox screen in the judge seat — routing keys to factoring on a learned verdict — which duplicated the seat the deterministic battery already occupies for every known class, and drifted toward PF-2's banked-falsified pattern (a learned component as the discriminator). The one genuinely unoccupied joints — standing observatory, certified recipes, new-family triage — were in v1's blueprint but were not what its architecture made load-bearing.

**The adjustment (bounded recursion, role adjustment):** the screen was demoted from judge to **nominator**, and given the second unoccupied job, **certifier**. The deterministic layer became the sole judge. Re-gated from scratch; no score carried over. That is the design on this page.

A gate pass certifies that a candidate is worth the commissioner's prototyping decision. It authorizes nothing by itself.

## Falsifiers — pre-registered, binding

- **The population falsifier.** Two consecutive quarterly fresh-corpus runs (CT-scale, ≥ 10M keys) with a factorable fraction below **10⁻⁵** → the harvestable-subpopulation premise dies. The 2025 data already warns the population is depleting; the observatory is designed to measure that decline honestly rather than live off 2012's numbers.
- **The nominator falsifier.** On the labelled corpus, leave-one-family-out: if the nominator shows no lift over random cluster ordering at surfacing a hidden family as a confirmable fingerprint → the GLASSBOX layer is decoration. It is removed, the falsification is banked, and the deterministic observatory survives it.

## The toy-scale test that decides whether the Glassbox layer lives

Stage 0 (days, one workstation): assemble the labelled corpus — known-weak keys (Debian weak-key lists, ROCA test vectors from the CRoCS suite, Fermat-class keys from the CVE-2022-26320 disclosure, synthetic shared-prime and small-factor families) plus sound keys sampled from CT. Wire the deterministic battery (badkeys + batch GCD + bounded ECM) as ground truth.

Stage 1: the leave-one-family-out benchmark — for each known family in turn, hide it, run nomination over the remainder plus sound keys, and score whether the hidden family surfaces as a confirmable fingerprint. That experiment, and nothing grander, decides whether the nominator earns its seat. Stage 2 (standing loop, weekly CT deltas, certified recipe per run, disclosure queue) is gated on Stage 1 lift.

## Standing constraints

- The target class is written in full in every artifact this module ever produces. No abbreviation, no drift toward "cracking RSA."
- No learned verdict is ever a finding. Deterministic confirmation, or the key is not reported.
- No retention of factored private keys beyond the disclosure workflow; factored private keys are never published.
- Any future proposal to let a learned component judge keys returns to the gate as a new candidate. It does not inherit this pass.

---

*Module of the GLASSBOX programme · Originating run: 2026-12-08 (Agent X cross-domain needle-push: thirteen domains swept, four candidates gated) · Method: research agent × synthesis agent × scoring gate · Commissioner: Darell (Insider77Circle / Redstorm Research)*
