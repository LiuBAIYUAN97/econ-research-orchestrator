# Modern Instrumental Variables (IV) Playbook

Synthesized from **《工具变量完全指南》（2026，31讲）** and **Stata 19 `causal.pdf` (`lateffects`, `latebalance`, `lateoverlap`, `etregress`, `eteffects`)**.

## 1. Core Principle and Estimand Map

**Design precedes testing; institutional narrative precedes statistics; confidence intervals precede point estimates.** IV never estimates a generic average effect; it identifies the effect for **compliers** pushed by the instrument.

| Estimand / Parameter | What It Answers | Key Identification Assumptions |
|---|---|---|
| **LATE / CACE** | Effect on compliers ($D(1) > D(0)$) | Independence, Exclusion, Relevance (first stage), Monotonicity |
| **ATT** | Effect on treated ($D=1$) | Equals LATE only when there are **no always-takers** |
| **ATE** | Population average effect | Not point-identified by IV alone without homogeneous effects or MTE extrapolation |
| **2SLS with Linear Covariates** | Weighted average of conditional LATEs | **Warning (Blandhol et al., REStud):** Non-saturated linear covariates can yield **negative weights**; use saturated covariates, interacted IVs, or DML-LATE (`kappalate`, `lateffects`, `ddml`) |
| **ACR** | Weighted average causal response (multivalued/continuous $D$) | Monotonicity + exclusion |
| **QTE** | Quantile treatment effect for compliers | Monotonicity; binary IV (`ivqte`, `sivqr`) |
| **MTE / PRTE** | Marginal treatment effect at resistance $u$ / policy-relevant TE | Generalized Roy model (`mtefe`, R `ivmte`, Mogstad-Santos-Torgovitsky 2018) |
| **Bounds** | Identification interval under imperfect IV | Relaxed exclusion (`plausexog`) or sign/correlation bounds (`imperfectiv`) |

## 2. Weak-IV Diagnostic Hierarchy (Beyond Legacy "F > 10")

Legacy "first-stage $F > 10$ + Hansen J insignificant + Hausman rejects" no longer passes top-journal referees:

| Diagnostic Scenario | Required Test / Estimator | Key Rule & Stata / R / Python Command |
|---|---|---|
| **Single endogenous variable (clustered / heteroskedastic)** | **Olea-Pflueger effective F** + **Kleibergen-Paap rk F** | Report `weakivtest` (Stata) / `ivDiag` (R); in just-identified models, effective F equals robust F |
| **Standard $t$-test validity (just-identified)** | **Lee, McCrary, Moreira & Porter (2022 AER)** | True 5% size requires $F > 104.7$; at $F = 10$, critical value rises from $1.96$ to $3.43$. Use `tF` adjustment (`ivDiag`) or Anderson-Rubin CIs |
| **Weak or borderline IV (do not discard)** | **Anderson-Rubin (AR)** & **CLR** CIs; **LIML / Fuller** | AR is fully robust to instrument strength (`weakiv`, `twostepweakiv`, `ivmodel`, `ivreg2, liml` / `fuller(1)`) |
| **Few clusters** | **Wild cluster bootstrap AR test** | `boottest`, `artest` (Stata); `fwildclusterboot` (R); `wildboottest` (Python) |
| **Multiple endogenous variables** | **Sanderson-Windmeijer (SW) conditional F** | Never report Cragg-Donald alone; use `ivreg2` / `ivreghdfe` / `fixest::fitstat` |
| **Many weak instruments** | **LIML, JIVE, LASSO-IV, or single index** | Standard 2SLS biases toward OLS as instrument count grows |
| **Note on Angrist & Kolesár (2024 JoE)** | Just-identified small-sample debate | Conventional inference may be adequate when endogeneity is moderate, but reporting **effective F + AR CI** is the referee-proof gold standard |

## 3. Exogeneity Defense, Testing, and Sensitivity Bounds

1. **Three-Part Exogeneity Narrative:** (a) Institutional relevance story, (b) Exclusion story explaining why $Z$ affects $Y$ *only* through $D$, (c) Reduced-form + balance on pre-treatment observables + **zero-first-stage placebo** (if $Z$ has zero first stage in a subpopulation, its reduced-form effect on $Y$ should also be zero).
2. **Hansen J / Overidentification Warning:** Hansen J tests *consistency across instruments*, **not** exogeneity. If two instruments violate exclusion in the same direction, Hansen J will fail to reject while 2SLS is severely biased.
3. **Kitagawa (2015) Joint Validity Test:** For binary $D$ and discrete $Z$, jointly tests independence, exclusion, and monotonicity (R `TestforInstrumentValidity`).
4. **Conley-Hansen-Rossi `plausexog` (UCI / LTZ):** Report how large a direct effect $\gamma$ of $Z$ on $Y$ would be required to drive the 95% CI to include zero.
5. **Nevo-Rosen (2012) `imperfectiv`:** Bounds when the instrument is merely *less endogenous* than $D$, under sign and relative-correlation assumptions.
6. **Two Fatal 2SLS Implementation Traps:**
   - **Bad controls in Stage 1:** Never include post-treatment variables in either stage.
   - **Forbidden regression:** Never run a nonlinear Stage 1 (e.g., Logit/Probit) and plug $\hat{D}$ linearly into Stage 2 OLS; use $\hat{D}$ as an instrument in 2SLS or use control-function methods (`etregress`/`eteffects`).

## 4. Modern IV Designs and High-Risk Chinese-Context IVs

- **Weather / Rainfall IVs:** Mellon (2025 AJPS) documents **194 variables** affected by weather across 289 studies. Always audit competing weather-driven pathways and never claim exclusion casually.
- **Judge / Examiner Leniency Design:** Construct leave-one-out leniency, test random assignment to judges, and test monotonicity across subsamples (`testjfe`).
- **Shift-Share / Bartik IV:** Explicitly declare whether identification relies on **exogenous shares** (Goldsmith-Pinkham et al. 2020; report Rotemberg weights via `bartik_weight`) or **exogenous shocks** (Borusyak-Hull-Jaravel 2022; shock-level regression `ssaggregate` + AKM exposure-robust SE `reg_ss`/`ivreg_ss`, R `ShiftShareSE`).
- **Non-Random Exposure to Exogenous Shocks:** Apply **Borusyak & Hull (2023)** recentering by subtracting expected counterfactual instrument exposure.
- **Historical / Geographic / Chinese-Context IVs (e.g., 1984 post offices $\times$ national internet users, industry/regional means, lagged variables):**
  - Historical/geo IVs require **Conley spatial SE**, Moran's I, and spatial-noise placebos (spatial autocorrelation inflates $t$-stats).
  - Cross-sectional $\times$ time-series Bartik-like interactions (e.g., 1984 post offices $\times$ national trend) must prove the 1984 cross-sectional base does not correlate with differential regional trends (add region-by-year or baseline-characteristic $\times$ year controls).
- **Complier Characterization:** Always profile compliers (`ivdesc`, StataNow `lateffects` + `estat compliers`) and report always-taker/never-taker/complier shares to ground external validity.

## 5. Pre-Submission IV Checklist

1. Report OLS, First Stage, Reduced Form, and 2SLS side-by-side.
2. Report clustered **Olea-Pflueger effective F** (and SW F if multi-endogenous) + **Anderson-Rubin 95% CI** (and `tF` if $F < 104.7$).
3. Present covariate balance on $Z$ and a zero-first-stage placebo (if available).
4. Characterize compliers (`ivdesc`/`estat compliers`) and avoid claiming ATE without MTE justification.
5. Include `plausexog` or `imperfectiv` sensitivity bounds when exclusion faces plausible direct-effect critiques.
