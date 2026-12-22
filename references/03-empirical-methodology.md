# Empirical Econometrics, Causal Design, and 10-Manual Library Hub

This master hub indexes the researcher's complete **10-manual empirical econometrics library** (ingested from `《科研工具库》`), establishes core causal design principles from *The Effect* (2nd ed., 2025) and *Stata 19 Causal Inference Manual* (2025), and routes to specialist playbooks (`07` to `11`).

## 1. Complete 10-Manual Library Index and Routing Map

| # | Manual / Textbook | Core Scope | Mapped Skill Reference |
|---|---|---|---|
| 1 | *The Effect: An Introduction to Research Design and Causality* (2nd ed., Huntington-Klein, 2025, 678p) | Research questions, DAGs, back-door/front-door paths, treatment effects, regression, matching, FE, event studies, DID, IV, RDD, partial ID, DML/causal forests | This file (Sec. 2) + `07`-`10` |
| 2 | *Stata 19 Causal Inference and Treatment-Effects Reference Manual* (`causal.pdf`, StataCorp, 2025, 847p) | Official Stata 19 / StataNow syntax for `didregress`, `hdidregress`, `xthdidregress`, `xtswitchdid`, `xthdidpoisson`/`logit`/`fracreg`, `lateffects`, `mediate`, `cate`, `teffects`, `telasso`, `eteffects`, `stteffects` | This file (Sec. 3) + `07`, `08`, `10` |
| 3 | 《DID家族完全指南》（计量经济圈，2026年10月，182p，31讲） | TWFE negative weights, Goodman-Bacon, CSA/SA/BJS/dCDH/Gardner/ETWFE/LP-DiD, PT sensitivity (`HonestDiD`), continuous/DDD/stacked/switching/spatial/few-treated DID | `references/07-did-modern-playbook.md` |
| 4 | *Causal Inference with DID: Credible Answers to Hard Questions* (de Chaisemartin & D'Haultfoeuille, EEA-ESEM 2026 slides, 30p) | Design-first DID taxonomy (Classical, SAD, HAD, SFSD), HC2-BM CIs, sup-t vs. F-test, warnings against default controls & lagged outcomes, `did_multiplegt_dyn` | `references/07-did-modern-playbook.md` |
| 5 | 《工具变量完全指南》（计量经济圈，2026年11月，142p，31讲） | LATE/compliers, Blandhol covariate weights, effective F, Lee et al. (2022) $F>104.7$ & `tF`, AR/CLR, LIML, SW F, Hansen J limits, Kitagawa, `plausexog`, Nevo-Rosen, Weather/Judge/Bartik/Borusyak-Hull IV | `references/08-iv-modern-playbook.md` |
| 6 | 《固定效应完全指南》（计量经济圈，2026年11月，130p，31讲） | Within/FWL mechanics, FE selection map (unit/time/industry$\times$year/province$\times$year/firm$\times$year/border-pair/AKM/gravity), singletons, Nickell bias, Gormley-Matsa, Chen-Hribar-Melessa, within-SD, PPML | `references/09-fixed-effects-and-panel.md` |
| 7 | 《机制分析完全指南》（计量经济圈，2026年11月，119p，31讲） | Causal stance (Jiang Ting 2022) vs. Baron-Kenny trap, 4 mechanism questions, IOT, exclusive heterogeneity, competing-channel exclusion, Kwon-Roth full mediation test, CDE/RWR, Imai $\rho$ sensitivity, IV mediation | `references/10-mechanism-analysis-playbook.md` |
| 8 | 《经管数据获取与清洗手册》（计量经济圈，2026年9月，59p，28章） | CFPS/CGSS/CHARLS/CHFS/listed firms/patents/spatial/policy data, AI privacy rules, merge/primary-key assertions, 4 silent Stata bugs, 20-item sample acceptance checklist | `references/11-data-engineering-stata-and-agent-ops.md` |
| 9 | 《经管实证 Stata 代码模板库（2026）》（计量经济圈，48p，Ch. 0-19） | `master.do` architecture, `winsor2`, `reghdfe`, DID/IV/RDD/PSM/SCM/SDID/Bartik, `boottest`, `rwolf`, `psacalc`, `ppmlhdfe`, `esttab`, `coefplot`, `margins`, error lookup | `references/11-data-engineering-stata-and-agent-ops.md` |
| 10 | 《社会科学研究 Agent Skills 手册 · 通用版 2026》（计量经济圈，169p，128 Skills） | 12-chapter social science lifecycle, 10 Agent Red Lines, Evidence Grades (A-C), Automation Boundaries, 5-Item Output Contract, FAIR/TIER cold-start replication | `references/01-standing-rules.md` + `11` |

## 2. Core Research Design Discipline (*The Effect*, 2nd Ed., Huntington-Klein 2025)

Before touching any estimator or code, lock these six design principles:

1. **Question Before Method:** State the theoretical causal question and target estimand (ATE, ATT, LATE, or conditional descriptive sensitivity) before selecting an estimator.
2. **Draw the Causal Diagram (DAG):** Map all paths from treatment $D$ to outcome $Y$:
   - **Front-door paths** (causal mechanisms $D \to M \to Y$): Do **not** control for $M$ in the baseline total-effect regression.
   - **Back-door paths** (confounders $D \leftarrow W \to Y$): Close every open back-door path via adjustment, fixed effects, matching, IV, or quasi-experimental variation.
   - **Colliders** ($D \to C \leftarrow Y$ or $D \to C \leftarrow U \to Y$): **Never** condition on a collider or its descendant; doing so opens a spurious path (bad-control / selection bias).
3. **Identify the Exact Variation Used:** Every control variable and fixed effect throws away variation. Always articulate in one sentence *which units/periods are being compared* after applying FE and controls.
4. **Match Treatment Effect Heterogeneity to Policy:** Know *who* is weighted in your estimate (variance-weighted OLS, compliers in IV, cutoff units in RDD, treated cohorts in DID).
5. **Respect Partial Identification and Simulation:** When point-identification assumptions are too strong, use bounds (Manski, Nevo-Rosen, Conley-Hansen-Rossi, HonestDiD) and simulation-based power/design checks rather than pretending point identification holds.
6. **Never Overclaim:** If the design cannot close all back-door paths, frame the result transparently as conditional association or reduced-form sensitivity rather than causal impact.

## 3. Official Stata 19 / StataNow Causal Inference Command Map (`causal.pdf`)

Use official Stata 18/19/StataNow commands alongside validated community commands (`reghdfe`, `csdid`, `ivreg2`, `did_multiplegt_dyn`) whenever appropriate:

| Causal Task | Official Stata 19 / StataNow Command | Key Options & Postestimation |
|---|---|---|
| Homogeneous DID / DDD | `didregress`, `xtdidregress` | `wildbootstrap`, `aggregate(standard|dlang)`, `vce(hc2|hc3, hansen)`; `estat trendplots`, `estat ptrends`, `estat granger`, `estat grangerplot`, `estat bdecomp` |
| Staggered / Heterogeneous Linear DID | `hdidregress`, `xthdidregress`, `gencohort` | Estimators: `twfe` (Wooldridge 2025), `ra`, `ipw`, `aipw` (Callaway-Sant'Anna 2021); `controlgroup(never|notyet)`, `basetime(adaptive|common)`, `hettype(timecohort|time|cohort)`; `estat ptrends`, `estat atetplot`, `estat aggregation` (`overall|dynamic|time|cohort`), `estat moderation`, `estat sci` |
| Nonlinear Heterogeneous Panel DID (StataNow) | `xthdidpoisson`, `xthdidlogit`, `xthdidfracreg` | Wooldridge (2023) nonlinear ETWFE for counts/zeros, binary, and fractional outcomes |
| Switching / Multivalued Panel DID (StataNow) | `xtswitchdid` | de Chaisemartin & D'Haultfoeuille (2026) non-absorbing treatments; `switchgroup(all|in|out)`, `controlgroup(all|never)`, `path()`, `neffects()`, `commonswitchers`; `estat ptrends`, `estat eventplot`, `estat total`, `estat paths` |
| LATE Weighting (StataNow) | `lateffects` (`ipwra`, `kappa`, `balancing`) | Słoczyński-Uysal-Wooldridge (2022, 2025); `latebalance` (`summarize`, `overid`, `density`), `lateoverlap`, `estat compliers` |
| Endogenous Treatment Models | `etregress`, `eteffects`, `etpoisson` | Control-function, ML, twostep; `estat endogenous` |
| Causal Mediation Analysis | `mediate` (1 mediator), `mediate multiple` (2 parallel/sequential, StataNow) | NIE, NDE, PNIE, TNDE, TE; `estat proportion`, `estat cde`, `estat or|rr|irr`, `estat effectsplot`, `estat smsensitivity` |
| Heterogeneous Treatment Effects (CATE / ML) | `cate po`, `cate aipw` | IATE, GATE (`group(varname)`), GATES (`group(#)`), GRF/cross-fitting/`oob`; `estat heterogeneity`, `estat gatetest`, `estat policyeval`, `categraph gateplot|iateplot` |
| Selection on Observables & High-Dim Controls | `teffects` (`ra`, `ipw`, `ipwra`, `aipw`, `nnmatch`, `psmatch`, `multivalued`), `telasso` | `tebalance` (`summarize`, `box`, `density`, `overid`), `teoverlap` |
| Survival-Time Treatment Effects | `stteffects` (`ra`, `ipw`, `ipwra`, `wra`) | LAC/WAC censoring adjustment |

## 4. Empirical Research Workflow Protocol (5 Steps)

1. **Data Freeze & Quality Gate:** Execute `references/11-data-engineering-stata-and-agent-ops.md` (primary keys, merge checks, missing-code distinction, 20-item acceptance checklist) before running regressions.
2. **Design & Estimand Lock:** Draw the DAG, define the exact estimand, and choose the matching specialist playbook (`07` DID, `08` IV, `09` FE, `10` Mechanism).
3. **Mandatory Diagnostics Retention:** Retain pre-trends/HonestDiD (DID), effective F/`tF`/AR (IV), within-SD & singleton audit (FE), and activation/heterogeneity/competing-channel checks (Mechanisms).
4. **Economic Magnitude & Power:** Interpret coefficients relative to within-SD, baseline mean, or policy cost; for nulls, report 90%/95% CIs and equivalence bounds / MDE.
5. **Table-to-Argument Architecture:** Assign each main-text table/figure one clear argumentative job (Table 1 summary/balance, Table 2 baseline, Fig. 1-2 identification/event study, Table 3 robustness/excluding alternatives, Table 4 mechanisms, Table 5 heterogeneity).
