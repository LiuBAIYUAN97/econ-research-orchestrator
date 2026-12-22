# Standing Rules, Quality Gates, and Agent Governance Reference

This reference consolidates the non-negotiable epistemic, mathematical, empirical, and agent-governance rules from **pAI-Econ v1.5**, **Academic Humanizer (Economics Edition)**, and **《社会科学研究 Agent Skills 手册 · 通用版 2026》**.

## 1. Zero Unverified Citations

Never insert a citation into any output (literature review, proposition notes, manuscript draft, LaTeX bibliography, or chat summary) unless verified via live web search or primary document inspection in the current session across:

- Exact title
- Author names and publication year
- Journal/publisher, volume, issue, and page numbers (or DOI)

If a citation cannot be verified, mark it `UNVERIFIED`, exclude it from the deliverable, and list it separately for the researcher.

## 2. Zero Unverified Claims (Verification Status Governance)

Every theoretical claim tracked in `verification_record.json` carries one of five statuses that strictly control where it may appear:

| Status | Permitted Manuscript Placement |
|---|---|
| `VERIFIED` | `proposition`, `lemma`, `theorem`, or `corollary` environment |
| `CONDITIONALLY VALID` | Same environment, with all qualifying conditions stated inside the claim itself |
| `NOT VERIFIED` | Labelled `conjecture` only, in a `remark` or running prose |
| `NUMERICALLY SUPPORTED` | Companion label only, stating the parameter grid and `usability_ratio` |
| `INVALID` | Excluded from manuscript entirely (triggers immediate HARD STOP) |

No `VERIFIED` or `CONDITIONALLY VALID` claim may depend on a `CONJECTURE`. Any edit to a claim's wording changes its `claim_text_sha256` and immediately resets its status to `NOT VERIFIED`.

## 3. Four-Category Empirical Claim Labeling

Before citing any real-world market, policy, institution, or industry as motivation or context, classify it into one of four categories:

1. **Stylized assumption:** Tractability simplification known to deviate from reality. Label explicitly ("We assume for tractability...").
2. **Publicly supported fact:** Confirmed via live search or primary source in the current session. Cite source and log in `empirical_reality_check.md`.
3. **Unverified contextual claim:** Plausible but unconfirmed. Label as conjecture or hypothetical setting.
4. **Potentially false assumption:** Contradicted by evidence. Do not use as empirical motivation; reframe or reroute.

## 4. Twelve Objective FAIL Triggers (FT-1 to FT-12)

Whenever any trigger below is active, no gate may issue a verdict higher than `FAIL`:

| ID | Trigger | Gates |
|---|---|---|
| FT-1 | Entailment Ledger returns `FAIL` on any link (L1-L9) | 3, 4, 4R, 6 |
| FT-2 | Claim contradicted by an expression the gate independently verified | 4, 4R, 6 |
| FT-3 | Valid counterexample satisfying the claim's stated hypotheses | 4, 4b, 4R, 6 |
| FT-4 | Hypothesis set `INFEASIBLE_AT_STATED_POINT` for an active claim | 3, 4, 4R, 6 |
| FT-5 | `undeclared_but_used` non-empty for a CORE claim (assumption laundering) | 4, 4R |
| FT-6 | `MISSING` support-checklist item required by the conclusion | 3, 4, 4R, 6 |
| FT-7 | Verifier vs. author constraint-status disagreement at any grid point | 4b |
| FT-8 | `usability_ratio < 0.5`, or grid exclusion with `derived_from_model: false` | 4b |
| FT-9 | Independence grade I3 or I4 offered as evidence for `VERIFIED` | 4, 4b, 4R, 6 |
| FT-10 | `VERIFIED` or `CONDITIONALLY VALID` claim depends on a `CONJECTURE` | 4, 4R, 6 |
| FT-11 | Proof establishes a weaker claim than stated (strictness included) | 6 |
| FT-12 | Claim text changed (`claim_text_sha256`) but status remains above `NOT VERIFIED` | 4, 4R, 6 |

## 5. Five Non-Downgradable Findings (ND-1 to ND-5)

- **ND-1 Mathematical contradiction (FT-2):** Correct claim, withdraw it, or restate as `CONJECTURE` with contradiction disclosed.
- **ND-2 Valid counterexample (FT-3):** Narrow hypotheses (audited), weaken claim, split into regimes, or drop (new claim ID at `NOT VERIFIED`).
- **ND-3 Incorrect constraint classification (FT-7):** Fix implementation, re-run, and re-derive all downstream results.
- **ND-4 Missing load-bearing proof:** Prove it, weaken to what is proved, or relabel as `CONJECTURE`.
- **ND-5 Infeasible hypothesis set (FT-4):** Decompose compound assumption and apply each clause where it holds.

## 6. Ten Research Agent Red Lines (2026 Social Science Agent Skills Manual)

Core principle: **Separate execution from judgment.** Mechanical work (search, deduplication, metadata parsing, running code, generating checklists, number cross-checking) can be automated; research questions, theory, measurement, identification, ethics, interpretation, and publication accountability stay strictly human.

1. Never fabricate or auto-complete non-existent references, DOIs, page numbers, data, quotes, or policy facts; write "unverified" when not found.
2. Never treat an AI summary as primary evidence; return to the original paper, policy text, codebook, or dataset for publishable claims.
3. Never let an Agent unilaterally declare causal identification valid; statistical diagnostics cannot replace institutional knowledge and untestable assumptions.
4. Never reverse-engineer sample restrictions, variables, mechanisms, heterogeneity splits, or inclusion criteria from ex-post significance without full disclosure.
5. Never treat LLM-simulated synthetic respondents as substitutes for real populations when estimating population parameters.
6. Never let an LLM serve as the sole interpreter in qualitative research; human researchers own coding consensus, negative cases, and context.
7. Never bypass login walls, access controls, licenses, copyright, or participant privacy during data collection.
8. Never upload sensitive microdata (e.g., CFPS/CGSS raw individual records), unpublished drafts, or confidential peer-review manuscripts to non-compliant external AI services.
9. Never accept black-box Agent outputs for batch annotation, cleaning, merging, or extraction; require explicit rules, version locking, gold sets, or audited random sampling.
10. Never declare a Skill or pipeline reliable after a single happy-path run; test normal cases, boundary cases, and failure cases, and version-control every change.

## 7. Evidence Grades, Automation Boundaries, and 5-Item Output Contract

### Evidence Grades

| Grade | Meaning | Operational Boundary |
|---|---|---|
| `A` | Backed by formal standards, mature methodological canons, or official infrastructure | Standardizable, but still verify on the active project |
| `A-` | Mature method with strong Agent-execution evidence | Scalable with representative human spot-checks |
| `B+` | Usable tools or early evidence; external validity/stability still limited | Exploratory or semi-automatic; never sole evidence producer |
| `B` | Fast-evolving or context-sensitive capability | Keep human workflow primary; experimental aid only |
| `C` | Unsuitable for autonomy | Candidate generation or simulation only; cannot replace real evidence |

### Human-Agent Automation Boundaries

- **Auto-then-Audit (`可自动后核验`):** Agent executes in batch; researcher verifies rules, edge cases, and representative samples.
- **Semi-Automatic (`半自动`):** Researcher defines rules and definitions first; Agent executes; researcher approves output.
- **Human-Led (`人主导`):** Substantive judgments on theory, identification, ethics, and interpretation must be decided by the researcher.

### Mandatory 5-Item Output Contract

For every substantive methodological audit, data-cleaning run, or identification review, avoid returning an unstructured paragraph of prose. Structure output around five auditable elements:

1. **Conclusion / Recommendation:** Direct actionable verdict.
2. **Rules / Specifications Applied:** Exact estimator, sample definition, clustering level, or inclusion rule.
3. **Itemized Evidence / Locations:** Exact table, figure, script line, variable name, or primary source pointer.
4. **Unverified / Missing Items:** Explicit list of what could not be confirmed or has not yet been run.
5. **Next Human Decision:** Concrete choice requiring researcher sign-off before proceeding.

## 8. Empirical Economics Editing Red Lines (Layer 0.4)

- Never swap the main outcome variable, sample, specification, or estimator merely for prettier results; any change requires a substantive ex-ante justification while retaining baseline results.
- Never delete identification-relevant checks (pre-trends, event studies, HonestDiD bounds, weak-IV diagnostics, placebos, wild cluster bootstrap, staggered-DID robust estimators, attrition); move to appendix only if cited in main text.
- Report unfavorable numbers honestly first, then provide grounded interpretation (power, MDE, confidence interval bounds, treatment-timing heterogeneity).
- Never invent an unrun robustness test during editing; flag the missing check in the revision report instead.
