# Modern Difference-in-Differences (DID) Playbook

Synthesized from **《DID家族完全指南》（2026，31讲）**, **de Chaisemartin & D'Haultfoeuille (EEA-ESEM 2026 slides)**, and **Stata 19 `causal.pdf` (`didregress`, `hdidregress`, `xthdidregress`, `xtswitchdid`, `xthdidpoisson`/`logit`/`fracreg`)**.

## 1. Design-First Taxonomy (Classify Before Choosing an Estimator)

Never default to static TWFE. Only 2 of 26 AER TWFE papers studied by de Chaisemartin & D'Haultfoeuille (2026) satisfy the Classical DID design; **86% are Staggered First Switch Designs (SFSDs)** where TWFE can be biased even under random assignment.

| Design Class | Treatment Pattern | Primary Recommended Estimator(s) |
|---|---|---|
| **Classical 2x2 / Common-Timing DID** | Binary, single adoption date, absorbing | TWFE (`didregress`/`xtdidregress`/`reghdfe`); use HC2-BM CIs (`vce(hc2, hansen)`) with $\ge 40$ treated/control |
| **Staggered Adoption Design (SAD)** | Binary, staggered rollout, absorbing (never turns off) | **Callaway-Sant'Anna (2021)** (`csdid`/`csdid2`, `xthdidregress aipw`, R `did`), **Sun-Abraham (2021)** (`eventstudyinteract`, R `fixest::sunab()`), **BJS (2024)** (`did_imputation`), **Wooldridge ETWFE (2025)** (`jwdid`, `xthdidregress twfe`), **Gardner (2022)** (`did2s`), **LP-DiD** (`lpdid`, `pyfixest.lpdid()`) |
| **Staggered First Switch Design (SFSD) / Reversible / Non-Absorbing** | Treatment turns on and off, or multivalued/discrete changes | **de Chaisemartin & D'Haultfoeuille** (`did_multiplegt_dyn`, StataNow `xtswitchdid` with `switchgroup(all|in|out)`, `controlgroup(all|never)`, `commonswitchers`) |
| **Heterogeneous Adoption Design (HAD) / Continuous Treatment** | All/most units change dosage continuously or heterogeneously | `did_had`, `did_multiplegt_stat`, CGBS `contdid` (Callaway-Goodman-Bacon-Sant'Anna); 2SLS with stayers or RD-like with quasi-stayers |
| **Nonlinear / Count / Zero-Heavy / Binary Outcomes** | Patent counts, skewed zeros, binary, fractional | StataNow `xthdidpoisson`, `xthdidlogit`, `xthdidfracreg` (Wooldridge 2023); `ppmlhdfe` (Chen & Roth 2024 QJE: avoid $\ln(1+Y)$) |
| **Triple Difference (DDD)** | 3-way policy $\times$ group $\times$ time | Olden & Møen (2022); Ortiz-Villavicencio & Sant'Anna (2025) `triplediff` |
| **Few Treated Units ($N_1$ small)** | 1 to few treated regions/units | Conley-Taber, Ferman-Pinto, `ritest`, `boottest`, Synthetic Control (`synth`/`augsynth`), SDID (`sdid`, requires $\ge 30$ pre-periods for IFE/SC/SDID per dCDH 2026) |

## 2. Diagnosing TWFE Failure

1. **Forbidden Comparisons & Negative Weights:** Under staggered adoption with dynamic treatment effects, TWFE uses already-treated units as controls for newly treated units, creating negative weights (`twowayfeweights`).
2. **Goodman-Bacon (2021) Decomposition:** Run `bacondecomp` or Stata 19 `estat bdecomp` to quantify the weight placed on "later-treated vs. earlier-treated" comparisons.
3. **TWFE $\neq$ DID (Imai & Kim 2019, 2021):** When treatment switches on and off, unit+time FE fails to match treated switchers to clean counterfactuals; use `did_multiplegt_dyn`, `xtswitchdid`, `PanelMatch`, or `fect`.

## 3. Parallel Trends (PT), Pre-Testing, and Sensitivity Analysis

1. **Pre-Trends Are Necessary Context, Not Proof (Roth 2022 AER: Insights):** Passing an insignificant pre-trend F-test suffers from low power and induces pre-test conditional bias.
2. **Uniform Confidence Bands (`sup-t`):** Prefer `sup-t` simultaneous bands over pointwise CIs or standard joint F-tests, especially when the variance-covariance condition number $\ge 100$ (dCDH 2026).
3. **Equivalence Testing (TOST, Hartman & Hidalgo 2018):** Test whether pre-trend deviations lie within an economically small equivalence region rather than treating $p > 0.10$ as proof of zero trend.
4. **Rambachan & Roth (2023 REStud) `HonestDiD`:** Report breakdown values $\bar{M}$ under relative magnitudes ($\Delta^{RM}(\bar{M})$) or smoothness ($\Delta^{SD}(M)$) bounds so referees see how large a post-treatment PT violation would have to be to overturn significance.
5. **Covariates & Functional Form Warnings:**
   - **No Default Controls (dCDH 2026):** Reanalysis of Roth (2022) shows adding covariates often inflates the largest pre-trend $t$-stat without reducing pre-trends; never include time-varying post-treatment covariates (Caetano et al. 2022/2024). Use pre-treatment covariates via DR-DID (`drdid`, `csdid`/`xthdidregress aipw`).
   - **No Lagged Outcomes:** Controlling for $Y_{i,t-1}$ induces mean-reversion bias.
   - **Functional Form (Roth & Sant'Anna 2023; Chen & Roth 2024):** PT in levels does not imply PT in logs; for outcomes with zeros, avoid $\ln(1+Y)$ and use PPML or extensive/intensive margin separation.
6. **Proxy IV for Confounders:** When a confounder proxy exists, use Freyaldenhoven-Hansen-Shapiro (2019 AER) (`xtevent`, R `eventstudyr`).

## 4. Key Design Choices and Extensions

- **Control Group:** Compare `never-treated` vs. `not-yet-treated` (`controlgroup(never|notyet)`). dCDH (2026) recommends CSA or dCDH with not-yet-treated controls in SADs.
- **Anticipation & Base Period:** Shift the reference period back (e.g., $t = -2$) if anticipation is plausible; distinguish `universal` vs. `varying` base periods in `csdid` (`basetime(common|adaptive)` in `xthdidregress`).
- **Stacked DID:** If using Cengiz et al. (2019) stacked DID, apply Wing et al. (2024) corrective weights to avoid implicit cohort-size distortion.
- **Spatial / Boundary DID:** Pair boundary-pair $\times$ year FE (Dube-Lester-Reich 2010) with Conley spatial SE (`acreg`, `vcov_conley`).
- **Matching + DID:** Beware regression-to-the-mean when matching on pre-treatment outcomes (Daw & Hatfield 2018); use `PanelMatch`.

## 5. Twelve-Item Journal DID Reporting Checklist

1. Explicit classification of treatment structure (2x2, staggered absorbing, reversible/switching, or continuous).
2. Clear definition of control group (never-treated vs. not-yet-treated) and sample balance across cohorts.
3. Justification of base period and anticipation window.
4. Primary heterogeneity-robust estimator matching the design (with TWFE + Goodman-Bacon decomposition in appendix).
5. Event-study plot showing dynamic leads and lags with both pointwise and uniform (`sup-t`) bands.
6. Joint pre-trend test AND power/sensitivity analysis (`HonestDiD` breakdown $\bar{M}$ or TOST equivalence).
7. Clean covariate audit (strictly pre-treatment; DR-DID / AIPW; sensitivity to dropping controls).
8. Functional-form robustness (levels vs. logs vs. PPML if zeros exist).
9. Clustering aligned to assignment level + wild cluster bootstrap (`boottest`) if clusters $< 30\text{-}50$.
10. Placebo tests (in-time, in-space/randomized `ritest`, unaffected outcomes).
11. Concurrent policy exclusion tests.
12. Economic magnitude interpretation relative to baseline mean and within-SD.
