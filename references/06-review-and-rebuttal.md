# Pre-Submission Audit, Cold-Start Replication, Referee Simulation, and R&R Protocol

Use this reference during **Phase A (Stage 3 Persona Council)** and **Phase E (Pre-Submission Audit, Cold-Start Replication, Mock Referee, and R&R Response)**.

## 1. Five-Persona Referee Council

Simulate five distinct academic personas in two rounds (Round 1: independent critiques; Round 2: synthesis and verdict). Full prompt in `assets/prompts/03-persona-council.md`.

| Persona | Core Mandate | Typical Fatal Flaws Caught |
|---|---|---|
| **Mechanism Theorist** | Evaluate whether the economic mechanism is clear, non-trivial, and genuinely distinct from canonical ancestors | Tautological assumptions, trivial comparative statics, relabeled classic models |
| **Mathematical Referee** | Audit formal tractability, equilibrium existence/uniqueness, proof logic, and entailment | Missing interiority/SOC conditions, quantifier swaps, unproved strict inequalities |
| **Economic Intuition Referee** | Judge whether magnitudes, welfare claims, and behavioral stories make real economic sense | Over-claimed welfare, implausible magnitudes, proxy-mechanism mismatch (EC6) |
| **Journal Positioning Referee** | Assess fit with target journal tier (Top-5, top field like *TEJ/EE/AEJ/JAERE*, or general interest) | Contribution buried, wrong audience framing, excessive peripheral tables |
| **Brutal Skeptic** | Actively attack the paper's weakest link and build the strongest rejection case | Confounding policies, endogenous selection, reverse causality, fragile pre-trends, weak IV |

## 2. Gate 6: Mathematical and Formal Review (Pre-PDF / Pre-Submission)

Full prompt in `assets/prompts/gate-06-math-review.md`. Run before compiling the final PDF or submitting any paper with formal theory:

1. **Statement Classification:** Ensure equilibrium conditions, FOCs, and accounting identities are never wrapped in `Proposition` or `Theorem` environments.
2. **Independent Re-Derivation:** Re-derive every displayed FOC, closed-form solution, and comparative static from model primitives without copying the draft's intermediate steps.
3. **Symbol Consistency:** Verify every symbol is defined before first use and maps to exactly one mathematical object.
4. **Statement-Proof Match:** Confirm the proof proves the exact statement, including quantifiers and strict vs. weak inequalities.
5. **Domain and Boundaries:** Check for division by zero, logs of non-positive values, and missing interiority conditions.
6. **Printed Entailment Check:** Re-run the 9-link Entailment Ledger on the exact wording printed in the manuscript.

Self-correction limit: Typos, notation slips, and non-directional algebra slips may be fixed directly and logged; any change to hypotheses, quantifiers, strictness, or claim classification is SUBSTANTIVE and requires explicit researcher approval.

## 3. Empirical Referee Defense Quick-Matrix (From DID / IV / FE / Mechanism Manuals)

| Attack Vector | High-Frequency Referee Critique | Publication-Grade Remedy |
|---|---|---|
| **Staggered / Switching DID** | "TWFE has negative weights / forbidden comparisons" | Switch primary estimator to `csdid`/`xthdidregress aipw`, `did_imputation`, or `did_multiplegt_dyn`/`xtswitchdid`; report Goodman-Bacon (`estat bdecomp`) in appendix |
| **Pre-Trends & Power** | "Insignificant pre-trends could just be low power (Roth 2022)" | Add `sup-t` uniform bands, TOST equivalence test, and `HonestDiD` ($\Delta^{RM}(\bar{M})$ breakdown value) |
| **Weak IV** | "Clustered first-stage F is below modern thresholds" | Report Olea-Pflueger effective F (`weakivtest`), Lee et al. (2022) `tF` or Anderson-Rubin (`weakiv`/`boottest`) weak-IV-robust CIs |
| **IV Exogeneity** | "Hansen J is insignificant, so IV is valid" / "Weather IV violates exclusion" | Never rely on Hansen J alone (consistency $\neq$ exogeneity); add zero-first-stage placebo, `plausexog` sensitivity bounds, or `imperfectiv` bounds; audit Mellon (2025) pathways |
| **Fixed Effects** | "Industry-adjusted Y / two-step residual Y / over-inflated magnitude" | Replace with raw Y + explicit FE (`reghdfe`); run one-step regression; interpret effect size using **within-SD** (Mummolo-Peterson 2018; Breuer-deHaan 2024); use `ppmlhdfe` for zeros/counts |
| **Mechanism Analysis** | "Baron-Kenny stepwise mediation has post-treatment bad-control bias" | Replace with same-design $D \to M$, pre-treatment exclusive heterogeneity (`suest`), competing-channel exclusion (TOST + `rwolf`), and Kwon-Roth (2026) full-mediation test |

## 4. Pre-Submission Self-Check (Layer 0.6 + Empirical + Cold-Start Replication V10)

Run this checklist before sending a manuscript to co-authors or a journal:

- [ ] **First 5 sentences:** Do the abstract and introduction state the question, literature gap, identification strategy, main estimate with economic magnitude, and policy implication within the first five sentences?
- [ ] **No lab-log narration:** Are chronological process phrases ("we first tried A, then switched to B") completely removed?
- [ ] **One job per table/figure:** Does every main-text table/figure serve one clear argumentative task (baseline, identification, alternative explanations, mechanism, or heterogeneity)?
- [ ] **Referee-mandatory diagnostics present:** Are pre-trends/HonestDiD, weak-IV effective F/AR, placebos, clustering/wild bootstrap, within-SD magnitudes, and attrition addressed in the main text or cited appendix?
- [ ] **Zero unrequested liability:** Does any sentence accidentally widen the paper's burden of proof or frame a local null as a global design failure?
- [ ] **Clean conclusion:** Does the conclusion reinforce only what was identified, how large it is, and why it matters, without adding new limitations?
- [ ] **Citation and number lock:** Are 100% of citations verified online and 100% of numbers/tables cross-checked against final estimation logs?
- [ ] **Cold-Start Replication Audit (V10):** Can a third party reproduce every table and figure from raw data using only `README.md` + `master.do` / locked environment in a fresh directory without oral instructions?

## 5. R&R Response-to-Referees Protocol

1. **Acknowledge limits first, then deliver concrete fixes:** Referees dislike defensive stonewalling; every substantive remedy should map to a new table, figure, or bounded sensitivity check.
2. **Triage every comment** into: (a) Must-do empirical/theoretical revision, (b) Framing/clarification fix, or (c) Respectful disagreement backed by data/theory.
3. **Lead each response with the direct answer and action taken** (1-2 sentences), followed by the exact manuscript location (Section, Page, Table/Figure) and exact verified quantitative result.
4. **Distinguish qualitative direction from quantitative share:** Proactively downgrade causal-share claims (e.g., mediated share) when untestable assumptions are required.
5. **Apply Academic Humanizer discipline:** Cut sycophantic filler ("We are deeply grateful for this extraordinarily insightful comment") and never promise unrun checks.
