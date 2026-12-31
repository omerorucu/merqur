<div align="center">

<img src="icon/MerQur_icon_256.png" alt="MerQur" width="160" />

# MerQur

### *Data · Analysis · Model · Meaning*

**ANALYZE · MODEL · INTERPRET · REPORT**

*İNCELE · MODELLE · YORUMLA · RAPORLA*

*ANALIZA · MODELA · INTERPRETA · REPORTA*

**End-to-End Academic Data Analysis & Reporting Platform**
*by Ömer K. Örücü*

---

![Version](https://img.shields.io/badge/version-3.2.1-7C3AED?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue?style=flat-square)
![Languages](https://img.shields.io/badge/i18n-TR%20%7C%20EN%20%7C%20ES-success?style=flat-square)
![Analyses](https://img.shields.io/badge/analyses-196%20%2B%207%20map-7C3AED?style=flat-square)
![APA 7](https://img.shields.io/badge/reports-APA%207-27AE60?style=flat-square)
![Validated](https://img.shields.io/badge/validated-R%20%7C%20SPSS%20%7C%20SAS-0F766E?style=flat-square)

<img src="assets/ataturk_soz_tr.jpg" alt="Mustafa Kemal Atatürk" width="640" />

<sub><i>“Societies that wish to live in comfort without working, without tiring and without producing are doomed
to lose first their dignity, then their freedom, and then their independence and their future.”</i>
— Mustafa Kemal Atatürk</sub>




</div>

---

## 🔍 What is MerQur?

**MerQur** is an **integrated, end-to-end statistics platform** designed for academic
data analysis. From data ingestion to APA-7 publication-ready reports —
everything in a single tool.

MerQur's analyses have been **validated option by option against R, SPSS and SAS** on independent,
publicly available datasets: **140 analysis forms, 495 distinct datasets (686 analysis–dataset pairs) and
7,180 validation cases**, with every number in the output compared (2.36 million statistics). All MerQur
errors found in these comparisons were fixed (see [Validation](#-validated-against-r-spss-and-sas)).

<div align="center">

| **196** | **22** | **7** | **APA 7** |
|:---:|:---:|:---:|:---:|
| Statistical<br>Analyses | Analysis<br>Categories | Map-tab<br>Methods | Report<br>Generator |

</div>

In a single tool: **data import** · **descriptive statistics** · **parametric & non-parametric tests** · **regression** (LASSO, Robust, Quantile, GAM) · **survival analysis** (Cox, KM, Time-Dependent Cox) · **mixed models** (LMM, GLMM, GEE) · **multivariate** (PCA, EFA, CFA, LDA, CCA) · **complex survey design** · **spatial analysis** (KDE, Hexbin, DBSCAN, Hotspot, Moran's I, kriging) · **meta-analysis** · **SEM & IRT** · **econometrics** (panel, IV, propensity score, DiD) · **time series** (ARIMA, VAR, cointegration, GARCH) · **APA 7 reports** in DOCX/PDF/HTML/Excel.

---

## 👥 Who is it for?

| | | |
|---|---|---|
| 🎓 **Graduate students** writing theses | 🔬 **Researchers** at universities & institutes | 🩺 **Health sciences** (clinical, epidemiology, biostatistics) |
| 📊 **Social scientists** (psychology, sociology, education) | 💼 **Data analysts** moving from SAS / SPSS / R | 📈 **Econometricians** in economics, finance, public policy |

---

## ✔ Validated Against R, SPSS and SAS

The analyses were recomputed on **independent, publicly available datasets** downloaded from the
internet, and their output was compared **option by option** with **R 4.5.3**, **IBM SPSS Statistics 27**
and **SAS 9.4 (SAS/STAT 15.4, SAS/ETS 15.4)**, and with published values from textbooks, software
documentation and NIST reference datasets where they exist.

*Scope:* the comparison tables below come from the main validation round (MerQur 2.0–2.1, 131 analyses
plus Map-tab methods and tools). Analyses added later (moderation and mediation analyses, multi-location
trials) were validated separately against reference implementations in R and SAS. The MerQur side of the
validation was re-run with a frozen copy of MerQur 2.3.1 (R, SPSS and SAS reference outputs
unchanged); errors found were fixed in MerQur 2.3.2.

<div align="center">

| **140** | **495** | **7,180** | **7,340** |
|:---:|:---:|:---:|:---:|
| Analysis forms<br>(incl. Map tab and tools) | Distinct public datasets<br>(686 analysis–dataset pairs) | Validation cases<br>(analysis × dataset × options) | Parameter options<br>tested |

</div>

Within these cases, **every number in the output** was checked, not only the headline result: each
coefficient, standard error, test statistic, p value, interval limit, fit index, pairwise comparison,
cluster label and forecast, against each reference that provides it. This gives **2,359,810 individual
statistic comparisons**. They measure the *breadth* of the check; they are not 2.36 million independent
tests (numbers from the same model depend on each other, e.g. a correct standard error largely implies a
correct confidence interval). Every comparison was classified:

| Class | Comparisons | Share* | Meaning |
|---|--:|--:|---|
| **Agree** | 2,072,921 | 94.2% | Same value within the numerical tolerance of the statistic |
| **Definitional difference** | 68,901 | 3.1% | The programs use a different, documented definition (e.g. SPSS vs. R default for a df, a quantile type, a variance divisor); MerQur offers the alternative as an option where it is in use |
| **Random variation** | 37,892 | 1.7% | Bootstrap, permutation, cross-validation or MCMC results that differ only by Monte Carlo error |
| **Reference limitation** | 16,641 | 0.8% | The reference program rounds, truncates or cannot compute the value |
| **Unexplained** | 4,817 | 0.2% | A small residual difference whose cause could not be pinned down; documented per analysis |
| **Published-value discrepancy** | 339 | 0.02% | The published reference value itself differs from all programs |
| **MerQur error** | **0** | **0%** | All MerQur errors found in these comparisons were fixed before release |

\* Share of the 2,201,511 comparisons that have a counterpart in the reference (158,299 statistics
have no equivalent in that program and are not counted).

| Reference | Comparisons | Agree* |
|---|--:|--:|
| R 4.5.3 | 1,134,135 | 93.9% |
| SPSS 27 | 569,712 | 94.3% |
| SAS 9.4 | 584,804 | 94.3% |
| Published values | 71,159 | 96.7% |

**What you can check yourself.** The validation datasets are attached to the v2.3.0 release
([`MerQur-2.3.0-validation-datasets.zip`](https://github.com/omerorucu/merqur/releases/download/v2.3.0/MerQur-2.3.0-validation-datasets.zip)):
one folder per analysis, the data files used, and an index (`DIZIN.csv`) with the **source URL and
SHA-256** of every file, so each comparison can be reproduced from the original source.

---

## 🧭 MerQur in Detail

### 1 · Data in, ready to analyse
- **Open almost anything**: Excel (`.xlsx/.xls`), CSV/TSV, SPSS `.sav`, Stata `.dta`, SAS `.sas7bdat`,
  R `.rds`, JSON and Parquet (Ctrl+O).
- **Automatic column typing** with colour codes: 🔵 numeric · 🟠 categorical · 🟢 geographic (lat/lon) ·
  🟣 date · 🔴 binary · ⚪ text. You can override any type.
- **Multiple-response columns** (comma or semicolon separated answers) are detected and highlighted;
  binary indicator sets can be grouped into multiple-response sets.
- **Data tab**: an editable table with undo/redo and column add/delete, **wide-to-long reshaping** for
  repeated measures, **Encoding** (dummy and ordinal coding with value mapping), **Merge** (key-based
  joins with key validation) and a **data profile** that suggests suitable analyses.
- **Missing data**: multiple imputation (chained equations, monotone imputation) with MNAR
  sensitivity analysis.
- Fully empty rows inside a file are kept as observations (as R does); only trailing empty rows are dropped.

### 2 · 196 analyses with professional options
- **22 categories** in the Statistics tab: descriptive statistics, normality, parametric and
  non-parametric tests, categorical data, multiple response, association and multivariate, meta-analysis,
  regression, econometrics and causal inference, classification, clustering and dimension reduction,
  scales and surveys, complex samples, advanced models, survival, time series, finance and economics, clinical reporting.
- **SPSS/SAS-level options**: post-hoc families (Tukey, REGWQ, Games-Howell, Dunnett, Scheffé …),
  planned and custom contrasts (L matrix), Type I/II/III sums of squares, estimated marginal means,
  robust and cluster-robust standard errors, exact and Monte Carlo p values, effect sizes with
  confidence intervals, assumption tests, and alternative definitions where programs differ.
- **Mixed and multilevel models**: LMM, GLMM, GEE, nested and crossed designs, variance components,
  reference-level choice, interactions and group × time marginal means.
- **Survival**: Kaplan-Meier, Cox (incl. time-dependent and frailty/cluster-robust), parametric AFT,
  competing risks, interval censoring, survey-weighted Cox.
- **Complex samples**: strata, clusters, weights and finite-population corrections with Taylor
  linearisation or replicate weights (jackknife, BRR, Fay, bootstrap).
- **Modern methods**: Bayesian t test, correlation, ANOVA and hierarchical models; SEM, CFA, PLS-SEM,
  IRT, LCA/LPA; GAM, LOESS, response surface regression; regularised regression; CART, random forest,
  gradient boosting, SVM, KNN, MLP; VAR, cointegration, GARCH, ARIMA, ETS, unobserved components.

### 3 · Map tab: spatial analysis built in
- Latitude/longitude columns are detected automatically and drawn on an interactive map.
- **7 spatial methods**: KDE density, hexbin, spatial DBSCAN, Moran's I (global and LISA),
  Getis-Ord Gi\* hot spots, empirical variogram with kriging, and point pattern analysis
  (Ripley's K/L, G/F/J, Clark-Evans, CSR envelopes).
- **Vector layers** (SHP, KML, KMZ, GPKG, GeoJSON) as overlays, and **geotagged photos** (EXIF + GPS)
  imported straight into a data table for fieldwork.
- Spatial regression (SAR, spatial error, GWR) in the Statistics tab.

### 4 · Results you can read
- Every run produces a **result card** with *Results · Chart · Table · Frequency* tabs; cards stay in
  the session history and can be sent to the report.
- Each analysis writes three plain-language paragraphs in the interface language — **Purpose**,
  **Assumptions**, **Interpretation** — and an **APA 7 summary line**.
- Undefined values are shown as "—" and very small p values as "p < .001".
- Charts can be adjusted (axis limits, colours, zoom) and refined further in the **Chart Studio**.
- **Tools tab**: Chart Studio, **power analysis** and **sample size** calculators, and a
  **randomization plan** for designing trials.

### 5 · Publication-ready reports
- **APA 7 report generator**: select cards and export one document with a cover page, numbered tables
  and figures, and italicised statistical symbols.
- Formats: **DOCX · PDF · HTML · Excel**, and **LaTeX** tables.
- Reports are written in the active language (Turkish, English or Spanish).

### 6 · Reproducible analysis scripts
- Every analysis you run is recorded with its full form settings. Save the session as an analysis
  script (`.mqs`) and **replay it later on the same or updated data**, including from the command line,
  to regenerate all results, tables and charts.

### 7 · Multilingual, signed and self-updating
- **Turkish · English · Spanish** interface, switchable without restarting; on first start MerQur opens in
  the language of your operating system (English for other languages); language packs can be added.
- Code-signed Windows installer, Apple-notarized macOS build, Linux AppImage.
- **Help → Check for Updates** downloads only the files that changed.

### 8 · Learn with real examples
- **15 discipline sample packs** with field-specific datasets for every analysis, each with a scenario,
  variable selection, MerQur output and interpretation (Turkish and English).
- Press **F1** for the full in-app user guide (Turkish, English, Spanish).

> **Free for academic use** — registered work, T.C. Kültür ve Turizm Bakanlığı no. 2026/18517.
> DOI: `10.53463/merqur.2026001`.

---

## 📥 Download

> Pre-built binaries — no Python installation required.

**Latest release: v3.2.1** — see the
[release notes](https://github.com/omerorucu/merqur/releases/tag/v3.2.1) and the
full changelog in [English](CHANGELOG.en.md) or [Turkish](CHANGELOG.md).

| Platform | Installer | Notes |
|---|---|---|
| 🪟 **Windows 10/11** | [`MerQur-3.2.1-windows-x64-Setup.exe`](https://github.com/omerorucu/merqur/releases/download/v3.2.1/MerQur-3.2.1-windows-x64-Setup.exe) · 370 MB | Code-signed · run the installer |
| 🪟 **Windows portable** | [`MerQur-3.2.1-windows-x64-portable.zip`](https://github.com/omerorucu/merqur/releases/download/v3.2.1/MerQur-3.2.1-windows-x64-portable.zip) · 571 MB | Extract & run `MerQur.exe` |
| 🍎 **macOS (Apple Silicon)** | [`MerQur-3.2.1-macos.dmg`](https://github.com/omerorucu/merqur/releases/download/v3.2.1/MerQur-3.2.1-macos.dmg) · 649 MB | Notarized by Apple · macOS 12.3 or later · open the DMG and drag MerQur to Applications |
| 🍎 **macOS (Intel)** | [`MerQur-3.2.1-macos-intel.dmg`](https://github.com/omerorucu/merqur/releases/download/v3.2.1/MerQur-3.2.1-macos-intel.dmg) · 709 MB | Notarized by Apple · macOS 12 or later · for Intel Macs; the row above is for Apple Silicon |
| 🐧 **Linux** | [`MerQur-3.2.1-linux-x86_64.AppImage`](https://github.com/omerorucu/merqur/releases/download/v3.2.1/MerQur-3.2.1-linux-x86_64.AppImage) · 975 MB | `chmod +x` & run |

**Linux notes** — the AppImage is built on Ubuntu 22.04 and runs on 64-bit distributions with glibc 2.35
or later (Ubuntu 22.04+, Debian 12+, Linux Mint 21+, Fedora 36+). If it does not start:
`AppImages require FUSE to run` → `sudo apt install libfuse2` (Ubuntu 24.04+: `libfuse2t64`; Fedora:
`sudo dnf install fuse-libs`), or run with `--appimage-extract-and-run`;
`could not load the Qt platform plugin xcb` → `sudo apt install libxcb-cursor0 libxkbcommon-x11-0 libegl1 libgl1`.


**Validation datasets** (v2.3.0 release) — [`MerQur-2.3.0-validation-datasets.zip`](https://github.com/omerorucu/merqur/releases/download/v2.3.0/MerQur-2.3.0-validation-datasets.zip) · 42 MB:
the independent datasets used to validate every analysis against R, SPSS and SAS, organised by
analysis name, with the source URL and SHA-256 of every file.

The newest release is always at [releases/latest](https://github.com/omerorucu/merqur/releases/latest).

**Sample data packs** — 15 discipline packs, each with 130+ ready-to-use datasets matching the MerQur analyses
(Medicine, Anaesthesiology, Dentistry, Infectious Diseases, Education, Psychology & Sociology, Social Sciences,
Economics & Business, Engineering, Natural Sciences & Mathematics, Landscape Architecture, Limnology,
Forest Genetics, Agriculture/Forestry/Aquatic, Sport Sciences). Download them from the
[MerQur download page](https://merqur.sdu.edu.tr/en/download/).

> 💡 Auto-update built in — Help → Check for Updates pulls only changed files.

---

## 🚀 Quick Start

1. **Open data** (Ctrl+O) — Excel / CSV / SPSS `.sav` / Stata `.dta` / SAS `.sas7bdat` / R `.rds` / JSON / Parquet
2. **Data tab** — columns are auto-classified:
   - 🔵 Numeric · 🟠 Categorical · 🟢 Geo (lat/lon) · 🟣 Date · 🔴 Binary · ⚪ Text
   - Multi-choice columns (comma/semicolon-separated) auto-highlighted in purple
3. **Statistics tab** — pick analysis from the sidebar (196 options across 22 categories)
4. **Run** ▶ — results appear as a **card** with Results / Chart / Table / Frequency tabs
5. **Report tab** — select cards → export to **DOCX / PDF / HTML / Excel** with cover page

Every analysis ships with three auto-generated paragraphs in your locale:
**Purpose** · **Assumptions** · **Interpretation**, plus an **APA 7 summary** line:

```
── APA 7 SUMMARY ──
t(118) = 2.45, p = .016, d = 0.45 (small)
```

(Symbols `t · p · d · F · r · M · SD · η² · χ² · …` are auto-italicised in DOCX exports.)

---

## 🧮 Analysis Catalogue

<details>
<summary><b>📊 Descriptive</b> — 2 analyses</summary>

- Descriptive Statistics
- Tolerance Intervals (Normal and Distribution-Free)

</details>

<details>
<summary><b>🔍 Normality</b> — 1 analysis</summary>

- Normality Tests

</details>

<details>
<summary><b>📈 Parametric Tests</b> — 14 analyses</summary>

- One-Sample t-Test
- Independent t-Test
- Paired t-Test
- One-Way ANOVA
- Analysis of Means (ANOM)
- Two-Way ANOVA
- Repeated Measures ANOVA
- Mixed-Design (Split-Plot) ANOVA
- Multi-Location Randomized Complete Block Design (Combined Analysis)
- MANOVA
- ANCOVA
- Bootstrap CI
- Permutation Test
- Multiple Comparison Correction

</details>

<details>
<summary><b>📉 Non-Parametric Tests</b> — 7 analyses</summary>

- Mann-Whitney U
- Wilcoxon Signed-Rank
- Kruskal-Wallis
- Friedman
- Binomial Test
- Sign Test
- Runs Test

</details>

<details>
<summary><b>📋 Categorical Data</b> — 9 analyses</summary>

- Chi-Square Independence
- Chi-Square Goodness of Fit
- Fisher's Exact Test
- McNemar Test
- Cohen's Kappa
- Cochran-Mantel-Haenszel (CMH)
- Age Standardization and SMR
- Log-Linear Model
- Crosstab

</details>

<details>
<summary><b>📋 Multi-Choice Responses</b> — 4 analyses</summary>

- MR Frequency Analysis
- MR × Categorical Crosstab
- MR × MR Crosstab
- Cochran's Q Test

</details>

<details>
<summary><b>🔗 Association</b> — 6 analyses</summary>

- Correlation Analysis
- Bland-Altman
- Effect Size Calculator
- Canonical Correlation
- Correspondence Analysis (CA)
- Variable Clustering

</details>

<details>
<summary><b>🧩 Meta-Analysis</b> — 5 analyses</summary>

- Meta-Analysis
- Multivariate Meta-Analysis
- Three-Level Meta-Analysis
- Network Meta-Analysis
- Exact-Likelihood Binary Meta-Analysis

</details>

<details>
<summary><b>📐 Regression</b> — 14 analyses</summary>

- Multiple Linear Regression
- Logistic Regression
- Poisson / Negative Binomial Regression
- Gamma / Inverse Gaussian / Tweedie GLM
- Relative Risk and Prevalence Ratio (Log-Binomial / Modified Poisson)
- Multinomial Logistic Regression
- Ordinal Logistic Regression
- Ridge Regression
- Lasso Regression
- LMM (Linear Mixed Models)
- Nested LMM (Multi-Level Hierarchical Mixed Model)
- Crossed LMM (Crossed Random Effects Mixed Model)
- GEE (Generalized Estimating Equations)
- GLMM (Generalized Linear Mixed Models)

</details>

<details>
<summary><b>🏛 Econometrics / Causal Inference</b> — 7 analyses</summary>

- Panel Data Regression
- Panel Additional Tests and Estimators
- Instrumental Variables (2SLS)
- Propensity Score Analysis
- Difference-in-Differences (DiD)
- Sample Selection and Truncated Regression (Heckman)
- Robust Standard Errors (HC / HAC / Cluster)

</details>

<details>
<summary><b>🎯 Classification</b> — 11 analyses</summary>

- ROC Curve
- TSS
- Confusion Matrix Metrics
- Random Forest
- Support Vector Machine (SVM)
- Gradient Boosting
- Decision Tree (CART)
- Neural Network (MLP)
- k-Nearest Neighbors (KNN)
- Naive Bayes
- Discriminant Analysis (LDA / QDA)

</details>

<details>
<summary><b>🧬 Clustering</b> — 9 analyses</summary>

- K-Means Clustering
- Hierarchical Clustering
- DBSCAN
- Latent Class Analysis (LCA)
- Latent Profile Analysis (LPA)
- PCA
- t-SNE
- Multidimensional Scaling (MDS)
- UMAP

</details>

<details>
<summary><b>📝 Survey</b> — 9 analyses</summary>

- Cronbach's Alpha
- Likert Scale Analysis
- Exploratory Factor Analysis (EFA)
- ICC (Intraclass Correlation)
- CFA (Confirmatory Factor Analysis)
- Structural Equation Model (SEM)
- PLS-SEM (Partial Least Squares Path Modeling)
- Item Response Theory (IRT / Rasch)
- Content Validity (Lawshe CVR / CVI)

</details>

<details>
<summary><b>🗂 Complex Survey</b> — 7 analyses</summary>

- Weighted Mean (Survey Means)
- Weighted Frequency (Survey Freq)
- Weighted Total (Survey Total)
- Weighted Linear Regression (Survey Reg.)
- Weighted Logistic Regression (Survey Logistic)
- Complex-Survey Ordinal Logistic Regression
- Complex-Survey Multinomial Logistic Regression

</details>

<details>
<summary><b>⚡ Advanced</b> — 27 analyses</summary>

- VARCOMP (Variance Components Analysis)
- GAM (Non-Linear Regression)
- LOESS (Local Regression)
- Response Surface Regression
- Non-Linear Regression
- Robust Regression (M-estimator)
- Quantile Regression
- Regularized Regression (LASSO/Ridge/ElasticNet)
- Partial Least Squares (PLS)
- Probit Regression
- Tobit Regression (Censored)
- Exact Logistic Regression
- Truncated Regression
- Zero-Truncated Count Regression
- Interval Regression
- Conditional Logit (Choice Model)
- Bayesian t-Test (BEST)
- Bayesian Correlation
- Bayesian ANOVA
- Bayesian Linear Regression
- Hierarchical Bayesian Regression
- SAR (Spatial Autoregressive Lag)
- Spatial Error Model
- GWR (Geographically Weighted Regression)
- Global Moran's I
- SAC (Spatial Lag + Error)
- Multiple Imputation

</details>

<details>
<summary><b>🔀 Moderation & Mediation</b> — 7 analyses</summary>

- Moderation Analysis
- Mediation and Conditional Process Analysis
- Multilevel Mediation
- Path Analysis
- Causal Mediation Analysis
- Multilevel SEM Mediation
- Bayesian Mediation Analysis

</details>

<details>
<summary><b>⏱ Survival</b> — 10 analyses</summary>

- Kaplan-Meier Survival Analysis
- Cox Regression
- Penalized Cox Regression (Lasso / Ridge / Elastic Net)
- Parametric Survival (AFT)
- Competing Risks
- Time-dependent Cox Regression
- Complex-Survey Cox Regression (Weighted)
- Interval-Censored Survival
- Discrete-Time Survival (Person-Period)
- Frailty Cox

</details>

<details>
<summary><b>📅 Time Series</b> — 17 analyses</summary>

- Time Series
- STL Seasonal Decomposition
- ARIMA Forecast
- Exponential Smoothing (Holt-Winters)
- Mann-Kendall + Sen's Slope
- Anomaly Detection
- VAR (Vector Autoregression)
- Structural VAR (SVAR, A/B Restrictions)
- Local Projections (Impulse Responses)
- Cointegration (Johansen / Engle-Granger)
- GARCH (Volatility Model)
- Unobserved Components Model (Structural Time Series)
- Causality (Granger / Toda-Yamamoto / Hatemi-J)
- Unit Root Tests (DF-GLS / ERS / Ng-Perron / Zivot-Andrews)
- Cointegration with Breaks (Phillips-Ouliaris / Gregory-Hansen)
- Forecast Accuracy Comparison (Diebold-Mariano)
- Volatility Spillover (Diebold-Yilmaz) and Generalized IRF

</details>

<details>
<summary><b>💹 Finance</b> — 5 analyses</summary>

- Event Study
- Fama-MacBeth and Multifactor Asset Pricing
- Portfolio Optimization (Markowitz)
- Investment Performance Measures
- Value at Risk and Expected Shortfall (VaR / ES)

</details>

<details>
<summary><b>💹 Economics</b> — 3 analyses</summary>

- Oaxaca-Blinder Decomposition
- Inequality and Poverty Measures
- Trend and Cycle Filters

</details>

<details>
<summary><b>🩺 Clinical Reporting</b> — 10 analyses</summary>

- Trend in Proportions (Cochran-Armitage)
- Peto Odds Ratio Meta-Analysis
- Restricted Mean Survival Time (RMST) Difference
- Landmark Survival Analysis
- Additive Interaction (RERI, AP, Synergy Index)
- Population Attributable Fraction (PAF)
- Cumulative Meta-Analysis
- Calibration and Decision Curve Analysis
- Table 1 (Baseline Characteristics)
- Minimization (Pocock-Simon Allocation)

</details>

<details>
<summary><b>🏭 Quality and Industrial</b> — 12 analyses</summary>

- Variables Control Charts (X-bar/R, X-bar/S, I-MR)
- Attributes Control Charts (p, np, c, u)
- CUSUM and EWMA Control Charts
- Process Capability (Cp, Cpk, Pp, Ppk, Cpm)
- Gage R&R Study (Crossed)
- Attribute Agreement Analysis
- Pareto Analysis
- Acceptance Sampling (Attributes)
- Weibull Reliability Analysis
- Multi-Vari Chart
- Two-Level Factorial Design
- Taguchi Design

</details>

<details>
<summary><b>🗺 Map Tab</b> — spatial methods</summary>

- **KDE** density map (heatmap)
- **Hexbin** density (scalable to 50K+ points)
- **DBSCAN-Spatial** clustering
- **Getis-Ord G\*** hotspot analysis
- **Moran's I** spatial autocorrelation (global + local)

</details>

<details>
<summary><b>🆕 Added in v3.2.1</b> — "Bergama"</summary>

- New Explanation tab next to the result tabs: the Reference Book chapter of the selected analysis, inside the program and offline
- Parameter tables explain how each option changes the result and how to interpret it
- Concepts a reviewer is likely to question are highlighted; computed results are the same as in v3.2.0

</details>

<details>
<summary><b>✅ Updated in v3.2.0</b> — "Bergama"</summary>

- 12 new analyses: exact logistic, truncated, zero-truncated count and interval regression; structural VAR and local projections; penalized Cox regression and person-period discrete-time survival; multivariate, three-level, network and exact-likelihood binary meta-analysis (196 analyses in 22 categories)
- The Tietjen-Moore outlier test and many new options (all off by default); results are now stored at full precision
- Edge cases and unidentified models now give explicit warnings or undefined values instead of misleading results
- The results of some analyses may differ from the previous version (listed under a separate heading in the changelog)

</details>

<details>
<summary><b>✅ Updated in v3.1.0</b> — data selection and accuracy release</summary>

- Case selection (filter), general data weighting that also accepts fractional weights, split-by-group, and a measurement level (nominal, ordinal, scale) for each column
- Findings of the validation sweeps made after 3.0.0 were fixed in one release: numbers that came out wrong or incomplete were corrected, and edge cases now give explicit warnings instead of misleading results
- Stepwise selection follows the marginality rule (an interaction does not enter before its main effects); probit standard errors come from the expected information
- The results of some analyses may differ from the previous version (listed under a separate heading in the changelog)

</details>

<details>
<summary><b>✅ Updated in v3.0.0</b> — quality and validation release</summary>

- New **Quality and Industrial** category with 12 analyses: variables and attributes control charts, CUSUM and EWMA charts, process capability, crossed Gage R&R, attribute agreement, Pareto analysis, attribute acceptance sampling, Weibull reliability, multi-vari chart, two-level factorial design (including fractional and Plackett-Burman) and Taguchi design
- New spatial analyses: global Moran's I and SAC (spatial lag + error); new **Compute Variable** (formula-based numeric columns, stored and re-run with scripts); sample data button for every analysis
- One number format everywhere: decimal point in every language, comma as thousands separator (files with decimal commas are still read)
- Existing analyses were re-examined through an extensive validation series; the results of some analyses may differ from the previous version (listed under a separate heading in the changelog)

</details>

<details>
<summary><b>✅ Updated in v2.9.1</b> — stable release</summary>

- Corrections found by checking existing analyses against real and edge-case data: handling of the time column (date formats, ordering, and a note when it cannot be ordered), misleading warnings and error messages, and agreement with documented definitions
- The results of some analyses may differ from the previous version (listed under a separate heading in the changelog)

</details>

<details>
<summary><b>✅ Updated in v2.9.0</b> — clinical and epidemiological reporting release</summary>

- 10 new analyses: Table 1, trend in proportions, additive interaction (RERI), attributable fraction (PAF), landmark survival analysis, RMST difference, Peto meta-analysis, cumulative meta-analysis, calibration and decision curve analysis, and minimization
- In the additional panel tests, the MacKinnon (1996) distribution function is available as an option for the Maddala-Wu p-values; the default is unchanged
- The results of existing analyses do not change

</details>

<details>
<summary><b>✅ Updated in v2.8.0</b> — finance and economics release</summary>

- 15 new analyses: causality (Granger, Toda-Yamamoto, Hatemi-J), additional unit root tests, cointegration with breaks, forecast comparison, spillover (GFEVD), event study, Fama-MacBeth, portfolio optimization, investment performance measures, value at risk and expected shortfall, Oaxaca-Blinder, inequality and poverty measures, trend and cycle filters, robust regression and extra panel tests
- The GARCH family now also offers IGARCH, APARCH, NAGARCH and GARCH-M with GED and skewed error distributions
- Confidence level can be chosen in most new analyses; long computations run in the background with a progress window; the results of existing analyses do not change

</details>

<details>
<summary><b>✅ Updated in v2.7.0</b> — validation and consistency release</summary>

- Each of the 145 analyses was reviewed against its source code; formulas were re-checked against the definitions in the primary sources and against independent computations, and the errors found were fixed
- Category order, the choice of the event category and confidence-level labels now follow the same rule in every analysis and are stated in the output; some results may differ from the previous version (listed under a separate heading in the changelog)

</details>

<details>
<summary><b>🆕 Updated in v2.6.0</b> — new analyses and validation release</summary>

- New analyses: content validity (Lawshe CVR and CVI; I-CVI, S-CVI and modified kappa) and a Naive Bayes classifier; a new ROC / AUC tab in power analysis (single AUC and comparison of two AUCs); optional exact p-values for Kruskal-Wallis, Friedman and contingency tables larger than 2×2
- Fixes found in independent reproduction and reference validation: SEM mean structure and second-order factors, the measurement-invariance score test, ARIMA estimation and automatic seasonal selection, decision-tree complexity parameter, complex-sample ordinal logistic standard errors; new options are off by default

</details>

<details>
<summary><b>🎯 Updated in v2.5.0</b> — accuracy and validation release</summary>

- Builds on independent validation studies (blind reproduction of published articles; NIST StRD certified datasets): results are stored at full precision, very small values are printed with significant digits
- Fixes for specific data situations in data loading, probit (natural response), GLMM/GEE, cointegration and Cox regression; new options (off by default) in panel regression, mixed models, MANOVA, ARIMA, Cox and robust regression, the Dunn test, machine learning and multiple imputation; faster multi-group CFA and measurement invariance

</details>

<details>
<summary><b>🛠 Updated in v2.4.1</b> — bug-fix release</summary>

- Fixes for Variance Components (ANOVA Type I with large nested designs; REML/ML with overlapping factor names, now on the Mixed Model engine) and for empty cells in Two-Way ANOVA, two-factor ANCOVA and Crossed Mixed Model; results for other data do not change

</details>

<details>
<summary><b>🆕 Added in v2.4</b> — New Analyses and Randomization Plan: 6 new analyses + 1 tool</summary>

- **Gamma / Inverse Gaussian / Tweedie GLM** for continuous positive responses (Tweedie also with exact zeros)
- **Relative Risk and Prevalence Ratio** (log-binomial / modified Poisson)
- **Complex-Survey Ordinal Logistic Regression** and **Complex-Survey Multinomial Logistic Regression**
- **Tolerance Intervals** (normal and distribution-free)
- **Analysis of Means (ANOM)**, including p-ANOM for proportions and u-ANOM for counts
- New tool: **Randomization Plan** (Tools > Calculators): completely randomized, randomized complete block,
  Latin square, factorial, split-plot and clinical trial randomization lists; field layout chart,
  export to Excel/CSV
- New options: Firth correction in Cox regression, stepwise selection in discriminant analysis, all subsets
  in linear regression, keeping observations with missing values in the design in weighted logistic regression
- **Data import**: numbers with a decimal comma or stored as text are now read as numbers
- GWR bandwidth search with lower and upper bounds; variable fields consistently named
  "Dependent variable" and "Independent variables" in all analyses
- The new analyses and options were validated against independent reference results, including published
  data; the new options are off by default

</details>

<details>
<summary><b>🛠 Updated in v2.3.2</b> — stable release</summary>

- **Requested vs applied settings**: if a selected option cannot be applied, MerQur no longer switches
  silently to another method; a block at the top of the result gives the requested setting, the applied
  setting and the reason (also in the result history, project file and Word/PDF reports)
- The options of every analysis were checked one by one; options that were previously ignored are now
  applied (e.g. robust regression MM, spatial GMM/S2SLS, Ridge/Lasso selection criterion,
  repeated-measures pairwise adjustment, Variety×Location random term in multi-location trials)
- **Fixes from an independent blind reproduction study** with data from published studies: negative
  binomial count regression, polychoric factor analysis and ordinal alpha with pairwise missing data,
  automatic ARIMA, CFA measurement invariance (MLM) and multiple-group models, two-way panel R²
- Numerically coded columns marked *categorical* in the Data tab are treated as categorical in all analyses
- Zero-cell 2×2 odds ratio, probit LD/ED limits, Welch ANOVA and the LMR test corrected; convergence
  warnings that were suppressed are now shown

</details>

<details>
<summary><b>🛠 Updated in v2.3.1</b> — maintenance release</summary>

- **macOS**: the 2.3.0 packages closed at launch on macOS 12–13; fixed (Intel: macOS 12+, Apple Silicon: macOS 12.3+)
- **Mixed models** (LMM, GLMM, GEE, nested and crossed LMM): user-defined level order in EMM tables and plots
  (e.g. chronological time points); simple comparisons adjusted within each level or as one family; Holm adjustment
- **GWR / MGWR**: improved MGWR bandwidth search; extra outputs for local R², local condition number and the Monte Carlo test
- **Custom contrasts**: parentheses and division in contrast expressions, e.g. `(A + B)/2 - C`
- MerQur opens in the language of your operating system on first start; the Windows installer no longer asks for a language
- Occasional crashes on closing and when started without a console fixed

</details>

<details>
<summary><b>🆕 Added in v2.3</b> — Moderation &amp; Mediation: 5 new analyses</summary>

- New **Moderation &amp; Mediation** category on a common **conditional process engine**
  (templates 1–92: conditional direct and indirect effects, simple slopes, Johnson-Neyman regions,
  index of moderated mediation, percentile/BCa bootstrap and Monte Carlo intervals)
- **Moderation Analysis** (Models 1–3)
- **Multilevel Mediation** (1-1-1, 2-1-1, 2-2-1)
- **Causal Mediation Analysis** (ACME/ADE, VanderWeele decomposition, sensitivity analysis)
- **Multilevel SEM Mediation (MSEM)** (random intercepts, latent cluster means)
- **Bayesian Mediation Analysis** (Models 4, 6, 7, 14; continuous and binary outcome)
- Path Analysis gains specific, total indirect and total effects
- The new analyses were validated against R, SAS and SPSS on independent, published datasets

</details>

<details>
<summary><b>🆕 Added in v2.2</b> — 1 new analysis + empty data sheet</summary>

- **Multi-location RCBD (combined analysis of variance)** for variety and value-for-cultivation trials:
  per-location tables (F, CV, LSD, letter groups) and combined ANOVA with location fixed or random,
  ten mean-separation methods, Dunnett and free contrasts, Type I-IV sums of squares, LS-means,
  mixed models (REML, ML, TYPE3, MIVQUE0; Kenward-Roger, Satterthwaite), location-specific error
  variances, missing plot (Yates), covariates, and G × E / stability analyses (AMMI, GGE biplot,
  Eberhart-Russell, Finlay-Wilkinson and eleven stability statistics) with 22 chart types —
  validated against SAS 9.4 and R
- **Empty data sheet on start-up** (var1, var2, …) that grows as you type or paste from Excel;
  decimal commas are converted, column types are inferred and can be changed from the header menu
- Results tab text added to Word, PDF, HTML, LaTeX and Excel reports
- **Robustness round**: all 132 analyses run with every option on broken, missing and extreme data
  (~9,000 runs); degenerate data now give an explanatory error or "—", as in R and SAS
- The in-app updater falls back to GitHub when merqur.sdu.edu.tr is unreachable

</details>

<details>
<summary><b>🆕 Added in v2.1</b> — 8 new analyses</summary>

- **PLS-SEM** (partial least squares path modeling: reliability, validity, HTMT, bootstrapped indirect effects)
- **LOESS** local regression · **response surface regression** (canonical and ridge analysis)
- **k-nearest neighbours (KNN)** · **age standardisation and SMR**
- **Unobserved components model** (structural time series)
- **Heckman sample selection** and truncated regression
- Map tab: **point pattern analysis** (Ripley's K/L, G/F/J, Clark-Evans, CSR envelopes)
- New options in existing analyses: custom contrasts (L matrix), GLMM/GEE interactions and group × time
  EMMs, replicate-weight survey variance (jackknife, BRR, Fay, bootstrap), panel unit-root tests, SUR/3SLS,
  REGWQ, lack-of-fit, Breusch-Pagan/White and Chow tests, spectral windows, CLS/ULS ARIMA and VARX,
  wide-to-long reshaping and LaTeX table export

</details>

<details>
<summary><b>🆕 Added in v1.0.20 - v1.0.24</b> — 15 analyses + kriging</summary>

- Mixed-design (split-plot) ANOVA · Meta-analysis (fixed/random effects, meta-regression, publication bias)
- Full SEM (measurement invariance, FIML) · Item Response Theory (Rasch, 2PL/3PL, GRM, PCM)
- Latent Class Analysis (LCA) · Latent Profile Analysis (LPA)
- Econometrics: panel data regression · instrumental variables (2SLS) · propensity score analysis · difference-in-differences
- Time series: VAR · cointegration (Johansen / Engle-Granger) · GARCH
- Machine learning: decision tree (CART) · neural network (MLP)
- Map tab: empirical variogram, model fitting and kriging
- Results validated against R; SPSS and SAS comparisons for the classic analyses

</details>

---

## 🌍 Multilingual

| Locale | Code | Coverage |
|---|---|---|
| 🇹🇷 Türkçe | `tr` | 100% |
| 🇬🇧 English | `en` | 100% (baseline) |
| 🇪🇸 Español | `es` | 100% |

**Add your own language** — drop a ZIP language pack via *Settings → Install Pack*.
Contact the author for the translator guide.

---

## 📖 Documentation

- 📘 **In-app User Guide** — press **F1** inside MerQur for the full feature
  reference (available in TR / EN / ES)
- 📄 **Promotional Presentation** — 57-page deck with worked examples for every
  analysis (uploaded as a Release asset)
- 📑 **Technical Note: Analyses** — every analysis with its options, worked
  examples and interpretation: [Turkish](https://github.com/omerorucu/merqur/releases/download/v2.3.0/MerQur-2.3.0-Teknik-Not-TR.pdf) ·
  [English](https://github.com/omerorucu/merqur/releases/download/v2.3.0/MerQur-2.3.0-Technical-Note-EN.pdf) (Release assets)
- 📊 **Technical Note: Charts** — all 353 charts of the Chart Studio, analysis
  panels, 3D options, Map and power analysis with data, settings and reading tips:
  [Turkish](https://github.com/omerorucu/merqur/releases/download/v2.3.0/MerQur-2.3.0-Grafik-Teknik-Notu-TR.pdf) ·
  [English](https://github.com/omerorucu/merqur/releases/download/v2.3.0/MerQur-2.3.0-Chart-Technical-Note-EN.pdf) (Release assets)

Developer and translator documentation lives with the source code;
contact the author for access.

---

## 🏗 MerQur Stands on Giants

> *Built upon a vast open-source ecosystem.*

### Python Ecosystem · Foundations of scientific computing
**NumPy** · **Pandas** · **SciPy** · **Statsmodels** · **Scikit-learn**
**Lifelines** · **pygam** · **svy** · **semopy**
**PyQt6** · **Matplotlib** · **Folium** · **Plotly**
**pyreadstat** · **openpyxl** · **python-docx** · **reportlab** · **Babel**

> ***«If I have seen further, it is by standing on the shoulders of giants.»***
> — *Isaac Newton*

---

## 📜 License

MerQur is **free for academic and personal use**. Source code is held privately
by the author. Binaries are distributed through GitHub Releases.

For **commercial licensing**, source access, or institutional deployment,
please contact the author directly.

---

## 💌 Dedication

<div align="center">

*Dedicated to*

### Nevin & Tuncer Örücü

✦

*The two principal components I have lost.*
*The model is meaningless without them.*

— Ömer K. Örücü

</div>

---

## 👤 Author & Contact

**Ömer K. Örücü**
📧 merqur@sdu.edu.tr
🏛️ Süleyman Demirel University

For bug reports, feature requests, or translation contributions:
[open an issue](https://github.com/omerorucu/merqur/issues) or email the author.

---

<div align="center">

**MerQur v3.2.1** · 196 Analyses · 7 Map Methods · 22 Categories · Spatial Modeling · APA 7 Reports

*With MerQur, your academic research stays one step ahead.*

© 2026 Ömer K. Örücü

</div>
