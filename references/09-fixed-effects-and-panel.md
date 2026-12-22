# Fixed Effects (FE) and Panel Data Playbook

Synthesized from **《固定效应完全指南》（2026，31讲）**.

## 1. Core Principle: Every Fixed Effect Chooses a Comparison

Adding fixed effects is not cosmetic control-stuffing; it selects **which observations are compared**, shrinks identifying variation, and narrows the effective identifying population (Breuer & deHaan 2024 JAR). **Every FE choice must be stated in one plain sentence explaining what is being compared.**

| FE Specification | Identifying Comparison | Confounders Absorbed | Treatment Level Absorbed (Cannot Vary Only Here) |
|---|---|---|---|
| **Unit FE ($\alpha_i$)** | Same unit across different periods | All time-invariant unit traits | Time-invariant cross-sectional variables |
| **Time FE ($\lambda_t$)** | Different units in the same period | Common macro/period shocks | Aggregate time-series variables |
| **Two-Way FE ($\alpha_i + \lambda_t$)** | Unit's own change relative to period average change | Both of the above | Purely unit-invariant or purely time-invariant |
| **Unit + Industry $\times$ Year** | Firms within the same industry and same year relative to own mean | Industry-specific time-varying shocks | Industry $\times$ year level policies |
| **Unit + Province $\times$ Year** | Units within the same province and same year | Provincial time-varying policies/shocks | Province $\times$ year level policies |
| **Unit + City $\times$ Year** | Units within the same city and same year | City-level time-varying shocks | City $\times$ year level policies |
| **Firm $\times$ Year (Matched Data)** | Across banks/markets within the same firm-year | All firm-year demand/status shocks | Firm $\times$ year level variables |
| **Border-Pair $\times$ Year** | Adjacent regions across a policy border in the same year | Local regional common shocks | Border-pair $\times$ year level |
| **Unit + Group Linear/Quadratic Trend** | Within-unit deviations from smooth group trajectories | Smooth long-run group divergence | **Warning:** Absorbs dynamic treatment effects! |
| **Worker + Firm (AKM)** | Wage changes of cross-firm job switchers | Worker ability + firm wage premium | Non-connected sets (beware limited-mobility bias) |
| **Exporter$\times$Year + Importer$\times$Year + Pair (Gravity)** | Within country-pair changes over time | Multilateral resistance + bilateral invariants | Monadic exporter/importer-year variables |

## 2. Six High-Frequency Fixed Effects Pitfalls (Do Not Commit)

1. **Industry-Adjusted $Y$ $\neq$ Industry FE (Gormley & Matsa 2014 RFS):** Subtracting the industry mean from $Y$ (or adding industry mean of $Y$ as a control) produces **inconsistent estimates**. Always use raw $Y$ with explicit Industry $\times$ Year FE (`reghdfe`).
2. **Two-Step Residualized $Y$ Bias (Chen, Hribar & Melessa 2018 JAR):** Taking residuals from a Stage-1 regression (e.g., earnings management, investment efficiency) and using them as $Y$ in Stage 2 biases *both* coefficients and standard errors in unpredictable directions. Run a **one-step regression** including Stage-1 regressors, or residualize *all* right-hand-side variables identically via FWL.
3. **Exaggerating Economic Magnitude with Full-Sample SD (Mummolo & Peterson 2018; Breuer & deHaan 2024):** FE models identify solely from **within-group variation**. Multiplying $\hat{\beta}$ by the full-sample SD of $X$ inflates economic significance. Always report and scale by the **within-FE standard deviation** of $X$ (residual SD after absorbing FE).
4. **Group Linear / Quadratic Trends Absorbing Dynamic Effects:** Including `i.prov#c.year` or quadratic trends across the full sample (pre + post) absorbs growing treatment effects and can even flip signs (in simulations, true dynamic effect $0.46$ drops to $0.029$). Prefer event studies, pre-trend imputation (`did_imputation`), or `HonestDiD`.
5. **Singleton Observations & Sample Mismatches:** `reghdfe` and `fixest` drop singleton observations by default (correct, because singletons contribute zero within-variation and distort clustered SEs/degrees of freedom), whereas `xtreg, fe` keeps them. Always document singleton drops so sample counts reconcile across tables.
6. **Dynamic Panel Nickell Bias:** Including lagged $Y_{i,t-1}$ with unit FE in short-$T$ panels creates severe downward Nickell bias. Use Difference/System GMM (`xtabond2`, `xtdpdgmm`) or bias-corrected LSDV (`xtlsdvc`).

## 3. Nonlinear FE, Random Effects, and Inference Rules

- **Incidental Parameters Problem (Nonlinear FE):** Never insert thousands of firm dummies into standard `logit`/`probit`. For binary outcomes, use **Conditional Logit** (`clogit`/`xtlogit, fe`), bias-corrected Probit/Logit (`probitfe`/`logitfe`, R `bife`/`alpaca`), or Linear Probability Model (`reghdfe`) as a benchmark.
- **Counts and Zero-Heavy Outcomes (e.g., Patents):** Use **PPML with high-dimensional FE** (`ppmlhdfe`, R `fixest::fepois`, Python `pyfixest.fepois`; plus `ppml_fe_bias` for 3-way gravity). Avoid $\ln(1+Y)$, whose coefficients depend arbitrarily on measurement units.
- **FE vs. RE Testing Under Clustering:** Classical Hausman tests are invalid under clustered/heteroskedastic errors. Use the **robust Mundlak / Correlated Random Effects (CRE)** test (`mundlak`, `xthybrid`). CRE also allows estimating time-invariant variables alongside within-estimators.
- **Clustering Cannot Be Replaced by FE:** Cluster at the treatment-assignment or sampling level (`reghdfe, vce(cluster a b)` for multi-way clustering; `boottest` when clusters $< 30\text{-}50$).
- **Interactive Factor FE:** When suspecting time-varying unobserved common factors ($\lambda_i' f_t$), use `regife`, `xtdcce2`, or R `gsynth`/`fect`.
- **FE Specification Curve:** Because FE combinations represent researcher degrees of freedom, show progressive FE additions (Unit $\to$ Unit+Year $\to$ Unit+Industry$\times$Year $\to$ Unit+Province$\times$Year) or a compact specification curve (`coefplot` / `fixest` multi-est).

## 4. Software Quick-Reference

| Task | Stata | R | Python |
|---|---|---|---|
| High-dim linear FE / IV | `reghdfe`, `ivreghdfe` | `fixest::feols` | `pyfixest.feols` |
| High-dim PPML (counts/zeros) | `ppmlhdfe` | `fixest::fepois` | `pyfixest.fepois` |
| Mundlak / CRE | `mundlak`, `xthybrid` | `plm`, `panelr` | `linearmodels` |
| Dynamic panel GMM / BC-LSDV | `xtabond2`, `xtdpdgmm`, `xtlsdvc` | `plm::pgmm` | Manual |
| Nonlinear binary FE | `clogit`, `probitfe`, `logitfe` | `survival::clogit`, `bife`, `alpaca` | Manual |
| Interactive factor FE | `regife`, `xtdcce2` | `gsynth`, `fect` | Manual |
