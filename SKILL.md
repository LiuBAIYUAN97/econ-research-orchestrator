---
name: econ-research-orchestrator
description: 'End-to-end economics research orchestrator uniting theoretical modeling (pAI-Econ v1.5), a 10-manual empirical econometrics library (Stata 19, The Effect 2nd ed., DID/IV/FE/Mechanism, data cleaning, Stata templates, 2026 Agent Skills), a 211-entry China Data Skill & MCP catalog, and Academic Humanizer (Econ). Use for topic discovery, literature checks, modeling, proof verification, China/macro/firm data sourcing, DID/IV/FE/mechanism design, Stata/R/Python coding, drafting, AI-tell removal, grants, referee simulation, R&R rebuttals, and replication. Triggers: 经济学全流程科研, 选题定位, 理论建模, 因果识别, DID, 工具变量, 固定效应, 机制分析, 数据清洗, 中国数据, MCP, Stata代码, 论文润色, 去AI味, 审稿模拟, R&R回复, 复现包.'
---
# Econ Research Orchestrator

A unified, human-in-the-loop orchestrator for full-lifecycle economics research. It integrates four pillars into one progressive-disclosure workflow: (1) structured theoretical modeling and verification from **pAI-Econ v1.5**, (2) a **10-manual modern empirical econometrics and causal inference library** (covering *The Effect* 2nd ed., *Stata 19 Causal Inference Manual*, modern DID/IV/FE/Mechanism playbooks, Chinese/international data cleaning, and Stata production templates), (3) **2026 Social Science Research Agent governance** (automation boundaries, 10 red lines, 5-item output contract, FAIR/TIER replication), and (4) publication-grade narrative structuring and editing from **Academic Humanizer (Economics Edition)**.

## When to Use

Activate this skill whenever the researcher works on any stage of an economics paper, thesis, working paper, or grant proposal:

- Framing a research puzzle, positioning against literature, or verifying real-world institutional facts
- Building a standalone theoretical model (`theory-development`) or a minimal conceptual framework for finished empirical findings (`empirical-companion`)
- Matching an economic phenomenon to a canonical model family, auditing assumptions, deriving propositions, checking entailment, or running optional numerical simulations
- Planning data acquisition, cleaning Chinese/international micro or firm panels, building replication packages, or writing Stata/R/Python empirical pipelines
- Designing or auditing an empirical identification strategy (staggered/switching DID, weak-IV and Bartik/judge IV, high-dimensional/nonlinear FE, modern causal mechanism analysis, RDD, CATE/DML)
- Structuring, drafting, tightening, or humanizing manuscripts, abstracts, introductions, conclusions, or funding proposals (NSF, NIH, NSFC)
- Running pre-submission math/evidence audits, cold-start reproducibility checks, simulating harsh journal referees, or drafting R&R response letters

## Non-Negotiable Standing Rules and Output Contract

Read `references/01-standing-rules.md` for full enforcement tables, the 12 FAIL Triggers (FT-1 to FT-12), the 10 Research Agent Red Lines, and the Evidence Grade / Automation Boundary Matrix (A to C). Five core rules govern every stage:

1. **Zero Unverified Citations:** Never write a citation, DOI, page number, or policy fact into any draft, outline, or PDF unless confirmed via live web search or primary file inspection in the current session. Flag unverified citations as `UNVERIFIED` and exclude them.
2. **Zero Unverified Claims:** Separate checking algebra from checking entailment. Every theoretical claim carries a status in `verification_record.json` (`VERIFIED`, `CONDITIONALLY VALID`, `NOT VERIFIED`, `NUMERICALLY SUPPORTED`, `INVALID`). Any text edit resets status to `NOT VERIFIED`.
3. **Empirical Claim Labeling and Data Privacy:** Classify every real-world institutional claim as (1) Stylized assumption, (2) Publicly supported fact, (3) Unverified contextual claim, or (4) Potentially false assumption. Never upload restricted microdata (e.g., CFPS, CGSS raw records) or confidential referee materials to external AI services.
4. **Evidence-Bound Writing Red Lines:** Never alter a number, equation, or citation during editing. Never drop or hide identification-critical results (pre-trends, HonestDiD bounds, weak-IV diagnostics, placebos, attrition) or reverse-engineer sample/specification choices from significance stars.
5. **5-Item Output Contract (for Research Audits, Diagnostics, and Pipeline Steps):** For substantive methodological, data, or audit tasks, explicitly separate: (1) Conclusion/Recommendation, (2) Rule or Estimator Spec Applied, (3) Exact Evidence/File/Line/Table Pointer, (4) Unverified or Missing Items, and (5) Next Human Decision Gate.

## Mode and Entry-Point Routing

Determine the researcher's current entry point before loading detailed reference files. Load only the reference files needed for the active task to preserve context budget.

| Entry Mode | When to Use | Reference Files to Load |
|---|---|---|
| `full-lifecycle` | New research idea needing end-to-end guidance from puzzle to submission | Load phase-by-phase below |
| `theory-development` | Open-ended theoretical modeling from intuition to verified LaTeX skeleton | `references/02-theory-pipeline.md`, `references/05-model-library-index.md` |
| `empirical-companion` | Finished empirical results needing the smallest coherent theory model (3-5 pages) | `references/02-theory-pipeline.md`, `assets/prompts/mode-empirical-companion.md` |
| `empirical-hub` | Overall causal design, DAGs, Stata 19 causal commands, or estimator routing | `references/03-empirical-methodology.md` |
| `did-specialist` | Staggered/switching/continuous DID, DDD, parallel trends, HonestDiD, dCDH/CSA/BJS | `references/07-did-modern-playbook.md` |
| `iv-specialist` | Weak-IV (effective F, tF, AR), exclusion defense, Bartik/shift-share, judge IV, LATE/MTE | `references/08-iv-modern-playbook.md` |
| `fe-panel-specialist` | High-dimensional FE, industry/province-by-year FE, PPML, Nickell bias, within-SD interpretation | `references/09-fixed-effects-and-panel.md` |
| `mechanism-specialist` | Causal mediation, IOT, Kwon-Roth full mediation test, CDE, Imai sensitivity, competing channels | `references/10-mechanism-analysis-playbook.md` |
| `data-stata-repro` | Data acquisition/cleaning (CFPS/CGSS/firms/patents), Stata 17-19 templates, FAIR replication | `references/11-data-engineering-stata-and-agent-ops.md` |
| `china-data-mcp` | Discovering Chinese data Agent Skills & MCP servers (211 entries across economics, finance, city/env, policy, firms) | `references/12-china-data-skills-and-mcp-catalog.md` |
| `writing-humanize` | Structural narrative rewrite (Layer 0), AI-tell removal (Layers 1-5), or grants (Layer 6) | `references/04-academic-humanizer-econ.md` |
| `audit-and-review` | Pre-submission math/evidence check, 5-Persona Referee Council, R&R rebuttal, cold-start repro | `references/06-review-and-rebuttal.md`, `references/01-standing-rules.md` |

## Full-Lifecycle Research Pipeline (Phases A to E)

### Phase A: Topic Discovery, Literature Positioning, and Reality Check

Goal: Turn a raw intuition or empirical pattern into a sharp, defensible research puzzle grounded in verified literature and real-world institutions.

1. **Intake and Scope Lock:** Capture the research question, target estimand, data/institutional context, and target journal tier. In `empirical-companion` mode, run Stage 0-EC (`assets/prompts/ec-00-empirical-scope-lock.md`) to lock Baseline, Mechanism, and Heterogeneity targets before modeling.
2. **Puzzle Refinement (HiL-1):** Distill the core economic tension, why existing explanations fail, and what observable prediction separates the proposed mechanism. Pause for researcher approval.
3. **Literature Positioning (Gate 1):** Verify every cited paper online. Map the exact gap (identification, data, or mechanism) without citation dumping.
4. **Empirical Reality Check (Gate 1b):** Verify real-world market structure, policy timing, and institutional constraints. Label all stylized assumptions explicitly.
5. **Persona Council (HiL-3):** Stress-test the idea with five referees (Mechanism Theorist, Mathematical Referee, Economic Intuition Referee, Journal Positioning Referee, Brutal Skeptic) via `references/06-review-and-rebuttal.md`.

### Phase B: Theoretical Modeling and Verification

Goal: Anchor the mechanism in a canonical economic lineage, build a coherent model, and verify both derivations and claim entailment. Load `references/02-theory-pipeline.md` and `references/05-model-library-index.md`.

1. **Canonical Model Matching (Gates 2b and 2c):** Match the puzzle against the 47 canonical models in `assets/model_library/`. State explicitly what is inherited and what is genuinely new.
2. **Model Primitives and Equilibrium Concept (Gate 2, HiL-4 HARD STOP):** Specify agents, timing, information structure, action spaces, payoffs, and social planner benchmark. **Hard stop:** never proceed without explicit researcher confirmation of the equilibrium concept. In `empirical-companion` mode, apply the Minimal Model Principle and drop any primitive with no empirical role.
3. **Assumption Audit:** Audit every assumption for necessity, economic realism, and assumption laundering (`ADDED-FOR-TARGET` flag in EC mode).
4. **Candidate Propositions (Gate 3, Gate EC, HiL-5):** Separate definitions, equilibrium conditions, and FOCs from genuine propositions. In `empirical-companion` mode, run Gate EC (`EC1`-`EC6`; `EC6` mechanism-object identity is non-downgradable).
5. **Proof Sketches and Entailment Ledger (Gate 4):** Re-derive key algebra independently and run the 9-link Entailment Ledger (`L1`-`L9`) plus support/satisfiability checks (`assets/prompts/entailment-ledger.md`).
6. **Optional Numerical Simulation (Stage 7b, HiL-N1/N2/N3, Gate 4b):** Strictly opt-in. Never write or run code before explicit researcher approval at HiL-N1 and HiL-N2. Enforce proof-code independence (`assets/prompts/proof-code-independence.md`).
7. **Executable Counterexample Search (Stage 8, HiL-6, Gate 4R):** Run executable numerical or symbolic counterexample searches for every CORE claim. Any claim revised at Stage 8 or HiL-6 resets to `NOT VERIFIED` and must pass Gate 4R.

### Phase C: Data Engineering, Empirical Identification, and Stata/R/Python Execution

Goal: Build a clean, auditable analysis sample and execute modern, referee-proof causal identification tightly mapped to the theoretical mechanism. Load `references/03-empirical-methodology.md` first, then load the matching specialist module (`07` to `11`).

1. **Data Sourcing, Cleaning, and Freeze (`references/11-data-engineering-stata-and-agent-ops.md`, `references/12-china-data-skills-and-mcp-catalog.md`):** When sourcing Chinese macro, city-yearbook, listed-firm, bidding, patent, policy, or spatial data, consult the 211-entry China Data Skill & MCP catalog (flagging `未安装实测`/`未连接实测` status and API/license checks before installing).  Keep raw files read-only; script all cleaning with primary-key assertions (`isid`), merge diagnostics, missing-code distinction, price deflation, and a 20-item sample acceptance check before freezing the analysis dataset.
2. **Causal Design and Estimand Lock (`references/03-empirical-methodology.md`):** Use DAGs (back-door/front-door/collider audit) to lock the exact estimand (ATT, ATE, LATE, or conditional sensitivity) and avoid post-treatment bad controls.
3. **Specialist Identification and Estimation:**
   - **DID (`references/07-did-modern-playbook.md`):** Classify design (Classical, SAD, HAD, SFSD); use heterogeneity-robust estimators (`csdid`, `xthdidregress`, `did_imputation`, `did_multiplegt_dyn`, `xtswitchdid`, `lpdid`); pair event studies with `sup-t` bands, TOST equivalence, and `HonestDiD` bounds.
   - **IV (`references/08-iv-modern-playbook.md`):** Report Olea-Pflueger effective F (`weakivtest`), KP rk F / SW conditional F, Lee et al. (2022) `tF` or AR/CLR weak-IV-robust CIs, complier profiles (`ivdesc`/`estat compliers`), and exclusion sensitivity (`plausexog`, `imperfectiv`).
   - **Fixed Effects and Panel (`references/09-fixed-effects-and-panel.md`):** Justify every FE by its exact comparison; avoid industry-adjusted Y and two-step residual Y; interpret magnitudes using within-SD; use `ppmlhdfe` for counts/zeros.
   - **Mechanisms (`references/10-mechanism-analysis-playbook.md`):** Replace Baron-Kenny stepwise regressions with the Mechanism Evidence Pyramid (same-design $D \to M$, pre-treatment exclusive heterogeneity, competing-channel exclusion with Romano-Wolf adjustment, Kwon-Roth full-mediation test, or CDE/Imai $\rho$ sensitivity).
4. **Empirical-Theory Consistency:** Confirm that every empirical proxy measures the same economic object as the theoretical mechanism (Gate EC6 discipline).

### Phase D: Manuscript Structuring, Drafting, and Academic Humanizer

Goal: Present the strongest credible contribution cleanly, without defensive hedging or AI prose tells. Load `references/04-academic-humanizer-econ.md`.

1. **Economic Interpretation (Stage 9, Gate 5):** Translate formal results and estimates into economic magnitudes (relative to within-SD, sample mean, or policy cost), welfare boundaries, and policy implications without overclaiming.
2. **Layer 0 Narrative Architecture (Structure First):** Treat the paper as a scholarly release, not a chronological lab log. State the question, literature gap, identification strategy, main estimate with economic magnitude, and policy implication within the first five sentences of the abstract and introduction. Assign every table and figure one clear argumentative job; move peripheral checks to the appendix.
3. **Section-by-Section Drafting:** For journal manuscripts, draft or revise one section at a time so the researcher can verify framing, tone, and numbers incrementally.
4. **Layers 1 to 5 Prose Audit and Rewrite:** First output a brief diagnostic audit (AI tells, over-claiming verbs, unbacked magnitudes, overlong stacked clauses, em-dashes), then rewrite while preserving all legitimate scholarly hedging, technical notation, numbers, equations, and citations verbatim.
5. **Layer 6 Funding Proposals:** When editing NSF, NIH, or NSFC grants, switch to vision-plus-feasibility discipline (first-3-pages primacy, non-dominoed aims, concrete track record).

### Phase E: Pre-Submission Audit, Cold-Start Replication, and R&R Rebuttal

Goal: Catch fatal math, identification, reproducibility, or framing flaws before submission and handle referee reports constructively. Load `references/06-review-and-rebuttal.md`.

1. **Gate 6 Mathematical Review:** Before compiling PDF or submitting, check statement classification, independent re-derivation, symbol consistency, statement-proof match, domain boundaries, and final printed entailment.
2. **Layer 0.6 + Empirical + Cold-Start Reproducibility Audit:** Verify zero unrequested liability, clean conclusions, referee-mandatory diagnostics, and a clean-environment `master.do` / README cold-start replication check.
3. **Referee Simulation and R&R Rebuttal:** Run the 5-Persona Council as a mock referee report, then draft point-by-point R&R responses pairing direct answers with exact manuscript location pointers, new tables/figures, and verified numbers.

## Workspace Management (Multi-Stage Projects)

For multi-stage projects, create a workspace under `Exploration/Project_NNN_<ModelAbbrev>/` using `assets/templates/state.json` and `assets/templates/verification_record.json`. Maintain running logs in `logs/stage-log.md`. For single-stage tasks (such as auditing a DID/IV/FE/mechanism spec, writing Stata code, polishing a section, or matching a canonical model), operate directly in chat or on the user's target file without forcing full workspace scaffolding.

## Gotchas

- **Do not run all stages blindly:** Route directly to the researcher's current stage; load only the matching specialist reference (`07` to `11`) while still enforcing the standing rules.
- **Do not treat algebra verification as claim verification:** A correct derivative can still sit beneath a false strict inequality or an infeasible assumption set. Always check the Entailment Ledger.
- **Do not default to legacy econometrics:** Never recommend naive TWFE for staggered/switching DID, $F > 10$ alone for IV, Baron-Kenny stepwise mediation, industry-adjusted Y, two-step residual Y, or $\ln(1+Y)$ for count/zero-heavy outcomes without flagging modern alternatives.
- **Do not over-clean empirical nuance:** Removing defensive filler ("unfortunately", "must be viewed with caution") must never turn into hiding pre-trend noise or upgrading "suggests" to "proves".
- **Do not fabricate citations, Stata options, or empirical checks:** Always verify citations live, verify community Stata command options against help docs, and flag unrun robustness checks in the change report instead of inventing results.
