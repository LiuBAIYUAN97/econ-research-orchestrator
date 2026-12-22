# Theoretical Modeling and Empirical Companion Pipeline

This reference summarizes the structured modeling workflow adapted from **pAI-Econ v1.5**. Full stage and gate prompts live in `assets/prompts/`; templates live in `assets/templates/`.

## 1. Two Modeling Modes

| Dimension | `theory-development` (Default) | `empirical-companion` |
|---|---|---|
| Research question | Open to broadening, reframing, generalization | Locked to researcher's empirical story (`empirical_scope.md`) |
| Model scale | As rich as theory requires | Minimal coherent model deriving target hypotheses (`minimality_check.md`) |
| Propositions | Full theoretical suite (E/U/C/W/M/B) | One proposition per target hypothesis; extras deferred to `scope_notes.md` |
| Counterexamples | Broad parameter-space search | Priority on claimed empirical domain; out-of-domain reversals logged in `scope_notes.md` |
| Numerical simulation | Offered on own merits at HiL-N1 | Suggested only under specific triggers |
| Manuscript target | Full theoretical working paper skeleton | 3-5 page Conceptual Framework section (3.1 Environment, 3.2 Model, 3.3 Predictions/Hypotheses) |

**Core principle of Empirical Companion:** Constrain scope, not rigor. Never launder assumptions (`ADDED-FOR-TARGET` audit) to match an empirical regression sign. If a target hypothesis cannot be derived without an extra condition, output `TARGET HYPOTHESIS NOT DERIVED` with the minimal sufficient condition and let the researcher choose `ACCEPT CONDITIONAL`, `ADD ASSUMPTION`, or `REVISE EMPIRICS`.

## 2. Stage-by-Stage Orchestration Table

| Stage | Prompt File (`assets/prompts/`) | Key Output | Gate After | HiL Checkpoint |
|---|---|---|---|---|
| 0 | `00-intake.md` | `research_intake.md` | - | - |
| 0-EC | `ec-00-empirical-scope-lock.md` | `empirical_scope.md` (EC only) | - | Max 3 questions if fields missing |
| 1 | `01-puzzle-refinement.md` | `research_puzzle.md` | - | **HiL-1** (APPROVE / REDIRECT / CLARIFY) |
| 2 | `02-literature-positioning.md` | `literature_positioning.md` | **Gate 1** (`gate-01-novelty-risk.md`) | - |
| 2a | `02a-empirical-reality-check.md` | `empirical_reality_check.md` | **Gate 1b** (Reality Fit) | **HiL-2** (APPROVE / ADJUST / SCOPE DOWN / REFRAME / REROUTE) |
| 3 | `03-persona-council.md` | `persona_council.md` | - | **HiL-3** (APPROVE / OVERRIDE / REVISE) |
| 3b | `03b-canonical-model-match.md` | `canonical_model_match.md` | **Gate 2b + 2c** (Canonical Fit + Lineage) | - |
| 4 | `04-model-primitives.md` | `model_primitives.md` (+ EC `minimality_check.md`) | **Gate 2** (Model Coherence) | **HiL-4 HARD STOP** (Equilibrium concept confirmation) |
| 5 | `05-assumption-audit.md` | `assumption_audit.md` | - | - |
| 6 | `06-proposition-generator.md` | `candidate_propositions.md` (+ EC `empirical_theory_map.md`) | **Gate 3** (+ **Gate EC** in EC mode) | **HiL-5** (Proposition / EC Checkpoint + Evidence Table) |
| 7 | `07-proof-sketch.md` | `proof_sketches.md` | **Gate 4** (Proof Integrity + Entailment) | **HiL-N1** (Opt-in numerical simulation: YES / NO / PLAN ONLY / CUSTOM) |
| 7b | `07b-numerical-simulation.md` | `numerical_simulation_report.md`, code, CSV, PNG/PDF | **Gate 4b** (Numerical Integrity) | **HiL-N2 HARD STOP** (Approve plan before code) + **HiL-N3** (Results review) |
| 8 | `08-counterexample-finder.md` | `counterexamples_and_edge_cases.md` | **Gate 4R** (Revised claims only) | **HiL-6** (Counterexample resolution) |
| 9 | `09-economic-interpretation.md` | `economic_interpretation.md` | **Gate 5** (Economic Meaning) | - |
| 10 | `10-manuscript-skeleton.md` | `manuscript_skeleton.md`, `.tex`, `.pdf` | **Gate 6** (Math Review before PDF) | DONE |

## 3. Entailment Ledger (9 Links)

Load `assets/prompts/entailment-ledger.md` at Gates 3, 4, 4R, and 6. Check every claim across nine links:

- **L1 Necessity:** Are stated conditions actually needed for the stated direction?
- **L2 Sufficiency:** Do stated assumptions genuinely imply the conclusion?
- **L3 Strictness:** Does a strict inequality (`>`, `<`) have an explicit exclusion of the equality configuration?
- **L4 Sign Arithmetic:** Are all signs in comparative statics and cross-partials algebraically consistent?
- **L5 Factor Positivity:** Are denominators, weights, and multiplicative factors proven strictly positive?
- **L6 Local to Global:** Does a local derivative actually justify a global monotonicity claim?
- **L7 Quantifier Order:** Are `for all` and `there exists` in the exact order proved?
- **L8 Corner Coverage:** Are boundary/corner solutions ruled out by Inada/interiority conditions or explicitly handled?
- **L9 Definition Identity:** Does the symbol in the proposition match its exact primitive definition?

Also run the 9-item support/distribution checklist (density positivity, support connectedness, interior threshold, product support, finite moments, positive variance, conditioning set measure, atoms, policy invariance) and boundary satisfiability checks.

## 4. Gate EC Checks (Empirical Companion Mode)

Load `assets/prompts/gate-ec-empirical-alignment.md` after Gate 3:

- **EC1:** Every main proposition maps to at least one empirical result.
- **EC2:** Every target hypothesis is derived from the model.
- **EC3:** No extra mechanisms unlinked to the empirical analysis.
- **EC4:** No excess assumptions beyond what the empirical paper requires.
- **EC5:** Heterogeneity propositions match empirical interaction/subgroup tests.
- **EC6 (Non-Downgradable):** Mechanism proposition and empirical mechanism test measure the exact same economic object.

## 5. Proof-Code Independence (Stage 7b and Stage 8)

Load `assets/prompts/proof-code-independence.md` before writing simulation or counterexample scripts:

- Verification code must not import the author's regime classifiers or feasible-region boundaries.
- Derive separate KKT/optimality systems for each model variant.
- Report `usability_ratio` (must be >= 0.5) and independence grade (`I0`-`I4`; `I3`/`I4` cannot support `VERIFIED`).
- Stage 8 requires executable counterexample scripts (or explicit symbolic constructions) for every CORE claim; prose assertions do not count.
