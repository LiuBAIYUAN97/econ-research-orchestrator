# Modern Causal Mechanism Analysis Playbook

Synthesized from **《机制分析完全指南》（2026，31讲）** and **Stata 19 `causal.pdf` (`mediate`, `mediate multiple`)**.

## 1. Economics Causal Stance vs. Psychology Mediation Trap

Following Jiang Ting (江艇, 2022 *China Industrial Economics*) and modern causal inference (Imai et al. 2010; Kwon & Roth 2026 REStud; Wodtke & Zhou 2026):

- **Total effect identification comes first.** If $D \to Y$ is not cleanly identified (via randomization, DID, IV, or RDD), no mechanism test is credible.
- **Do NOT rely on Baron-Kenny stepwise mediation (`Y ~ D + M`) + Sobel test:** Conditioning on a post-treatment mediator $M$ induces **bad-control and collider bias** whenever unobserved confounders affect both $M$ and $Y$. Bootstrap fixes inference for Sobel, *not* identification.
- **Distinguish three meanings of "mechanism":** (1) **Channel** (post-treatment intermediate variable $M$), (2) **Condition** (pre-treatment moderator $W$ where effects are stronger), (3) **Structural primitive** (preferences, constraints, beliefs, or technology).

## 2. Four Distinct Mechanism Questions and Estimand Map

Most papers confuse four distinct causal questions that require progressively stronger assumptions:

| Question | Causal Estimand | Recommended Method | Key Assumption |
|---|---|---|---|
| **Q1. Does $D$ activate channel $M$?** | Intermediate Outcome Effect (IOT): $E[M(1) - M(0)]$ | Same causal design ($D \to M$) + pre-treatment exclusive heterogeneity ($D \times W$) + excluding competing channels | Same as total effect (no extra mediator exogeneity!) |
| **Q2. Does $D$ act *only* through $M$?** | Sharp null of full mediation: $H_0: Y(d,m) = Y(m)\ \forall d,m$ | **Kwon & Roth (2026 REStud)** full mediation test | $D$ exogenous + monotone $D \to M$ (relaxable); **does NOT require $M$ exogenous** |
| **Q3. What effect remains if $M$ is fixed at $m$?** | Controlled Direct Effect: $\text{CDE}(m) = E[Y(1,m) - Y(0,m)]$ | Sequential g-estimation / Regression-with-Residuals (`rwrmed`, R `DirectEffects::sequential_g`) | No unobserved $M\text{-}Y$ confounding (allows observed post-treatment confounders) |
| **Q4. What share of total effect runs through $M$?** | ACME / NIE: $E[Y(d,M(1)) - Y(d,M(0))]$ (or Interventional IDE/IIE) | Stata 18/19 `mediate` / `mediate multiple`, Imai `medeff`+`medsens` ($\rho$ sensitivity), `medoutcon` (treatment-induced confounding), DML mediation (`causalweight::medDML`), IV mediation (`ivmediate`), or Structural Model counterfactuals | **Sequential ignorability** (no unobserved $M\text{-}Y$ confounder) + cross-world independence (relaxed by IDE/IIE) |

**Golden Rule:** Design-based evidence $>$ mediation coefficients; tests and bounds $>$ point estimates of "share mediated"; explicit assumptions $>$ hidden assumptions. If Q1 + Q2 + competing-channel exclusion suffice, **do not force an ACME share claim**.

## 3. Mechanism Evidence Pyramid (Publication-Grade 4-Part Architecture)

Structure the Mechanisms section of a journal manuscript around four clean pillars:

1. **Activation ($D \to M$):** Estimate $D \to M$ using the *exact same* heterogeneity-robust estimator, control group, and sample as the baseline $D \to Y$ (in staggered DID, use `csdid`/`did_imputation`/`eventstudyinteract`, never naive TWFE, and plot standardized event studies for $M$ and $Y$ to verify temporal ordering).
   - *Avoid the "implied-effect smuggling" trap:* Showing $D \to M$ is significant does not prove $M$ explains $Y$. Calibrate $D \to M$ against credible literature estimates of $M \to Y$ to check plausibility.
2. **Theory-Implied Exclusive Heterogeneity:** Interact $D$ with a **pre-treatment** moderator $W_0$ that theoretically moderates *only* channel A (exclusion condition, Fu & Slough 2026). Always run a formal interaction or `suest` difference test—never claim "Group A is significant and Group B is insignificant, so they differ."
3. **Excluding Competing Channels:** Test $D \to Z_{\text{competing}}$. Because a null result is not proof of zero, report 90% CIs against a pre-specified equivalence region (TOST, Hartman & Hidalgo 2018) and apply **Romano-Wolf (`rwolf`) / Westfall-Young (`wyoung`)** multiple-testing corrections across all mechanism tests.
4. **Formal Exclusivity or Sensitivity Guard:** Either run **Kwon & Roth (2026)** to test whether channel A is exclusive (yielding a lower bound on the share of units affected via other channels), OR if reporting ACME/NIE (`mediate`, `medeff`), **always** attach Imai $\rho$ sensitivity (`medsens`, `estat smsensitivity`) and covariate-benchmark calibration.

## 4. Handling Special Mechanism Challenges

- **Proxy Variables Mechanically Altered by Policy (e.g., SA financing-constraint index):** Policy changes firm size/age mechanically; switch to direct administrative measures or test treatment effects on each component separately.
- **Both $D$ and $M$ Endogenous:** Use IV mediation (`ivmediate` with single IV under $\rho_{TY}=0$, reporting both first-stage F-stats) or Front-Door Criterion (only if $M$ is an exogenous full mediator).
- **Long-Run Unobserved Outcomes:** Use the Surrogate Index (Athey et al.) only when short-run surrogates plausibly fully mediate the long-run effect.
- **Fitted-Value Two-Step Regression:** Recognize that regressing $Y$ on $\hat{M}(D)$ simply recovers the Wald ratio; use it only for implied-effect calibration, never as standalone proof of a channel.

## 5. Software Quick-Reference

| Method / Task | Stata | R | Python |
|---|---|---|---|
| Official causal mediation (NIE/NDE/CDE) | `mediate` (`estat proportion`, `estat cde`, `estat smsensitivity`) | `mediation::mediate` | — |
| Imai ACME/ADE + $\rho$ sensitivity | `medeff`, `medsens` | `mediation::mediate` / `medsens` | — |
| CDE / Interventional effects (RWR) | `rwrmed` | `rwrmed`, `DirectEffects::sequential_g`, `medoutcon` | Manual |
| Four-way decomposition (interaction) | `paramed`, `med4way` | `regmedint`, `CMAverse` | — |
| IV mediation | `ivmediate` | `fixest` / `ivreg` 3-equation 2SLS | `linearmodels` |
| Multiple-testing correction | `rwolf`, `wyoung` | `p.adjust`, `multtest` | `statsmodels.stats.multitest` |
| Heterogeneity difference test | `reghdfe` interaction, `suest` | `fixest` interaction, `interflex` | `pyfixest` |
| ML heterogeneity (BLP/GATES/CLAN) | `cate` (Stata 19), `ddml` | `GenericML`, `grf` | `econml` |
