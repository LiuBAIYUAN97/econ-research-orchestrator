# Data Engineering, Stata Production Templates, and Research Agent Operations

Synthesized from **《经管数据获取与清洗手册》（2026，28章）**, **《经管实证 Stata 代码模板库（2026）》（Ch. 0-19）**, and **《社会科学研究 Agent Skills 手册 · 通用版 2026》（12章 / 128 Skills）**.

## 1. Data Acquisition, Privacy, and Cleaning Discipline

**Four Iron Principles:** (1) Raw files are strictly read-only; (2) Every cleaning step is scripted; (3) Every filtering/coding decision is documented with rationale; (4) Every output traces back to its exact source and version.

> **China Data Tool Discovery:** For 211 indexed Chinese data acquisition Agent Skills and MCP servers (economics, finance, city/environment, policy texts, firm risk/bidding, Hong Kong/Taiwan data, and microdata APIs), load `references/12-china-data-skills-and-mcp-catalog.md`. All entries require local verification (marked `未安装实测`/`未连接实测` as of 2026-12-21).

### Six Required Data Deliverables

1. Data Requirements Sheet (population, unit of observation, outcome reference period, treatment exposure, covariates, license).
2. Source & License Ledger (URL, download date, wave/release version, redistribution & AI rules).
3. Raw File Inventory + Checksums.
4. Cross-Wave Variable Mapping Dictionary (`analysis_name`, `source_name`, `question_or_item`, `population`, `reference_period`, `unit`, `missing_codes`, `transformation`, `valid_range`, `code_location`).
5. Reproducible Cleaning Scripts (`01_clean.do` / Python ETL).
6. Sample Quality & Funnel Report (primary keys, merge rates, missingness, sample funnel counts, core distributions).

### Major Chinese & International Database Gotchas

- **CFPS (Peking Univ.):** Check personal vs. family-economy vs. family-relationship units before merging (`isid pid`, `merge m:1 fid`); sub-provincial codes in public files are not real administrative codes. **Strict AI Privacy Rule:** Never upload raw individual/household microdata (even with names stripped) to external AI services; use only public codebooks, variable labels, and non-reidentifiable aggregates.
- **CGSS (Renmin Univ. / CSSD 2026 platform):** Repeated cross-section, *not* a tracking panel (`egen pooled_id = group(wave respondent_id)` cannot support unit FE). County/village IDs are anonymized—never match anonymized county IDs to real macro county data.
- **CHARLS / CHFS / CHNS / CLDS:** Always align survey reference periods (past week vs. past year) and set `xtset pid year, delta(2)` (or actual wave gap) so `L.` does not produce false missingness.
- **Listed Firms, Patents & Regional/Macro Data:** Standardize firm names and entity matching with auditable validity windows; deflate monetary values to a consistent base year and unit (yuan vs. 10k yuan); verify administrative boundary changes across years.

### Four Silent Stata Bug Traps (Audit Every Script)

1. `keep if income > 0` **keeps missing values** (`.`, `.a`, `.b` are $+\infty$ in Stata). Always write `keep if income > 0 & !missing(income)`.
2. `duplicates drop pid year, force` silently deletes conflicting real records. Inspect `duplicates tag` and resolve rules explicitly first.
3. `merge ..., nogen` hides merge diagnostics. Always generate `gen(m_flag)`, tabulate `tab m_flag, missing`, assert expected cardinality, and record sample counts before dropping.
4. `xtset pid year` defaults to `delta(1)`; for biennial surveys, `L.x` returns all missing unless `delta(2)` is specified.

### 20-Item Analysis Sample Delivery Acceptance Checklist (Appendix E)

Verify before freezing the analysis dataset: (1) Source & license traceable, (2) Raw files untouched with hashes, (3) Row unit explicit, (4) Primary keys unique (`isid`), (5) Cross-wave definitions/units/reference periods aligned, (6) Merge cardinality & row changes explained, (7) Entity-name matching auditable, (8) Special missing codes (`-8/-9/.a/.b`), skip-patterns, and true zeros separated, (9) Row-sum/aggregation missing rules explicit, (10) Policy/interview/outcome timing aligned, (11) Price deflation & currency unified, (12) Panel gaps & attrition logged, (13) Outlier/winsorizing rules justified with raw variable preserved, (14) Scale direction & scoring verified, (15) Survey weights & design scope clear, (16) Step-by-step sample funnel logged, (17) Core distributions & orders of magnitude sanity-checked, (18) Environment/entry-point/dependencies reproducible, (19) Privacy/AI/licensing compliant, (20) Residual limits & manual edits documented.

## 2. Stata 17/18/19 Production Code Architecture (`STATA代码库.pdf`)

Organize every empirical project around a single reproducible `master.do` with relative paths (`global root`, `global raw`, `global clean`, `global out`, `global code`) and numbered modules:

| Module | Core Commands & Publication Standards |
|---|---|
| `00_master.do` | Set `version 18`, `set seed`, define globals, call modules sequentially, write full log |
| `01_clean.do` | `isid`, `assert`, `clonevar`, `winsor2` (1%/99%, keep raw var), missing-code recoding |
| `02_sumstats.do` | `estpost summarize` / `ttest` / `corr` $\to$ `esttab` (Word `.rtf`/LaTeX `.tex` booktabs) |
| `03_baseline.do` | `reghdfe y d $controls, absorb(id year) vce(cluster cluster_var)`; compute within-SD magnitude |
| `04_did.do` | `bacondecomp` / `estat bdecomp`, `csdid`/`xthdidregress aipw`, `eventstudyinteract`, `did_imputation`, `did_multiplegt_dyn`/`xtswitchdid` |
| `05_event_honest.do` | Event-study dynamic leads/lags + `coefplot` + `honestdid` ($\Delta^{RM}(\bar{M})$) |
| `06_iv.do` | `ivreghdfe`, `ivreg2, first`, `weakivtest`, `weakiv`, `ivdesc`, `plausexog` |
| `07_rdd_psm.do` | `rdrobust`, `rddensity`, `rdplot`; `psmatch2`, `teffects`, `tebalance` |
| `08_robust_placebo.do` | `ritest` (randomization inference), `boottest` (wild cluster bootstrap), `rwolf`/`rwolf2` (Romano-Wolf), `psacalc` (Oster $\delta$), `ppmlhdfe`, `synth`/`sdid` |
| `09_mech_het.do` | Same-design $D \to M$, `reghdfe` interactions, `suest`, `margins`/`marginsplot`, `mediate`, `cate` |
| `10_tables_figs.do` | `esttab` (clean publication tables), `coefplot`, `binscatter`, `spmap` |

*Community command caution:* Record exact package versions and installation sources (`ssc`, GitHub) in `00_install.do`; verify option names against local `help <cmd>`.

## 3. Social Science Research Agent 12-Chapter Lifecycle Map (128 Skills)

Use this lifecycle map from *《社会科学研究 Agent Skills 手册 · 通用版 2026》* to classify any social-science research task and enforce human-in-the-loop checkpoints:

1. **Ch. 1 Question, Theory & Contribution (`R01`-`R10`):** Puzzle decomposition, contribution audit, novelty search, theory/construct maps, mechanism/competing-explanation generation, feasibility pre-mortem.
2. **Ch. 2 Design, Measurement & Ethics (`D01`-`D10`):** Target population & estimand, operationalization, validity threat map, questionnaire/scale audit, pre-registration/PAP, power/MDE, ethics & privacy minimization.
3. **Ch. 3 Literature Discovery & Citation Audit (`L01`-`L12`):** Cross-language query translation, multi-DB orchestration, snowballing, DOI/metadata verification, deduplication, retraction/correction check (`L10`), search audit log.
4. **Ch. 4 Systematic Review & Evidence Synthesis (`S01A`-`S10A`):** Protocol & inclusion criteria, 2-stage screening, bias assessment, PRISMA flow ledger, Meta-analysis verification.
5. **Ch. 5 Data Discovery, Acquisition & Compliance (`A01`-`A10`):** Data spec sheet, public/admin/API/web/PDF-table acquisition, raw snapshots, license & access audit.
6. **Ch. 6 Data Engineering & Governance (`E01`-`E12`):** Profiling, dictionary/lineage, scripted cleaning, missing/outlier audits, entity resolution, panel tracking, merge audit, de-identification, version hashing, dataset freeze.
7. **Ch. 7 Quantitative Analysis & Inference (`Q01`-`Q12`):** EDA, survey weights, regression audit, discrete/limited DV, panel/time-series diagnostics, multilevel/SEM, multiple imputation, multiple-testing correction, Monte Carlo validation, statistical reporting cross-check.
8. **Ch. 8 Causal Inference & Experiments (`C01`-`C10`):** Estimand lock, DAG/confounder audit, design selection, policy calendar, assumption audit, method-specific diagnostics, placebos, sensitivity bounds, heterogeneity/mechanisms, randomization audit.
9. **Ch. 9 Qualitative & Mixed Methods (`K01`-`K12`):** Interview/focus-group guides, anonymization, codebook, dual-coding consensus log, process tracing, QCA, mixed-method integration.
10. **Ch. 10 Computational Social Science (`X01`-`X12`):** Corpus building, human gold set + LLM annotation validation (`X04`—never equate model confidence with measurement validity), topic/embedding audit, NER, network & geospatial analysis.
11. **Ch. 11 Robustness, Reproducibility & Skill Engineering (`V01`-`V12`):** Specification curve/Multiverse (`V01`), independent cross-implementation (`V02`), dependency lock (`V04`), one-click master script (`V05`), FAIR/TIER replication package (`V07`), AI prompt/model audit trail (`V08`), decision ledger (`V09`), **cold-start replication review (`V10`)**.
12. **Ch. 12 Writing, Submission & Peer Review (`W01`-`W06`):** Argument thread, table/figure design, claim-citation-fact audit (`W03`), journal policy/AI disclosure (`W04`), referee red-teaming & rebuttal (`W05`), open-materials release (`W06`).
