# MerQur — Release Notes

**MerQur — Integrated Academic Data Analysis & Reporting Platform**

> Turkish original: [CHANGELOG.md](CHANGELOG.md)

---

## [3.2.0] — December 2026 · **Bergama**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and finally their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 3.2.0 adds twelve new analyses, the Tietjen-Moore outlier test and new options to many analyses; the number of analyses becomes 196. Result objects and tables now store the computed value at full precision. Errors and decision defects in edge cases were fixed, and some definitions were aligned with those of common reference software. Values that cannot be computed in edge cases and in unidentified models are now shown as "—" with an explicit warning. Cases where results change are listed below.

### Analyses whose results change

Except for the cases below, results are identical to 3.1.0. New options (off by default) are not listed in the table.

#### Model estimation

| Analysis | When the result changes | 3.1.0 → 3.2.0 | Rationale |
|---|---|---|---|
| SEM and path analysis: residual covariance between indicators | Models in which an indicator of a latent variable is also the outcome of a regression (including first-order factors in a second-order structure) | The covariance was added automatically → it is not added; df, chi-square, fit measures and estimates change (df 15 → 21 in the growth model with a time-varying covariate). A wanted covariance is written as "y1 ~~ y2" | Default model definition of reference software |
| SEM and path analysis: outcome variables | Models that have both latent and observed outcome variables | Their residual covariances are freed (e.g. f1 ~~ y); df, chi-square and estimates change | Same rationale |
| SEM and path analysis: exogenous observed variable | Models in which the user writes a "~~" or "~ 1" line for an exogenous observed variable (including MLM, GLS and WLS path tables) | "Model is not identified" error in some models, variable held fixed in others → moments are estimated and a warning note is written; covariances not written are taken as 0; df and fit measures change | A written parameter enters the model |
| SEM syntax | Models in which the same parameter is written twice (NA*x1 + a*x1) | The second entry was ignored → the modifiers are merged | All written constraints are applied |
| Latent class analysis | Data with a flat or multimodal likelihood surface | More random starts and strict accelerated EM: log-likelihood (higher or equal), class proportions, entropy, standard errors, tests and replication counts can change | Avoids local solutions |
| Robust regression (M estimator) | All data (last digits) | Strict coefficient-based convergence (relative 1e-10); the iteration count increases | Convergence is checked on the coefficients |
| SEM bootstrap | Models with bootstrap samples that do not converge | These samples are removed from the standard error and confidence interval computation and their number is written (example: SE 31.97 → 0.362) | Only converged samples are used |
| Overdispersion scale, Pearson (binary, ordinal, multinomial logistic) | Data with repeated covariate patterns when the scale is set to Pearson | Observation level → aggregated by pattern; φ, standard error, z, p and confidence interval change | Grouped-data definition |
| Overdispersion scale, deviance (same models) | Repeated patterns when the scale is set to deviance (no scale is applied in a saturated model) | Observation level → aggregated by pattern (D = 2ΣO·ln(O/E), df = G(J−1) − k); φ, standard error, z, p and confidence interval change | Consistency with the Pearson scale |
| Probit (natural response, individual data) | Scale set to Pearson or deviance | Observation level → covariate pattern (df = patterns − parameters); φ, standard error, z, p and ED/LD limits change. No scale is applied with a continuous covariate | Same result as the events/trials form |
| Regularized logistic regression | Target labeled Yes/No | The event is "Yes" by the common rule; coefficient signs flip | A single event rule in all analyses |
| UCM (structural time series) | Row with a missing explanatory variable inside the time range | The row was dropped and the series joined → a missing observation that keeps its time position | The time axis is preserved |
| ARIMAX | Regressor that remains zero, constant or collinear after differencing | The regressor is dropped with a warning | An unidentified coefficient is not estimated |
| Exponential smoothing | "Conditional SSE start" option; default seasonal period | Initial level and trend were re-estimated → simple start (l0 = y1, b0 = y2 − y1); the default period is determined from the date frequency | Definition of the option and frequency of the data |
| SEM and CFA: unidentified model | Models whose parameters are not identified | Standard error, z, p and confidence interval "—" with a warning; no fit assessment, APA summary or modification indices are given (estimates remain for diagnostic purposes) | No inference is possible in an unidentified model |
| SEM and CFA: equality label on the first loading | A label that also covers the first loading, such as a*x1 + a*x2 | The label is applied (example: chi-square 0.619, df 2 → 5.952, df 3) | All written constraints are applied |
| SEM and CFA: modification indices | Models in which missing data are handled by full information maximum likelihood (FIML) | Modification indices are computed | Model diagnostics also with missing data |
| Generalized linear mixed model, variational Bayes | Repeated runs | The result could vary at the 1e-6 level → same result with a fixed seed | Reproducibility |
| Ordinal and binary logistic regression | Separation or quasi-separation; robust standard error under separation | Under separation, standard error, z, p, confidence interval, OR and pseudo R² are "—" with a warning (also with robust standard errors); in the binary model, output is now produced when quasi-separation and the omnibus test occur together (only the Type III table is skipped) | These values are undefined under separation |
| VAR, final prediction error (FPE) | Models with both constant and trend, or with no deterministic term | The term count in FPE was corrected | Deterministic terms are counted |
| Nested mixed model, mixed model, variance components | A single observation per cell; variance component on the boundary | In the REML table, a combined "R×F(P) + Error" component when cells hold one observation; for a boundary component, "—" and a suggestion of the likelihood-ratio test replace a meaninglessly large Wald confidence interval upper limit (example 1.8e35). Estimate, standard error and Z are unchanged | The two components cannot be identified separately; the Wald interval is invalid on the boundary |
| Competing risks | Breslow tie rule; censoring label; separation or few events | The log-likelihood of the null model is computed with the Breslow value; cause numbers do not depend on the censoring label; a separated cause-specific Cox is not reported (cumulative incidence is given), separated Fine-Gray coefficients are "—"; no model is reported with fewer than 10 events | The selected tie rule; a coefficient that cannot be estimated is not written |

#### Spatial, survival, test and scale analyses

| Analysis | When the result changes | 3.1.0 → 3.2.0 | Rationale |
|---|---|---|---|
| Spatial SAC | Models in which a spatial parameter is fixed at a nonzero value; last digits of estimates | The LR degrees of freedom are the number of free parameters and the comparison is made with a nested model; a small negative LR is written as 0 and noted. Estimates can differ at about the 1e-6 level (both versions are within 5e-6 of the reference computation) | Nested model definition |
| Moran's I | Permutation p value | The two-sided p is no longer 0: a p that was 0 becomes 2/(R+1); other p values are unchanged | Definition of the two-sided test |
| Cronbach's alpha and McDonald's omega | Scale containing a constant (zero-variance) item; saved score in data with missing responses | The constant item is removed from alpha; raw alpha, confidence interval and "alpha if item deleted" change; omega is computed from the items that vary. The saved mean score is taken from the answered items | Reference definition |
| Likert and automatic reverse coding | Data in which only a constant item lies outside the range of the other items | The direction decision and scale endpoints are taken from items with variance; reverse-coded values and the saved score can change (alpha is unchanged). If the embedded alpha cannot be computed, the analysis does not stop; alpha is written as undefined with a warning | A constant item carries no direction information |
| Youden index | Several thresholds giving an equal index | The threshold with the highest specificity is chosen and noted (same tolerance for TSS thresholds) | A floating-point difference does not decide the choice |
| Kaplan-Meier | α other than 0.05; data containing a small group | The decision is made with the selected α; N in the APA line includes small groups | The selected α and all observations |
| Trend in proportions and batch hypothesis | Choice of α; "Significant" mark in the batch test | The decision text follows the selected α; the "Significant" mark is given with the Bonferroni-adjusted p | The decision matches the printed correction |
| One proportion (binomial) test | Success field empty, data with two numeric codes | Smaller code → larger code is the success (2 in 1/2 data); k, p̂, p and confidence interval change. 0/1 data are the same; codes such as {3, 5} no longer raise an error. The success level is written in the output | Same rule as Cochran's Q |
| Cochran's Q | Data coded such as 1/2 in wide form | The larger code is the success; proportions become their complements; the success level is written | Same rule as long form |
| Clinical panels (Cochran-Armitage, PAF, additive interaction, calibration and decision curve) | Numeric codes stored as text ("2", "10") | The larger code is chosen by numeric order, not text order | Numeric order |
| Kappa measures | One rater, or all the data, using a single category | Cohen's κ = 0; z, p, confidence interval and decision undefined. Fleiss' κ, PABAK and Krippendorff's alpha undefined, with an explicit message; when p is undefined the decision line reads "no decision" | The variance is undefined |
| ICC | SEM value of the average-measures unit | SEM = √(MSE/k) | Mean-score scale |
| ANCOVA | Very small p with the Šidák correction | p is no longer rounded to 0 | Numerical precision |
| Normality | Data on a small scale | Skewness and kurtosis no longer come out as 0 in error | Scale-independent computation |
| Normality, by group | All groups normal, pooled data not normal | The overall decision is taken from the group tests ("NORMAL (in all groups)"); previously "NOT NORMAL" from the pooled data with a nonparametric recommendation. Statistic and p are the same | A test requested by group is carried out on the groups |
| Multiple-response crosstabs (categorical and MR × MR) | Empty cell in a binary set | An empty cell counts as "not selected" by default (cases were dropped before; 402 of 414 cases in the example data); chi-square and percentages change. Complete cases remain as an option | Same rule as multiple-response frequencies |
| Bayesian t-test, informed prior | ν = 0, negative or empty degrees of freedom | An input error is given (previously computed with a Normal(0,1) prior while "t(ν = 0)" was written) | The prior is undefined |
| Variable clustering | Data with equal merge distances | The requested number of clusters is given and it is written that the solution is not unique (previously K = 3 could be requested and 2 clusters listed) | The requested K |
| STL decomposition | Period 1; entered trend window; even seasonal window | Period 1 is now an error (previously silently 2); the entered trend window is used; with an even window the defaults follow the reference definition; components change | The entered setting is applied |
| PCA, parallel analysis | Analysis with the covariance matrix | Thresholds are on the covariance scale; the suggested number of components can change (5 → 1 in one example) | Threshold and eigenvalue on the same scale |
| KMO | Singular correlation matrix | KMO and Bartlett undefined | Undefined values are not made up |
| MANOVA | Exact linear dependence among dependent variables | Result with a warning → explicit error message | The test is not defined |
| Variance components (MINQUE) | Unidentified random factor (single level) | Stops with an explicit message | The component cannot be estimated |
| Acceptance sampling | MIL-STD plan and hypergeometric distribution | The table is now computed with the lot size | Finite lot definition |
| Reading numbers from text: cointegration with breaks, additional panel tests, finance analyses, forecast comparison, spillover (GFEVD), econometrics, clinical reporting, multilevel mediation, meta-analysis | Columns in which numbers are stored as text | Common rule: without evidence of a decimal comma "1,234" = 1234; "1.234,5" is read; "-", "." and "nd" count as missing. How the numbers were read is written in the output | A single reading rule in all analyses |
| Spatial error and lag models | Data where ρ or λ hits the −1 limit; spatial Durbin and lag impacts for n > 4000 | ρ and λ can go below −1 and a model stuck at the limit is re-estimated (example λ −1.00 → about −1.68); impacts include the θ term (exact trace moments) | Parameter space and impact definition |
| Geographically weighted regression (GWR, MGWR) | Undefined adjusted R² and AICc; singular local design with a manually given bandwidth | Undefined measures "—"; a singular local design with a manual bandwidth gives an explicit error | Undefined values are not made up |
| Effect size conversion (d → r) | Unequal group sizes | The entered n1 and n2 are used (example d = 0.65, 85/15: 0.3091 → 0.2283) | The conversion depends on the group ratio |
| Correlation, bootstrap | Runs in which the user enters a seed | The entered seed is used; the confidence interval can change | Reproducibility |
| Analysis of variance, t-test, Mann-Whitney, Kruskal-Wallis | Column containing a value that cannot be converted to a number | These values are dropped with a warning; n in the header is the number of rows analyzed | The reported n matches the computation |
| One-way analysis of variance | Last digits | F and p are computed from the mean squares in the table; the result does not depend on the number of processor threads | Reproducibility |
| Independent-samples t-test | A single observation in one of the groups | Cohen's d = 0.000 → computed with the spread of the other group (example 1.428); standard deviation and error of the single-observation group "—" | A single observation has no spread |
| Permutation test | "Median difference" option; constant dependent variable | The observed difference and bootstrap confidence interval are computed from medians; an undefined t is written "t = —" | The selected statistic is reported |
| Repeated measures analysis of variance | Greenhouse-Geisser correction | The degrees of freedom in the top line are also the corrected value (example 3.0 → 1.55) | Same df as the applied correction |
| Breslow-Day test | Data with a common OR close to 1 | Numerically stable computation (example 86.60 → 11.19; 28.05 unchanged) | Numerical precision |
| Runs test | "Exact p" option | The decision is made with the exact p value | The selected method |
| Outliers by modified z | MAD = 0 | Scores "—" | The score is undefined when the scale is zero |
| t-SNE | Large data, same seed | The same seed gives the same result | Reproducibility |

#### Edge cases and unidentified models

| Analysis | When the result changes | 3.1.0 → 3.2.0 | Rationale |
|---|---|---|---|
| Robust regression (MM, S, LTS and Huber) | Exact fit in more than half of the observations | Exact fit is reported; standard error, t, p, confidence interval and Wald "—". With an exact fit under the Huber proposal 2 scale, coefficients and a note are given | The residual scale is zero |
| Latent class analysis: unidentified model | Models whose number of parameters exceeds the information in the data | Standard error, VLMR, aLMR and BLRT "—", no APA decision; G² and X² "—" if the degrees of freedom are negative | There is no test in an unidentified model |
| Generalized additive model (GAM) | Data in which the smoother collapses to a straight line | The comparison test is "—" | The two models are identical |
| Bayesian analysis of variance | Design with empty cells | The interaction model and its Bayes factor are not given | The interaction cannot be identified |
| Rosner ESD and Grubbs | Constant column | Number of outliers 0 → "—" | The test is undefined |
| Levene's test | Constant values in all groups | W and p "—" (previously W = 6.9e30 and "violated") | The test is undefined |
| Bland-Altman, multiple imputation, response surface, variance components, logistic regression, investment performance | Exact fit, constant response, complete separation, numerical overflow | "—" or an explicit message instead of a meaninglessly large statistic (e.g. t = −4.8e15) | The statistic is undefined |
| Bayesian correlation | Perfect relationship (r = ±1) | The directional Bayes factor is written as ∞ or 0 | Limit value |
| Linear regression | Constant outcome variable | t, p and stars "—"; residual tests are not given | The model is undefined |
| Conditional logistic regression | Exactly linearly dependent predictors | An explicit error is given | Coefficients cannot be identified |
| ROC analysis | Data left with a single class after missing rows are removed | A translated error is given | The curve is undefined |
| Path analysis | Exactly linearly dependent observed variables | An explicit error is given (previously SE 0, very large z and a star) | The covariance matrix is singular |
| Constant outcome variable (additional panel tests, Bayesian mediation, propensity score) | The outcome variable is constant | Explicit error, or SE, t, p and CI "—" (previously z = 10.34, t = −inf or spurious evidence of mediation) | The model is undefined |
| Competing risks | Constant covariate | The variable is removed with a note (previously SE ≈ 3e14) | The coefficient cannot be identified |
| MCD (robust covariance) | All data; single-variable data | The extra (h−1)/h multiplier in the raw covariance was removed; with a single variable a result is given instead of an error | Reference definition |
| Johansen cointegration | Exactly linearly dependent series | A singular matrix error is given | The test is not defined |
| Heckman selection model and difference-in-differences | Complete separation in the selection equation; large-scale collinear covariate | The model is rejected and a message is written | Coefficients cannot be identified |
| Turnbull survival estimate | Last interval | The last survival value is written as 0 | Definition of the estimator |
| Survey multinomial logistic and crosstab | Singular (contrast) covariance | Wald and adjusted Wald F and p are "—" with a note (previously values such as F = 8.6e12) | The test is undefined with a singular covariance |
| Robust regression, CFA and measurement invariance score test | Significance level other than 0.05 | Significance stars follow the selected level | The selected α |

#### Classification, quality, panel and survey analyses

| Analysis | When the result changes | 3.1.0 → 3.2.0 | Rationale |
|---|---|---|---|
| Machine learning classification | Probability threshold other than 0.5 | The threshold is also applied to saved predictions and training results (cross-validation and permutation use 0.5, with a note); the settings line writes the tuned or early-stopped model, and n in the header is the number of rows used | The reported model and threshold are the same |
| Machine learning: grouped split | A fold (cluster) column is selected | The training/test split does not divide clusters; the test fraction is a fraction of clusters. Test measures and the number of cross-validation folds can change (example 6 → 4) | The same cluster does not fall on both sides |
| Multiple imputation | Models containing a passive (derived) column | The passive column is updated after its components; df, R² and D1 are computed with the fitted rows; a passive term that duplicates the interaction does not enter the model | Consistency between imputation and analysis |
| Process capability | One-sided specification limit | Exact confidence intervals are given for CPL, CPU, PPL and PPU (instead of "-"; example PPU 0.5000, n = 30: [0.3229; 0.6729]) | The interval can be computed |
| Measurement system analysis (Gage R&R) | Identical readings | The number of distinct categories is written as +∞ (previously 4e14) | Within-part variation is zero |
| Pareto analysis | Categories with equal counts | Turkish alphabetical order; the tied categories entering the 80% list can change | A definite ordering rule |
| Taguchi analysis | Exactly fitting data, factor with no effect | "—" and a warning instead of spurious F and p | The error variance is zero |
| EWMA control chart | Unequal subgroup sizes | Exact recursive variance; control limits change | Subgroup sizes are taken into account |
| Population attributable fraction (PAF) | Unidentified adjustment; divergence of the exposure coefficient; zero cell in case-control | Adjusted PAF, OR and confidence interval "-"; if only the exposure coefficient diverges and PAF has a finite limit, the point estimate and bootstrap interval remain while OR and the delta interval are removed; with a zero cell the Levin and Miettinen values are equal | The quantity that can be identified is reported |
| Landmark survival | Numeric covariate stored as text with commas | Enters the model as a number (same rule as PAF) | A single covariate rule |
| Driscoll-Kraay standard errors | Unbalanced panel with time labels that cannot be parsed | Periods are aligned by label (example SE 0.1627 → 0.1690) | The same period is matched by the same label |
| Oaxaca-Blinder decomposition | Near collinearity among the explanatory variables | Group means and the SE of the difference are computed independently of collinearity; if the condition number of the (centered) design used for the SEs exceeds 1e7, the component SEs are "—" with a note. Shifted explanatory variables such as year therefore do not give "—" | Numerical precision |
| Fama-MacBeth | Rolling or expanding beta, excluded asset | Excluded assets are also removed from the second stage | Both stages use the same assets |
| Weighted crosstab and multiple-response chart | Weighted data; deleted multiple-response column | The weighted N is the same everywhere (example 31.4); n in the legend is the percentage base and the deleted column leaves the set | A single definition of N |
| Weighted frequencies | Columns named such as x, y, est, se | Labels and the design effect are written correctly | Column names do not affect the result |
| Anomaly detection | Filtered view | The row number is the row in the filtered view | Matches the displayed row |
| Seasonal Mann-Kendall | Dated series with missing periods | The season is taken from the calendar date; a missing-period warning is given | A missing period does not shift the seasons |
| Multifactor repeated measures and mixed ANOVA, Mauchly test | Within-subject factor with four or more levels | p uses the second-order approximation (same as the single-factor path); example 0.890507 → 0.890515. Unchanged with three levels | Same as the common definition |
| Linear regression | General weight in the Data tab and a weight in the form selected together | The form weight takes priority; the general weight is not applied in that analysis and this is noted in the header (previously both weights were applied) | Same form-priority rule as in other analyses |
| Oaxaca-Blinder decomposition | Group and category labels with mixed case or Turkish letters | The A/B group and base level are chosen in alphabetical order independent of case and accents; the base levels of categorical variables are written in the output | The level order is the same as the factor order in common statistical software |
| Network meta-analysis, multivariate meta-analysis and meta-regression | Labels containing digits or accents | The default reference level is the first level in locale alphabetical order; digits are sorted as characters (T10 comes before T2) | The reference level matches common practice |
| Item response theory, DIF | Group labels with mixed case or Turkish letters | Reference and focal groups are chosen by the same alphabetical rule | Same rule |
| Propensity score balance | Numeric covariate taking two distinct values (e.g. 1/2) | Treated as a binary variable, the larger value being 1; the difference is given on the proportion scale and the term name writes the value (female_2). Example: ATT nearest neighbor largest adjusted absolute SMD 0.084 → 0.037. The result is the same with 0/1 coded data | The correct balance measure for a binary variable |
| Item response theory, RMSEA confidence interval | All models | Limits are computed with N·df (the point estimate is unchanged); the difference is in the fifth decimal (0.029079 → 0.029054) | Matches the common definition |

#### Full precision

Result objects and tables now store the full computed value, not the value rounded to four decimals. Rounding applies to the display only; full-precision export and comparisons use the unrounded value. Because intermediate computations use full values, the last digit or the display changes in the outputs below.

| Analysis | 3.1.0 → 3.2.0 |
|---|---|
| ANCOVA partial F | 124.809 → 124.810 |
| Bootstrap confidence interval (interval width of the coefficient of variation) | 0.1467 → 0.1468 |
| Confirmatory factor analysis, MLM scaled value | 0.9422235294117648 → 0.9422228893110478 |
| Cochran's Q | Exact p 0.000000 → 6.83e-12; Monte Carlo p 0.0001 → <0.0001 (decision from the full value) |
| Permutation test | p 0.0001 → <0.0001 (decision from the full value) |
| Crosstab column percentage letter table | 12.8% → 12.7% |
| Decision tree, gradient boosting, naive Bayes, random forest, MLP | 5-fold cross-validation mean or SD, ±0.0001 in the last digit |
| Mixed model Wald confidence interval lower limit | −1.603 → −1.602 |
| PCA (covariance matrix, non-default option) | 34.9412 → 34.9413 |
| ICC, zero-error boundary | The stored result is exactly 1 |

In clustered survey designs, the standard error, confidence interval and CV of means, totals and frequencies are now computed with a fixed summation order; the last digit does not change from run to run.

### New analyses

- **Regression:** Exact Logistic Regression, Truncated Regression, zero-truncated Poisson and negative binomial regression (Zero-Truncated Count Regression), Interval Regression.
- **Time series:** structural VAR (A/B and long-run restrictions, impulse responses and variance decomposition), local projections (with state-dependent and instrumental-variable forms).
- **Survival:** penalized Cox regression (lasso, ridge, elastic net), person-period discrete-time survival.
- **Meta-analysis:** multivariate, three-level, network meta-analysis and exact-likelihood meta-analysis for binary outcomes.
- **Outliers:** the Tietjen-Moore test was added; a step table was added to the Rosner generalized ESD test.
- The new analyses come with example data, script (.mqs) support, a Help section and analysis advisor suggestions. There are 196 analyses in 22 categories.

### New options

All are off by default; existing results do not change.

- Regression and GLM: cluster-robust standard errors and Root MSE; robust covariance in multinomial logistic; case weights in gamma, inverse Gaussian and Tweedie GLM; separate zero-part predictors in zero-inflated and hurdle models; ridge and lasso without intercept; iid kernel standard error in quantile regression; n = p and n = p + 1 in nonlinear regression; Hosmer-Lemeshow external validation; rounded MAD constant (0.6745) and Huber scale constant in robust regression.
- Mixed models and GEE: fixed effects without intercept, level-2 and level-3 random slopes, diagonal heterogeneous residual variance; random slopes and crossed random effects in GLMM; ordinal and nominal responses and Fay-Graubard and Morel small-sample covariances in GEE.
- Survival: Cox case weights; frequency weights, non-integer weights (robust standard error) and entry time in Kaplan-Meier; strata, weights and unpenalized covariates in the new survival analyses.
- Time series: Yule-Walker AR, ARIMA without constant, maximum likelihood σ in intervals, theoretical ACF; fixed UCM variances; multiplicative errors and fixed initial states in exponential smoothing; VAR with quadratic trend; convolution and recursive filters in trend-cycle filters.
- Multivariate and scale: freely estimated labeled first loading, auxiliary variables and truncation of CFI/TLI at 1 in SEM and CFA; chi-square without Bartlett correction in exploratory factor analysis; observed-information and sandwich standard errors in latent class analysis; Pillai-Samson F approximation for Hotelling-Lawley in MANOVA; rotated sums of squares in PCA; number of quadrature points in IRT; grouped training/test split in MLP.
- Tests and descriptives: Pearson, Spearman and Kendall in a single run; exact and asymptotic p together in Mann-Whitney and Wilcoxon; Clopper-Pearson in the one proportion test; PPCC and adjusted Anderson-Darling in normality; range and confidence intervals of mean and variance in the multivariable summary.
- Experimental design and quality: center points, curvature test and reduced factorial model; canonical analysis in the design units of the data in response surface; handbook CPL/CPU confidence interval in process capability.
- Confidence level: selectable confidence level in GAM, spatial SAC and variance components (default 95%); RMSEA confidence level in exploratory factor analysis and item response theory (default 90%).
- Meta-analysis: proportion (PFT) and pre-post (SMCR, SMCC) effect sizes, Egger line and shaded region in the funnel plot.
- New outputs: the replication count and estimated remaining time are shown while the bootstrap likelihood-ratio test runs in latent class and latent profile analysis; the variance decomposition for all horizons was added to the text and table in structural VAR.

### Corrections, warnings and messages

- Cases that raised raw errors were fixed: attribute agreement analysis where one rater has no complete sample; Moran's I and SAC with an ID column and k-nearest-neighbor weights; choosing the same column for two roles (nonlinear regression, time-dependent Cox, interval censoring).
- In confirmatory factor analysis the Run button stayed disabled after example data was loaded; the button is now enabled according to the selected factors and the number of factors (at least 2 indicators per factor, 3 with a single factor).
- Ridge and lasso accept text labels in a binary target; an explicit message is written when the number of rows is insufficient.
- In mediation analyses the X and covariate lists also offer 0/1 columns.
- Time-dependent Cox reports dropped rows and first or last intervals; competing risks reports a skipped Fine-Gray model.
- The seasonal ARIMA boundary warning checks each factor separately; measures not computed for a series with internal gaps and the trend type not applied in the ETS automatic method are written; the GARCH summary reflects both residual tests together.
- In response surface the absence of a stationary point is stated; a very small BF is written in scientific notation in Bayesian correlation; in Bayesian analyses the number of predictors does not count the intercept; an undefined S value in additive interaction is shown as "-"; the sampling unit line is stated in unclustered survey regression.
- The ML/REML and degrees of freedom headings in the crossed mixed model, the sphericity warning when Greenhouse-Geisser is applied, the Wilcoxon Hodges-Lehmann label, the kNN, Tobit, spatial and interaction notes and Turkish suffixes were corrected.

Other corrections by analysis:

- **p display and export:** very small p values are written as "<0.0001" in tables and text, and "0.0" or "0.000" do not appear (including instrumental variable regression, multiple imputation, panel, parametric survival, path analysis, PLS-SEM, robust methods, SEM, spatial error and lag models). Small p values and decimal places are correct in HTML, Word and PDF export; CSV and Excel write full-precision values; "-0.0" is not written. The infinite threshold is stated in words in the ROC tie note.
- **Nonlinear regression:** no misplaced "not positive definite" or saddle point warning appears at a correct solution; estimates and standard errors are unchanged.
- **Linear regression:** the digit-loss warning appears only for data with real loss; the accurate-digits estimate measures each coefficient's error directly and also shows the loss when the response has a large constant offset; coefficients are unchanged.
- **Bayesian correlation:** the method text writes the κ value used.
- **Outliers and anomalies:** the ESD step table was added to the anomaly text; small-sample and "more than half are outliers" warnings are given for ESD.
- **Spatial analysis:** the Moran constant-series message writes the threshold correctly.
- **Tests:** Cochran's Q p labels, McNemar confidence interval note; columns in the one-sample t-test and variables that cannot be analyzed in the batch hypothesis are not silently dropped but listed.
- **Dimension reduction:** the noise share sentence in t-SNE and UMAP was corrected; the PCA singular matrix warning writes the actual smallest eigenvalue.
- **Ridge and lasso:** the header writes the α value selected by cross-validation.
- **Data loading:** codes that merge when converted to numbers, such as "310.20" and "310.2", are listed in the load report.

- **Boundary warnings:** in count regression and relative risk, a quasi-separation warning is given for a level with one observation or a single event (numbers unchanged); in regularized regression, warnings are given for unshuffled consecutive folds on ordered data and for k-fold cross-validation with an ordinal response.
- **Labels and notes:** the star level is correct in the top block of two-way analysis of variance; T⁺ is correct in the Wilcoxon split-z note; the probit classification header writes the selected cutoff; the parallelism headings are correct for ordinal links other than logit; p is "<0.0001" in interval-censored AFT; an integer date column is shown as values; the complex-survey Cox jackknife footnote, the anomaly help text and the note on the two season strength measures were corrected; a note was added in ICC for a level other than 95% or ρ0 > 0.
- **Inputs:** planned contrasts accept fractional coefficients (−1/3); the unused eps box is disabled in HDBSCAN; seed fields are enabled when the related option is turned on; the machine learning probability threshold hint lists all outputs to which the threshold is applied.
- **Text:** "p = <0.0001", "-0.0000", "nan" and list representations were removed from result text; a single-valued column is noted in the header.

- **Local projections and network meta-analysis:** the small-sample warning now looks at the residual degrees of freedom (observations minus coefficients); the zero-cell message also mentions the added 0.5 non-events.
- **Messages and examples:** in zero-truncated count regression the message for fractional values asks for a positive integer; the mediation analysis example data loads without a warning; example data with coordinates no longer asks for a coordinate system on loading.
- **Settings and warnings:** in about 25 forms, settings that have no effect in that case appear disabled; warnings are given for the number of rows dropped in multiple comparisons, empty cases in multiple-response tables and tied sort values in cumulative meta-analysis; text-level factors are analyzed in factorial design; counts are shown as integers; very small p in likelihood-ratio tests is written as "p < 1e-300"; Fama-MacBeth tables follow the asset table setting.

### Example data and help

- Example data files for the new analyses were added.
- Example settings: the likelihood-ratio test is on in the variance components example; correlation examples use the default confidence interval; survival examples load the level order and settings.
- Sections on the new analyses and options and descriptions of thirteen analyses that had no section before were added to the Help document; headings are the same as the menu names (Turkish, English, Spanish).

### Release gate

- Robustness round: about 59,000 runs on 196 analyses with the final code (more than 107,000 together with the previous round) (corrupt, missing and small data, option pairs, invariance checks); the number of raw errors fell from 5 to 0. Out-of-memory and estimation errors now give a translated warning; the MCAR note in multiple imputation writes the selected significance level.
- Full test suite: 1084 test files passed.
- Independent reader review: all outputs of the thirteen new analyses and of the analyses changed in this release were read line by line by a reviewer who had not written the code and were tested against reference computations; the defects found were fixed in this release.
- Expert question bank: all 222 records reported while certification questions were being prepared were retested; the 176 records that were real defects were fixed in this release.
- Comparison with international reference datasets: passing matches rose from 133 to 138 in the development set and from 38 to 39 in the held-out set; no match got worse.
- The NIST StRD verification protocol was rerun on the final code: no class got worse and no log relative error (LRE) dropped; the false saddle-point warning at correct nonlinear regression solutions is gone; the Wampler4 accurate-digits estimate gives the true value (8.30) and warns.
- Real-example application: all chapter examples of the Reference Book were rerun through the interface on the final code and the 178 independent reference-calculation scripts completed without failure; the book was updated to this release's output.

---

## [3.1.0] — December 2026 · **Data Selection and Accuracy Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and finally their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 3.1.0 collects the findings of the validation sweeps made after 3.0.0 in a single release: numbers that came out wrong or incomplete were corrected, edge cases now give explicit, translated warnings and messages, and convergence criteria were tightened. New in this release are case selection (filter), general data weighting and split-by-group; many analyses also gained small options. Cases where results change are listed in the table below.

### Analyses whose results change

Except for the cases below, results are identical to 3.0.0. New options (off by default) are not listed.

| Analysis | When the result changes | Before (3.0.0) → after (3.1.0) example | Rationale |
|---|---|---|---|
| Linear regression | Exact fit (residual variance ≈ 0) | t ≈ 1e15, p = 0, F ≈ 1e31 → t, p, F and F-p shown as "—" (undefined); coefficients and R² unchanged | With zero residuals the test statistic is undefined; definition used by common reference software |
| Trend and cointegration | Exactly fitting residual | ADF numerical noise → undefined | Same rationale |
| Descriptive statistics | Data with sd < 3e-6 | Skewness and kurtosis 0 → true G1 and G2 | Center and scale first; bias-adjusted definition used by reference software |
| Pearson correlation | Data shifted by 1e12 | Relative error of r ≈ 6e-7 → < 1e-9 | Two-pass computation that centers first |
| Response surface | Ill-conditioned raw design | SE(Intercept) 4.6e5, SE(b) nan and 192.7 → 1.570e6, 441.4, 626.0 | Covariance computed from the QR decomposition; matches a 60-digit reference computation |
| Two-way fixed-effects panel | Disconnected panel (two separate blocks, N = 24) | df = N − n_u − n_t + 1 − k → N − rank(FE) − k | Linear model df definition of reference software; unchanged for connected, balanced panels |
| Median and quantile regression | Non-unique optimal solution set | Slope depended on row order → independent of row order (example: 3.5, −0.667); check loss unchanged | The midpoint of the solution set is reported and noted |
| Regularized GLM | Text-labeled two-level target | Rows dropped or error → runs, event = second level | Level-order rule of reference software |
| Multiple-response crosstab (MR × categorical, MR × MR) | Binary set with missing cells | Missing counted as "not selected" (χ² 14.82) → complete cases by default (χ² 11.24); "count as zero" option | Multiple-response test of reference software; test base and n are printed |
| ANCOVA Type I | Model with covariates | Term order factor first → covariate first (example: F = 2.207, p = 0.1468) | The label says "covariate first"; sequential SS definition |
| Binary outcome (event code) | Numeric code {1, 3} or {1, 5} | Event = smaller code → larger code (with warning) | Generalization of the 0/1 logic; {0, 1}, {1, 2} and text labels unchanged |
| ROC and classification | n < 10 | Rejected → runs (with warning) | Lower limit is n ≥ 3 |
| LR+ and LR− | Single reference class | ∞ → undefined (NaN) | The ratio is undefined when specificity is undefined |
| Cochran Q | Monte Carlo or exact p selected | p_value was asymptotic → p of the selected method | Consistency with the selected method |
| Crosstab | Marginal total percentage | Sum of rounded cells → from raw counts | Computed from raw counts |
| Survey domain | Domain value "1" on a numeric column | Did not match ("1.0" worked) → matches | Value resolved by column type |
| Age standardization | Group with zero events | Rate ratio undefined → 0 (CI and p NaN, warning) | A rate ratio with a nonzero denominator is reported |
| Table 1 and minimization | Numeric-coded levels | Level order 1, 10, 2 → 1, 2, 10 | Natural level order |
| Descriptive and one-way ANOVA table sheet (export) | Full-precision export | Rounded text → full-precision value (0 ULP); screen unchanged | The table sheet carries the same values as the full-precision export |
| GAM | Default smoothing | Fixed λ = 0.6 (or GCV) → REML (sin(x) + noise, n = 150: λ 0.6 → 0.1651, edf 5.832 → 6.875) | Default of reference software; fixed λ remains selectable. The log λ range was widened from [−12, 20] to [−16, 24] |
| DBSCAN | eps ≤ 0.011 | Silently treated as "automatic" → separate automatic checkbox | A small eps belongs to the user |
| Poisson and negative binomial GLM, Varimax, Cox (Efron), probability models (probit, logit, tobit) | Convergence criterion | Relative change of about 1e-6 to 1e-7 (tolerance 1e-8 → 1e-12; Cox step 0.95 → 1.0) | Agreement with the strict criterion of reference software |
| SAC (spatial lag + error) | Near-exact fit | Rejected below 1e-12·TSS → 1e-20·TSS; returns a result | Gate relaxed |
| Global Moran's I | Near-constant series | Finite z and p from a rounding residual → undefined | Relative tolerance |
| Cox (frailty and marginal) | Single covariate that stays constant | Error → term set to NA, continues with a warning (if other covariates exist) | Reference software sets the term to NA and continues |
| Nested LMM | n < 30; multiple-comparison direction | Error → warning; pairwise difference direction alphabetical → natural order (same as EMM block) | Consistency |
| Multinomial logistic | Null-model log-likelihood is 0 | Pseudo-R² 0.0 → undefined | An undefined value is not printed as zero |
| Confirmatory factor analysis | n < 200 | Single start → multiple starts, best-likelihood solution | Avoids local solutions |
| PCA and Bartlett | Singular correlation matrix | Stopped with an error; spurious χ² = 31890.8 → eigenvalues + warning; Bartlett and KMO NaN | Undefined values are not made up |
| CART cross-validation | cp = 0 with NaN fold | "nan (±nan)" → mean of valid folds + warning; label prints the real fold design (5-fold × 10 repeats instead of "50-fold") | The label states the real design |
| Granger and Toda-Yamamoto | Missing value inside the series or months without rows | Error or collapsed lags → calendar-window result (example: N = 76, F = 16.3855, p = 1.41e-06); duplicate rows in a two-variable system are skipped | Missing-observation definition of reference software |
| ARIMA and ETS | Months without rows | AR(1) biased toward 0 on the compressed series → calendar grid (example: φ = 0.6861, logL = −150.4045) | A missing period counts as a missing observation |
| ARIMA (maximum likelihood) | Flat likelihood surface | Example: ma.L1 0.248643 → 0.248535 (reference 0.248557); shift of about 1e-4 | BFGS plus a tight final polish |
| Unit root (ADF) | Critical values | Asymptotic (−2.86 etc.) → finite-sample response surface (T = 100: −3.4975 / −2.8909 / −2.5824) | Finite-sample critical values |
| Time series ADF and Phillips-Perron | Default p-value | Asymptotic approximate surface → MacKinnon (1996) finite-sample distribution (constant, τ = −2.90, T = 24: p 0.0453 → 0.0601) | The p-value gives the same decision as the printed finite-sample critical values; the type I error in small samples comes down to the nominal level |
| Spillover (GFEVD) | Bootstrap confidence interval | Raw percentile → bias-corrected percentile (point estimate stays inside the interval) | Method note in the output |
| Risk, performance and portfolio | Total loss (R = −1) | Rejected → accepted (only R < −1 is rejected) | A −100% return is valid |
| ACF | n = 3 | Rejected → r(1) = −0.5, r(2) = 0 (CI and Ljung-Box off) | Point estimates for 2 ≤ n < 10 |
| Weibull reliability | 2 failures | "At least 3 failures" error → estimate (μ = 5.37554187, σ = 1.18652658) | Reference software estimates with 2 failures |
| Data loading (csv) | First 50 KB pure ASCII then UTF-8 bytes; pure ASCII file | Error or numeric column read as text (detected as "utf-7") → read correctly | UTF-8 and ASCII are tried on the whole file first |
| Script replay | Table hash equal, text numbers different | "Same" → "different" | Table and text numbers are compared together |
| Numeric columns read from variable lists (unit root, Granger, GARCH, robust regression, inequality, trend, Oaxaca) | Text cells with thousands separators or comma decimals | Cells such as "3.601,31" were dropped → read as numbers (inequality example n 597 → 600, GARCH 367 → 400); the conversion is noted in the output | Shared number rule: decimal point, thousands comma |
| Data loading (csv, xlsx text cells) | Ambiguous cells such as "1,234" | Decimal 1.234 → thousands 1234; if the file has an explicit comma decimal ("0,5") the cell is read as a decimal; "1,234.5" is now a number | Same rule; a note is written to the load log |
| k-means (Gap statistic) | Choosing the number of clusters | Starts 10 → 25 | Lower chance of a local solution |
| Descriptive statistics | A single observation (e.g. after a filter) | Mean, median, minimum, maximum "—" → values are printed; SD, variance and confidence interval stay undefined | Location measures are defined for one observation |
| Goodness of fit | Fractional weights | N in the APA line and interpretation was truncated (41.804 → 41) → rounded (42) | Same display as the chi-square test of independence |
| Conditional logit example data | 9 example files | Complete separation (β, SE, p NaN) → no separation (e.g. duration_month β = −0.55) | The choice outcome of the example data was regenerated |
| Probit regression | Binary probit model (any data) | SE 0.852593, 0.081582, 0.161123 → 0.829913, 0.079498, 0.163220; z, p, confidence intervals, marginal-effect SEs and ED/LD limits follow; coefficients and log likelihood unchanged | Standard errors come from the expected (Fisher) information matrix, the reference definition for generalized linear models. Small differences are expected against software that uses the observed information |
| Linear regression | No-intercept model with a categorical predictor | The first factor's reference level was dropped (f[b] 1.4809, f[c] −0.9029, F(3, 87) = 1139.23) → all levels (f[a] 2.1843, f[b] 3.3151, f[c] 0.9728, F(4, 86) = 977.88) | Without an intercept the first factor is coded with all of its levels, as in the design matrix of reference software |
| Linear and logistic regression, gamma / inverse Gaussian / Tweedie GLM | Categorical interaction without its main effect (e.g. y ~ z + f:x with x absent; f:g) or a three-way "a*b*c" | f:x gave slopes for the non-reference levels only → one slope per level (R² 0.3750 → 0.6224, F(3, 86) = 17.20 → F(4, 85) = 35.03); "a*b*c" now also includes the two-way interactions | A factor is coded with all of its levels when the term left after removing it is not in the model, as in the design matrix of reference software |
| Linear and logistic regression (stepwise selection, blocks) | Forward, backward or stepwise selection in a model with interactions; in logistic regression, a design where an intermediate model or block leaves an interaction without its main effect | An interaction could be selected before its main effects, and a main effect could be removed while its interaction stayed in the model → the selection path and the final model may change; in logistic regression the intermediate step statistics and the block −2LL, χ² and df use each model's own coding | Candidates follow the marginality rule and each candidate model is refitted with its own design matrix, as in reference software |

### New features

- Measurement level (nominal, ordinal, scale) in the column header menu; the level order of ordinal text columns is used by the analyses that need ordered categories and is saved in the project.
- Numbers with a space as thousands separator (including non-breaking and narrow non-breaking spaces, "1 234,5") are read as numbers when the whole column is consistent.
- **Case selection (filter):** "Select Cases" on the Data tab: a condition written with the Compute Variable engine, a row range, or a seeded random sample (percent or n). Rows are not deleted; unselected rows appear dimmed in the table; rows whose condition is NA stay out. The active filter is shown in the status bar and at the top of every output, and works with the project file, scripts (.mqs) and undo. The Map tab applies the filter too. The general weight is applied in the map methods that have a defined weighted form; split by group is not applied to maps, and the results window says so.
- **General data weight:** A weight column is marked from the column header. Descriptive statistics, frequencies, crosstabs and chi-square, t-tests, one-way and two-way ANOVA, correlation, linear regression, logistic, probit, count (Poisson and negative binomial), ordinal and multinomial logistic regression, and Cronbach's alpha are supported; the result equals repeating each row as many times as its weight. Rows with a missing, negative or zero weight are removed and their number is printed; an analysis that does not support weights stops with an explicit message. Integer weights are handled in all of these analyses. Fractional weights are handled in descriptive statistics, t-tests, one-way and two-way ANOVA, Pearson correlation, Cronbach's alpha, linear regression, the logistic, probit, count, ordinal and multinomial models, crosstab, chi-square and goodness of fit, with a warning in the output; Spearman and Kendall give a reasoned message for fractional weights. With integer weights the whole output, including post hoc tests, plots, bootstrap, skewness and kurtosis, is the same as for the replicated data (the bootstrap samples from the data expanded by the weights). With fractional weights post hoc comparisons come from the weighted linear model (Tukey HSD, Bonferroni, Šidák, Scheffé, LSD; Dunnett in the one-way analysis); Games-Howell, Tamhane T2, Dunnett T3, Duncan, SNK, REGWQ, GT2 and Gabriel have no weighted form and give a reasoned message. Plots are weighted (a Q-Q plot is not drawn because it is undefined for weighted observations; the two-way ANOVA residual Q-Q plot uses √w·residual). Skewness and kurtosis come from weighted moments with the sum of weights as the sample size. The bootstrap resamples rows with probability proportional to the weight, as many times as there are rows; the same seed gives the same result and a percentile interval is given (no BCa). With fractional weights effect sizes, contrasts and estimated marginal means come from the weighted linear model; t-tests (equal and unequal variances, one-sided, equivalence, bootstrap) use weighted means and variances; percentiles come from the cumulative weights and robust measures (MAD, IQR, Huber M) from weighted quantiles and iterative reweighting; the multi-variable summary reports the same columns with weights. With automatic variance selection the independent-samples t-test uses the Welch test. The following are not computed, with the reason stated, because they have no defined weighted form: normality and homogeneity-of-variance tests, Welch and Brown-Forsythe ANOVA, the Welch contrast, trimmed and Winsorized means, Friedman χ² and Cochran Q. On maps, density (KDE), hexagon counts, DBSCAN and hot spot analysis with hexagon aggregation apply the general weight; Moran's I and Gi* on point values, kriging and point pattern analysis do not apply it and state the reason. With fractional weights cross-validation bandwidth selection, HDBSCAN and OPTICS give a reasoned message. In the logistic, probit, count, ordinal and multinomial models, fractional weights are prior weights of the likelihood: the log-likelihood is Σw·ℓ, standard errors are model based, and BIC and degrees of freedom use the number of rows; probit standard errors come from the expected information, and AIC for the logistic model uses the weighted log-likelihood. A warning is written when the weighted numbers of successes are not integers. The Hosmer-Lemeshow and Vuong tests are not computed, with the reason stated. Linear regression with weight estimation or without an intercept can be combined with variable selection, blocks, all-subsets, zero-order, partial and part correlations and influence diagnostics; with weight estimation the power is estimated once with all candidate predictors.
- **Split by group:** The analysis is run separately for each level of the chosen column; the order is filter, split, weight. Empty groups are skipped and reported; the card title shows the group.
- **Missing-value codes:** User-defined missing-value codes (99, −9) from the column context menu; coded cells are shown in orange.
- **Coordinates and map data:** Projected coordinates are detected and EPSG candidates are offered; a column can be marked as latitude, longitude, X or Y; GeoPackage and GeoJSON open as tables (a layer is chosen if there are several; centroid is optional).
- **Word output:** A result card can be saved as .docx.
- **Compute Variable:** mod, %, %%, sin, cos, tan (radians) and column statistics (col_mean, col_sd, col_min, col_max).
- **Level pickers:** event, reference-level and order fields are chosen from the levels in the column instead of free text.
- **Imputed-value flag:** imputation can add an optional `<name>_imputed` column showing which cells were imputed.
- **New check warnings:** The Chow break test warns when residuals show significant first-order autocorrelation (Breusch-Godfrey). Confirmatory factor analysis warns when extra starting values (n ≤ 50 or an improper solution) reach a lower minimum of the fit function. Metric multidimensional scaling is checked against 10 random starts and warns when a lower Stress-1 exists. k-means results note that z-standardization gives every variable equal weight. Default results do not change.
- **Other new options:** convergence tolerance in exploratory factor analysis; tolerance, maximum evaluations, method, multiple starts and seed in nonlinear regression; centering and scaling of polynomial terms in linear regression (off by default); fixed parameters in GARCH and ARIMA; conditional-SSE start in ETS.

### Wrong-number corrections

- Conditional process with two moderators: in the difference between conditional indirect effects, the other moderator was silently set to 0 when Z1; Z2 were not given; it is now held at its mean and printed together with the values compared.
- User findings: in linear regression with a constant target, AIC, BIC and AICc show "—" (not rounding-noise values); in logistic regression with complete separation or no convergence, McFadden R², LR χ², p, AIC and BIC are undefined in the summary header; in a no-intercept model R² is labeled "uncentered" in the APA line, credentials and header, with a warning; z-score, min-max, robust scaling, Box-Cox and Yeo-Johnson on a column with zero spread give a translated warning instead of an empty column; when a script step fails because its data is not linked to a file, the reason goes to the log and saving warns; with 0% data loss the dialog is titled "Small Sample Warning".
- Descriptive skewness and kurtosis, the Pearson matrix, response-surface SE, two-way panel df, ANCOVA Type I order, the multiple-response crosstab base, and undefined t, p, F in exactly fitting regression (cases in the table).
- Confusion-matrix and mediation results are stored at full precision; descriptive Min and Max are printed with at least 4 decimals; the ANOVA residual SD is available in the result object.
- For binary outcomes with codes {1, 3} and {1, 5} the event is the larger code.
- The crosstab marginal percentage, the Cochran Q p value and survey domain matching were corrected.
- A continuity-corrected Wilson confidence interval option was added to the confusion matrix; the rate ratio is reported when one group has zero events.
- Empty calendar months are handled consistently in Granger, Toda-Yamamoto, ARIMA, ETS, VAR and cointegration.
- In the nested LMM the direction of pairwise differences matches the EMM block; the GFEVD interval contains the point estimate.

### Warnings and messages

- Infinite values in the data (±inf, e.g. the logarithm of zero) are now treated as missing in analyses, and the result text states how many there are in which column. Descriptive statistics raised an error on such a column.
- When a p value or confidence interval cannot be computed (NaN), decision lines no longer say "not significant", "H0 not rejected" or "assumption met"; they show "—" or "no decision" (mediation, meta-analysis, survival, mixed models, causality, panel unit root, time series, assumption lines, GWR and others).
- In linear regression a special warning appears when the column dropped by the QR tolerance is near the limit (residual ratio between 1e-10 and the tolerance); a digit-loss warning appears when the estimated number of reliable digits falls below 8.5; the condition number of the raw design is also printed.
- In nonlinear regression a warning appears when the Hessian is not positive definite after convergence.
- Warnings are given for MANOVA when the error SSCP rank is below the number of dependent variables, for split-plot designs when a variance component is on the boundary, for probit with zero controls, for KNN with a class whose F1 is undefined, for constant covariates in multinomial logistic and Cox models, for invalid bootstrap samples in mediation, and for competing bands with an AICc difference below 2 in GWR.
- Paired t, Friedman and Wilcoxon signed-rank report the number of subjects dropped because of missing values; an explicit warning for zero-variance covariates in relative risk; an expected-count < 5 warning for Hosmer-Lemeshow.
- Unsourced thresholds (Oaxaca delta, Cornish-Fisher lower limit) are unchanged; a translated warning was added.
- With 2 failures, Weibull intervals can be very wide; Rasch CML options that do not apply (person estimates) and the method name in Bayes output are now stated explicitly.
- Edge-case rejections (relative risk, Moran) are translated and explanatory.

### Convergence and precision

- Criteria were tightened for Poisson and negative binomial GLM (tolerance 1e-12), Varimax (1e-12), Cox Efron (step 1.0), Gamma/inverse Gaussian/Tweedie (epsilon field), tobit (analytic-gradient polish) and probit/logit (Newton 1e-12).
- Final polish for ARIMA and for metric MDS coordinates; the Lasso coefficient path uses the common tolerance (1e-12).
- Optional multiple starts in nonlinear regression (catches poor local solutions).
- The GAM log λ range was widened.

### New options

- Regression: panel diagnostic tests (Durbin-Watson, Breusch-Pagan, Pesaran LM and scaled LM); IV: Anderson-Rubin and effective F; panel extras: t(G−1) cluster p value.
- Time series: strict time mode, ETS conditional SSE, Sortino MAR denominator, VaR/ES backtests, CUSUM reset after alarm.
- Factor and scale: CFA likelihood with n−1 denominator, Cronbach scale-range field, parallel-analysis B and seed, external partition column in cluster validity, Davies-Bouldin and Dunn indices, KNN tie-break option.
- Rates and ratios: exact conditional rate-ratio comparison, crude rate table with exact conditional IRR; HC0-HC3 and Type III Wald in relative risk.
- Models: GAM negative binomial family, a third grouping factor in LMM, df method (Satterthwaite, Kenward-Roger) and REML/ML in crossed LMM, second weight matrix and fixed ρ/λ in SAC, group CIF confidence interval in competing risks, dropping invalid sets in conditional logit.
- Data and quality: counting missing as a category in Table 1, per-variable "do not impute" and an OR/IRR column in multiple imputation, Cpm form, Weibull event-code selector, attribute agreement for unbalanced designs, "complete parts only" in Gage R&R.
- Path analysis: parameters defined with `:=` and labels (delta-method SE); multiple X in mediation (checkbox selector); PSM matching order and seed; B and seed in bootstrap regression.
- Gage R&R: option to estimate the variance components from all the data by REML (restricted maximum likelihood) for unbalanced crossed designs.

### Interface and text

- Variable lists now open empty (item lists such as Cronbach, Likert, IRT, ICC, Cochran Q, content validity, CFA and EFA stay selected).
- Category icons are distinct (e.g. Multiple Responses, Economics).
- The μ box in the one-sample t-test has a wider range; seed boxes go up to 2^31−1; the confidence-level box has 2 decimals.
- In regression the label reads "Breusch-Pagan (robust version)"; column headers in ZPP and mediation tables no longer run together; MS and F are separated in the ANOVA summary; labels are not truncated.
- KMO interpretation ranges follow a single definition; an APA line in SVM output; "dendrogram" spelling; the multiplier in age standardization is written 100,000 in every language.
- American spelling throughout the English text; script output file names depend on the language (`script_report.txt` and `results.json` in English and Spanish modes; old names are still read).
- A CFA factor-name field; the CV label states the real fold design.

### Example data and build

- Example data: complete separation in 9 conditional logit examples was removed; the "non-smoker" label and the missing #23 files were added to the English Medicine examples; the event-study example has 10 events on 10 distinct days; the unit-root example uses "constant and trend"; 19 example files that were missing from the catalog were restored.
- Version information in the Windows executable; the build fails when a critical package is missing; a smoke-test step for the packaged application in the release gate.
- The script replay signature checks table and text numbers together; scripts saved with older versions still load.
- The encoding-detector version was pinned.

---

## [3.0.0] — December 2026 · **Quality and Validation Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and finally their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 3.0.0 adds the "Quality and Industrial" category, two new spatial analyses and formula-based variable computation; all numbers are written with a decimal point in every language. Existing analyses were re-examined in an extensive validation series against common reference software and definitions in the literature, and the handling of undefined values, small samples and edge-case data was corrected. Results of some existing analyses may differ; details are below.

### New analyses and features

- **Quality and Industrial category (12 analyses):** Variables control charts (X̄-R, X̄-S, I-MR), attributes control charts (p, np, c, u), CUSUM and EWMA charts, process capability (Cp, Cpk, Pp, Ppk, Cpm), crossed Gage R&R, attribute agreement analysis, Pareto analysis, attributes acceptance sampling, Weibull reliability analysis, multi-vari chart, two-level factorial design (including fractional and Plackett-Burman) and Taguchi design (orthogonal arrays, signal-to-noise analysis).
- **Global Moran's I and SAC (spatial lag + error):** Spatial autocorrelation with I per variable, expected value, z and p (optional permutation p) and a Moran scatter plot; the SAC model with the same neighborhood and weight options.
- **Compute Variable:** Creates a new numeric column from a formula. The formula is stored with the data transformations; when a script (.mqs) is replayed it is recomputed with the same engine, and undo/redo keeps it in step.
- **Example data:** The button in the analysis title loads a ready-made example dataset for the selected analysis, organized by field of science. The catalog covers all 184 analyses; the "General" field contains the Reference Book examples, a separate submenu holds validation scenarios, and a custom example folder can be chosen.
- **Analysis count:** 184 analyses in 22 categories (14 new analyses).
- **One number format:** In result text, charts, tables, row counts and number boxes the decimal separator is a point in every language and the thousands separator is a comma (1,234.5). The position of the percent sign still follows the language (%33.3 / 33.3%). Data files with decimal commas are read as before.
- **Full-precision export:** Card saving and batch script outputs include a full-precision JSON and CSV record of the values, with the data checksum (SHA-256), n, confidence level, alternative and run id. Batch outputs carry the program version.
- **Decision and undefined value display:** Test results are separated into "rejected", "not rejected" and "undecidable"; x/0 is the limit ±∞, 0/0 is undefined, and no decision sentence is written for an undefined p.
- **Level order:** Categorical levels are ordered by the defined order, otherwise numeric/natural order, otherwise alphabetical, and the rule applied is printed. An optional "recognize ordinal words" setting (off by default) recognizes ordered word sequences (e.g. low-medium-high). A warning is given when a script step saved with an earlier version could be affected by an order difference.
- **New options:** MacKinnon (1996) p method for ADF and Phillips-Perron and the ADF effective sample; selection criterion (AICc, AIC, BIC) in automatic ARIMA; second variable set (WITH) and p-adjustment family in correlation; exact Spearman p (AS 89); QR rank tolerance in linear regression; observed-Hessian covariance in negative binomial GLM; Monte Carlo bandwidth design in GWR; ties option in non-metric MDS; reference level and L-matrix contrasts in Cox; residual sd, profile CI and model comparison in the linear mixed model; Tukey-Kramer in two-way and mixed ANOVA; unadjusted Dunn and letter display after Kruskal-Wallis; RMSE-based d for Tukey pairs; mean structure and modification indices in CFA; rate-unit option in age standardization and a "minlike" exact p for SMR.

### Analyses with changed results

Results are identical to 2.9.1 except in the cases below. New analyses are not listed.

| Analysis | When the result changes | Example, before (2.9.1) → after (3.0.0) |
|---|---|---|
| Exponential smoothing (ETS) | Missing value inside the series | The longest contiguous stretch was used (n = 53); now no row is dropped, the state advances by the one-step forecast, n = 83 (one of 84 observations missing) |
| Mann-Whitney U | Effect size r (rank-biserial) | The sign flips: r → −r (r = 2U₁/(n₁n₂) − 1; same direction as the Hodges-Lehmann shift and the effect-size module) |
| Wilcoxon signed rank | z with continuity correction on | z and p now come from the same statistic: \|z\| 7.8847 (uncorrected) → 7.8831 (corrected) |
| Multiple-response cross table | Two sets contain the same columns; p adjustment | 16 cells 0 and "all p ≥ 0.05" → real co-selection counts (diagonal 37, 39, 41, 32); a repeated pair is tested once, p adjustment only over tested cells |
| Partial correlation | A variable is a linear combination of the controls | r = nan, semi-partial r = 0.0000 → undefined (with the reason) |
| Two-way, mixed and repeated-measures ANOVA | Error variance exactly zero | F = 1e30-like floating-point noise, p < .0001 → F = ∞ or undefined, p undefined |
| Confusion matrix | LR+, LR− and DOR that are positive/0 | "—" → ∞ (only 0/0 stays undefined) |
| Investment performance | Constant benchmark return | Tracking error and information ratio undefined → computed |
| Portfolio optimization | An asset with constant returns | No summary → equal-weight portfolio summary |
| Value at risk and expected shortfall | 3 to 29 returns | Error (at least 30 returns) → result with a small-sample warning |
| Granger causality | Series takes 3 or fewer distinct values | "Constant series" error → computed (only a series with standard deviation 0 stops) |
| Time-dependent Cox | Fewer than 20 rows | Error → estimate |
| Confirmatory factor analysis, spatial SAR and SEM, regularized regression | n < 30 (CFA) or n < 20 (SAR/SEM, LASSO) | Error → estimate with a small-sample warning (explicit message in CFA when n ≤ number of indicators) |
| Meta-analysis | Data where Egger, Begg or trim-and-fill is undefined | The main model and meta-regression were blocked → main result is given, the undefined test is stated |
| Logistic and multinomial logistic | Exactly aliased predictor; separated or diverged fit | Error or classification output → aliased predictor dropped with a warning; no classification or fit output from a separated fit |
| Discriminant analysis (LDA, QDA) | Leave-one-out validation when the class order of the priors differs | Priors are matched by label; validation results can change |
| Hausman test (panel) | Covariance difference not positive definite | p is written with the reference definition (warning kept; the test does not enter the model recommendation) |
| Two-level comparisons such as Mann-Whitney, Fisher, CMH, logistic | Categorical level has no defined order and row order differs from alphabetical | Direction depended on row order → fixed direction by the level-order rule (shuffling rows no longer changes the result) |

### Corrections

- **Undefined and infinite values:** The undefined-value rule applies to skewness, kurtosis and permutation tests on constant data, designs with zero error variance, chi-square tests with all weights zero, uninformative exact tests (McNemar, Cochran Q) and tables with a zero total; floating-point noise is not treated as a result. No decision sentence is written for an undefined p.
- **Kendall tau:** The output states that the confidence interval uses the Fieller standard error and that the p value is exact for n < 50 without ties and otherwise uses the tie-corrected normal approximation.
- **Table header:** In Turkish result tables the standard error column is headed "SE" everywhere (a table symbol like z, p, OR); sentences keep "SH". English and Spanish tables are unchanged.
- **Result text and messages:** Undefined R² is written as "—"; the n on the result card is the analysed n; a reason and a translated message replace raw error text (NLS, short series, insufficient memory, singular design, single-class response, event column used in an interaction).
- **Panel:** In two-way fixed effects, a variable absorbed by the time effect is reported as collinear instead of "time-invariant"; tests are guarded scale-independently in zero-residual designs; an unavailable Hausman test is not counted as non-significant in the model recommendation.
- **Time series:** ETS model setup works on a series with interior missing values; constant or gapped series and degenerate ETS fits give explicit messages; likelihood and inference conditions for leading missing values in ARIMA were clarified; short series get an ACF note and a reasoned message.
- **Survival:** In competing risks the group CIF is written at the chosen times; the low-event warning no longer says "skipped" when the model was fitted; in Cox, a time or event column used in an interaction term gives a translated error; messages for undefined log-rank and RMST; an observed-time SD row for uncensored groups.
- **Survey analyses:** Integer-coded levels with missing values are written "0"/"1" in weighted frequency and subgroup count tables; the APA line for the total writes the confidence interval with thousands separators; a note on observations read and used.
- **Multiple comparison and effect size:** Test labels are no longer truncated; the panel's own note line no longer produces a false "line skipped" warning; Bland-Altman uses one constant-difference rule; Mann-Whitney and the effect-size module use the same sign rule.
- **Multiple-mediator path diagram:** Each mediator is drawn as its own box; a_i, b_i and the direct series paths are shown.
- **Response surface:** The coefficient table note matches the column header (SE); long interaction names no longer shift the columns.
- **Charts:** No KDE or normal curve on a constant series in the histogram; at most about 12 tick labels on Bayesian ANOVA axes; level numbers and factor names are written separately on the Taguchi main-effect plot.
- **GWR:** If parallel bandwidth selection fails for any reason it is retried in a single process; no failure without a message remains.
- **Batch selection:** The identifier column is not flagged.
- **Reliability and kappa:** ICC states the number of subjects dropped for a missing rating; a type mismatch between text "1" and number 1 labels gives a translated message.
- **Help and interface hints:** Decision states, the level-order rule, full-precision export and the script-order warning are described in the help; version wording was removed from hint texts; all new analyses come with names and texts in Turkish, English and Spanish.

---

## [2.9.1] — November 2026 · **Stable Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and finally their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 2.9.1 re-verifies the definitions and edge-case behavior of existing analyses against independent computations. Time column handling, edge and malformed data messages, and agreement with the definitions fixed in the literature have been corrected. Results of some existing analyses may differ; details are below.

### Analyses with changed results

Results are identical to 2.9.0 except in the cases below.

| Analysis | When the result changes | Example, before (2.9.0) → after (2.9.1) |
|---|---|---|
| Robust standard error regression | Time column is text or date and the alphabetical order is not chronological; Newey-West, Andrews, Driscoll-Kraay, clustered | Grunfeld firm 1, Newey-West lag 2, text "1".."20": (90.953; 0.023837; 0.056951) → (108.890; 0.027945; 0.048079) |
| Causality | Date column such as "January 2000" or "Q1-2000" and the file is unsorted; also the definition of the ADF maximum integration order (d_max) | Granger and Toda-Yamamoto p: (0.6707; 0.0058; 0.7204; 0.0038) → (0.0000; 0.5848; 0.0000; 0.2137). ADF t = -6.825 (full sample) → -6.394 (common reference definition); the 5% ADF decision can differ in 11-29 of 200 simulated series (d_max, Toda-Yamamoto, Hatemi-J) |
| Additional unit root tests | Zivot-Andrews, alpha 0.01 or 0.05, and the statistic rejects only at the 10% level | alpha 0.05: contradiction "-5.06 (critical -5.08, H0 rejected)" → not rejected |
| Cointegration with breaks, forecast comparison, spillover and GFEVD | Date in dd.mm.yyyy or dd/mm/yyyy format and rows unsorted | Correct order in 40 mixed arrangements: 24 → 40 (breaks), 25 → 40 (forecast), 15 → 40 (spillover) |
| Additional panel tests | Time column "t1", dd.mm.yyyy or month name; order alphabetical | "DD.MM.YYYY": LLC -23.229 → -2.660; Hadri 3.249 → 60.920; "Jan 2000": Hadri -1.566 → 60.920 (stationarity decision changes) |
| Trend and cycle filters | Rows not in time order; series level 1e9 or above, untransformed | HP cycle SD 45.17 → 1.5439; Hamilton (x 1e9) 1.0912 → 1.0000 |
| Investment performance, value at risk and expected shortfall, portfolio optimization | Date column selected and rows unsorted; short-selling global minimum variance portfolio; window larger than the number of observations | Risk normal VaR 99% 0.048334 → 0.029022; EWMA 0.063248 → 0.030893. Investment monthly maximum drawdown -0.7670 → -0.8291. Portfolio frontier table 1 point → 40 points |
| Fama-MacBeth | Asset that is constant or exactly spanned by the factors | GRS F 3.4e29, p 0 → F 1.1082, p 0.3007; CAPM+MKT F 1.1037 → 1.1219 |
| Cumulative meta-analysis | Hunter-Schmidt selected; tied ordering values with a label column | Hunter-Schmidt last step -0.71453 → -0.70454, τ² 0.31324 → 0.22836; tied years: first two steps 0.1000 and 0.3275 → 0.9000 and 0.5000 |
| Landmark survival, RMST difference | Covariate is a copy of the group variable or constant; event code in a decimal column | Landmark HR(B) 1.159 (p 0.3484) → not reported, singular design warning; RMST events 0/0 difference 0 → events 46/53, difference -3.055 |
| Instrumental variable regression | Clustered standard errors and an overidentified model | Hansen J 0.07196 (p 0.7885) → 0.07041 (p 0.7907); cluster SE p 5.17e-05 → 1.54e-03 |
| Population attributable fraction (PAF) | Covariate-adjusted PAF in cohort or cross-sectional design | birthwt 0.2485 → 0.1809 (independent GLM and gradient computation 0.1809087) |
| Additive interaction, PAF, Table 1, trend in proportions | Decimal covariate stored as text; text level order; cell without events on the RR scale | Table 1: level count error → continuous summary; trend "10 < 2" order → value order; RR cell without events: number → error |
| Regression (Durbin-Watson) | New "DW time column" selected | AR(1) mixed order: DW 1.70 → 0.589 |
| Oaxaca-Blinder | Nearly collinear regressor (noise 1e-6 or below) or a variable of very large or small scale | E\|a -0.0027777 → -0.0208396 (1e-8 noise); x1e12: "collinear" error → -0.0133087 |
| Inequality and poverty | Small sample with equal or decimal weights; seed 0 | x = 100..1000, weight 0.1: median 500 → 550; ARPR 0.2 → 0.3; seed 0: two runs differ → identical |
| Correlation | Spearman and Kendall confidence interval | Spearman r 0.5705: [0.3150; 0.7489] → [0.2921; 0.7598] |
| Count regression | Poisson overdispersion warning at the threshold | seed3: warning present → absent; seed4: absent → present (coefficients identical) |
| Calibration and decision curve | Predictions of exactly 0 or 1 | CITL -0.255 / slope 0.051 (meaningless) → 0/1 rows excluded from calibration intercept and slope; "-" if all are 0/1 |
| Chi-square independence | R×C table with Fisher selected for "exact/Monte Carlo p" | p = 22/10001 (Monte Carlo) → 0.002646 (exact) |
| GAM | New analysis from the panel, default smoothing | Fixed λ = 0.6 → automatic GCV/UBRE (edf 4.98 → 6.77; fixed λ was 6.4 AIC units worse) |
| Linear mixed model | Likelihood ratio test for dropping a slope | Conservative p only → additional "p (½χ²)" column (6.89e-15 → 3.78e-15) |

### Fixes

- **Time column:** Date, month name, quarter and dd.mm.yyyy formats are sorted chronologically. Dot-separated month-year labels in the "MM.YYYY" form cannot be told apart from decimal numbers, so they are not treated as numbers; the row order is kept and a note is added to the output (YYYY-MM or MM/YYYY is recommended). An ambiguous dd-mm order is read day-first. This handling is the same in every analysis that uses a time column.
- **Regression:** An optional time column was added for Durbin-Watson.
- **MDS:** The result text now notes the number of rows removed for missing values and the use of a loose stopping criterion when N > 300; the numbers are unchanged.
- **Discriminant analysis:** An option to shuffle the cross-validation folds and a note on the fold definition were added (default unchanged); an invalid fold count gives a clear error.
- **Complex survey regression and logistic regression:** With large-scale predictors the standard errors are scale-independent; undefined standard errors are written as "—"; a translated error message is given for zero weights and infinite values.
- **Peto odds ratio:** The message and APA sentence were corrected for a single study, no valid study and zero-variance studies; the numbers are unchanged.
- **Landmark survival:** A warning was added for separated or duplicated adjustment columns.
- **Cochran-Mantel-Haenszel:** An event level option was added for the common RR and RD; the result is unchanged when it is left empty.
- **Minimization:** A "balancing was not applied" warning is given when all factor weights are 0; the case in which the first arm is systematically favored on ties is stated in the warning. Allocations are unchanged.
- **Event study:** Warnings were added for returns on a percentage scale, for event dates that are not trading days (largest shift), and for missing trading days in the event window; the numbers are unchanged.
- **GARCH:** Notes on root cancellation and on the model were added.
- **Edge data messages:** For malformed input such as a constant dependent variable, a constant smoothed variable, invalid smoothing parameters, a constant Y and a single-level variable, a translated clear message or warning is given instead of a meaningless number (GAM, regression, Table 1, additive interaction, calibration and others).

---

## [2.9.0] — November 2026 · **Clinical and Epidemiological Reporting Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and finally their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 2.9.0 adds 10 analyses that journals often require in clinical research and epidemiology; the number of analyses rises from 160 to 170 and the number of categories from 20 to 21. Results of existing analyses do not change in this release.

New analyses (new "Clinical Reporting" category):
- **Table 1 (baseline characteristics):** variables summarised overall and by group, the appropriate comparison test (Welch t, Mann-Whitney, ANOVA, Kruskal-Wallis, chi-square, Fisher), the standardised difference (SMD) and missing-data counts.
- **Trend in proportions (Cochran-Armitage):** linear trend between an ordered factor and a binary outcome; exact (permutation) p and the odds ratio per score unit.
- **Additive interaction (RERI, AP, synergy index):** with delta and bootstrap intervals, on the logistic (OR) or modified Poisson (RR) scale.
- **Population attributable fraction (PAF):** Levin, cohort and case-control estimators; covariate-adjusted (Greenland-Drescher) PAF.
- **Landmark survival analysis:** the relation between a condition that arises during follow-up and subsequent survival without immortal time bias; several landmarks, log-rank and Cox.
- **RMST difference:** restricted mean survival time difference, ratio and time-lost ratio; no proportional hazards assumption required.
- **Peto odds ratio meta-analysis:** one-step pooling for rare events, heterogeneity and a forest plot.
- **Cumulative meta-analysis:** studies added in an order to show how the pooled effect evolves; fixed/random effects, τ² estimators, Knapp-Hartung, Mantel-Haenszel.
- **Calibration and decision curve analysis:** calibration intercept and slope, Brier, C statistic, Hosmer-Lemeshow, loess curve (ICI, E50, E90, Emax), net benefit and interventions avoided per 100 patients.
- **Minimization (Pocock-Simon):** adaptive treatment allocation that balances important factors; reproducible with a seed.

Common features:
- The confidence level (90%, 95%, 99%) is selectable in the new analyses; interval labels follow the selected level.
- Every analysis was verified against an independent computation (R and published data sets); details are in Reference Book Volume 10.
- The new analyses were stress-tested with extreme and corrupt data (small samples, empty cells, constant columns, single level); in every case a result or a clear warning is produced.

In the additional panel tests, the MacKinnon (1996) numerical distribution function is also available as an option for the p-values of the Maddala-Wu (Fisher-ADF) test ("Maddala-Wu p-value approximation" in the unit root section). The default remains the MacKinnon (1994) approximation, so existing results do not change. If 1996 is selected, p-values may differ slightly from the default; the approximation used and its source are stated in the output.

---

## [2.8.0] — 21 November 2026 · **Finance and Economics Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and finally their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su porvenir."
> — Mustafa Kemal Atatürk

MerQur 2.8.0 adds 15 new analyses for finance and economics; the number of analyses rises from 145 to 160 and the number of categories from 18 to 20. Results of existing analyses do not change in this release.

New analyses:
- **Time series and econometrics:** causality (Granger, Toda-Yamamoto, Hatemi-J), additional unit root tests (DF-GLS, ERS, Ng-Perron, Zivot-Andrews), cointegration with structural breaks, forecast comparison (Diebold-Mariano), spillover and GFEVD, additional panel tests, robust standard error regression, Oaxaca-Blinder decomposition, trend and cycle filters, inequality and poverty measures.
- **Finance:** event study, Fama-MacBeth, portfolio optimization, investment performance measures, value at risk and expected shortfall.
- **The GARCH family is extended:** IGARCH, APARCH, NAGARCH, GARCH-M; GED and skewed error distributions. Numbers for the existing options are unchanged.

Common improvements:
- In most of the new analyses the confidence level (90%, 95%, 99%) is selectable. Confidence interval labels, stars and decisions follow the selected level; at 95% the output is unchanged.
- Long computations (value at risk, causality, Oaxaca-Blinder, inequality, event study) run in the background; a progress window opens and can be cancelled.
- The new analyses were stress-tested with extreme and corrupt data (short series, empty cells, constant columns); in every case a result or a clear warning is produced.
- Where the literature gives different definitions of a detail, the default is the definition in the relevant paper or textbook; where no source settles it, the choice is left to the user and stated in the description.

---

## [2.7.0] — 15 November 2026 · **Validation and Consistency Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su futuro."
> — Mustafa Kemal Atatürk

MerQur 2.7.0 adds no new analyses; it is a validation and consistency release. For this release each of the 145 analyses was reviewed one by one against its source code. The formulas were compared with the definitions in the primary sources and with independent computations. The errors found were fixed. In addition, 51 decisions on definitions and consistency were made; where a definition was ambiguous or reference definitions disagreed, the original definition of the method was followed. Some of these decisions and fixes change numerical results; they are listed under a separate heading below. The other fixes mostly concern display, warnings and messages.

Common principles (all analyses):
- **Level order:** group and category levels follow a single rule. A level order defined in the Data tab comes first. Numeric labels and labels containing numbers use natural order ("week4" < "week12", "<55" < "55-70" < ">70"). Otherwise the order of first appearance in the data is used. Alphabetical order is never applied implicitly. The default reference level is the first level in this order. The order used is stated in the output. For ordinal responses, recognised ordered word sequences are also used (low < medium < high, Likert sequences and similar); if the order cannot be determined in any of these ways, the analysis is not run and the user is asked to define the order. Trend tests give a warning when the order does not come from the data.
- **Event category:** when no event category is selected for a binary outcome, every analysis applies the same rule. With 0/1 or 1/2 codes the larger value is the event. If only one of the two values is a recognised positive label (yes, present, positive, case, event, death and similar), that value is the event. Otherwise the second value in level order is taken as the event and a warning is shown. The event and reference categories are stated in the output.
- **Undefined results on degenerate data:** with zero variance, all values equal, a perfect relationship or a boundary estimate, no decision such as p = 1, "no difference", "assumption met" or "✅ Normal" is printed. The value is shown as undefined ("—") with a translated warning, or the analysis stops with a clear message.
- **Confidence level and α:** confidence-interval labels, significance stars, "significant / not significant" decisions and assumption warnings follow the confidence level and α selected in the form. Where a fixed threshold is used, the output states it. At the 95% level and α = 0.05 the output does not change.

Result-changing fixes:
- **Level order and event category.** The two principles above were applied to all analyses. For text-labelled categorical variables the following may change:
  - the order of post hoc pairs and the direction of the difference (magnitude, p and interval width are unchanged);
  - the default reference level, the sign of dummy coefficients and the intercept in regression, logistic, probit, count, survival, mixed, GEE, survey and mediation models (model fit, test statistics and predictions are unchanged);
  - the table order and OR direction in Fisher's exact test, CMH and the linear-by-linear test;
  - the class order and positive class in classification analyses;
  - the event category in relative risk, logistic regression and ROC.

  In mixed-design ANOVA, polynomial contrasts were previously applied in the wrong order for level names that contain numbers; this was fixed. McNemar's test now matches the levels of the two measurements by name rather than by position; differently coded columns (0/1 and No/Yes) are rejected with a clear message. In Naive Bayes, prior probabilities given by class name could previously go to the wrong class; they are now matched by class name. In Cochran's Q, Yes/No columns are coded with the event rule.
- **ANOVA, ANCOVA, MANOVA and post hoc tests:**
  - Tukey HSD differences, p-values and intervals are computed from full-precision values instead of a rounded intermediate table.
  - Very small adjusted p-values in post hoc methods and Dunnett's test are no longer stored as 0.
  - SNK and Duncan apply step-down closure: if a covering range is not significant, the narrower ranges within it are also not significant.
  - In ANCOVA Type I sums of squares the covariate enters first. Adjusted means are computed at the unrounded covariate mean.
  - In MANOVA the decision is based on the unrounded p-value. The Hotelling–Lawley F uses the McKeon (1974) approximation in all MANOVA paths and in canonical correlation.
  - Multi-location trial, GLM engine: a random location is tested against the Replicate(Location) mean square; on balanced data both engines give the same F.
- **Nonparametric tests and simulation p-values:**
  - Monte Carlo p-values are computed as (b + 1)/(B + 1), and p = 0 is never reported. The rule applies to the Kolmogorov–Smirnov parametric bootstrap, Mann–Whitney and Wilcoxon Monte Carlo, and the Buishand and SNHT tests.
  - A group level whose values are all missing is removed from Kruskal-Wallis, the independent t test and Mann–Whitney, and is named in the output.
  - In Mann–Whitney when all values are equal, and in Friedman when all conditions are equal within every subject, a clear message is given instead of p = 1 or an undefined χ².
  - In Wilcoxon, the two exact p-values of the zsplit method are now computed from the same ranks.
  - The p-values of Cohen's kappa and Cochran's Q are computed from the right tail.
  - The Anderson–Darling test is run for n ≥ 8.
  - In the binomial test, values with floating-point residue such as 0.9999999 are rounded to 1.
  - The bootstrap interval of the permutation test uses its own random number stream. With the same seed the limits differ from the previous version.
- **Effect sizes and bootstrap:**
  - In Glass's Δ the control group can be selected and is named; the denominator is the standard deviation of the control group.
  - d_av is computed as mean difference / √((s₁² + s₂²)/2) in all modules.
  - For 2×2 risk measures with 0/1-coded columns, the default exposed group and event are 1.
  - The z0 count of the BCa bootstrap interval is not affected by floating-point residue. Stratified bootstrap draws the strata in level order.
- **Descriptive statistics and preliminary tests:**
  - The "Percentile definition" option is also applied to Q1, Q3 and the IQR in the main table.
  - Multiple comparison correction reads labels containing colons and decimal-comma values correctly; unreadable lines are not dropped silently.
  - In Bland-Altman, the bias test is undefined when the variance of the differences is zero.
  - In the Bayesian t test, post hoc power uses the α corresponding to the confidence level in the form.
- **Contingency tables:**
  - With the G-test selected, the Monte Carlo p-value is computed from the G statistic.
  - In CMH, data whose strata have different level sets are not treated as 2×2×K.
  - In McNemar's test, the test is undefined when there are no discordant pairs.
  - In multiple-response panels, binary sets coded 1/2 no longer give all-zero frequencies silently; a clear warning is shown.
  - In backward elimination of log-linear models, tied candidates are chosen by a deterministic rule.
  - In relative risk (log-binomial), invalid standard errors and intervals are not shown when the estimate is on the boundary.
- **Correlation and regression:**
  - In correlation, pairs with fewer than 3 common observations have an undefined p-value and are excluded from p-value adjustment.
  - In Bayesian correlation, power is computed only for Pearson, with the α and hypothesis direction from the form.
  - In canonical correlation, the Wilks tests are undefined when Λ = 0.
  - In Ridge, Lasso and regularized regression:
    - the penalty parameter (λ) is held fixed across cross-validation folds;
    - adjusted R² uses the effective degrees of freedom (df = tr(H_λ));
    - the stopping rule of the logistic/Poisson path is the absolute increase in the fraction of deviance explained;
    - R²(CV) is the fold-size-weighted mean over folds;
    - the α entered by the user is no longer changed.
  - In robust regression, outliers are identified by |r/ŝ| > 3 for all estimators (Rousseeuw and Leroy, 1987).
  - The probit heterogeneity χ² is computed on data aggregated to covariate patterns.
  - In Tobit, when sandwich standard errors are selected, the standard errors of marginal effects also use the robust covariance.
  - In panel regression, the serial-correlation interpretation is based on the Wooldridge first-difference test.
  - In quantile regression, the pseudo R¹ follows the Koenker–Machado definition.
  - In nonlinear regression, bootstrap refits use the same solver as the main fit.
  - In response surface analysis, canonical and ridge analysis are done on the coded scale also with the "No coding" option.
  - In GAM, the smooth-term p-value uses the Wood (2013) test. Partial dependence curves are centred to mean zero.
- **Bayesian analyses:**
  - In Bayesian ANOVA, the evidence label follows the JZS Bayes factor; the BIC approximation is additional information.
  - In Bayesian linear regression, the log marginal likelihood is finite also with large-scale predictors. With "flat prior for the intercept", the prior sensitivity table also uses the flat prior.
  - In hierarchical Bayesian regression, very small fixed-effect p-values are no longer reduced to 0.
- **Survival and time series:**
  - Time-dependent Cox uses the same strict convergence criterion as the Cox panel.
  - In parametric survival, Weibull and log-logistic estimation converges to the maximum-likelihood point. Under complete separation, the SE, p and interval of the coefficients are undefined.
  - In competing risks, text event codes are numbered in order of first appearance.
  - In interval-censored survival, the bootstrap interval uses the same rule as the point estimate.
  - In gamma frailty, the log-likelihood at θ = 0 is computed correctly.
  - STL decomposition with a single period and with an automatic period follows the standard definition.
  - In Mann–Kendall, pairs at the same time point do not contribute to S.
  - In ETS, AIC, AICc and BIC use the same number of parameters. With missing values in the middle of the series, the longest contiguous stretch is used.
  - In seasonal ARIMA, residuals of the initial period follow the standard definition.
- **Multivariate analyses and machine learning:**
  - In k-nearest neighbours, the train/test split and folds are independent of class names.
  - Gradient boosting is fitted with a single thread; the same data and seed give the same model on every computer.
  - In t-SNE, the subsample is drawn with the seed from the form. In three dimensions the KL divergence uses the correct kernel.
  - In latent class analysis (LCA), the minimum number of classes can be selected; starting values follow the same rule as latent profile analysis.
  - In SEM, the bootstrap interval of defined parameters uses the same definition as the Path Analysis panel. The bootstrap seed is selected in the form.
  - In discriminant analysis, the SD of cross-validated accuracy uses the n − 1 divisor.
  - The Wald interval of TSS is clipped to [−1, 1].
  - In Likert analysis, completely empty rows are not counted in n.
  - In exploratory factor analysis, unrotated factors are ordered by sum of squares.
- **Complex samples (survey):**
  - The denominator of the design effect (DEFF) is simple random sampling with replacement of the same n; if a finite population correction is given, sampling without replacement is used. With relative weights, DEFF was previously far too large.
  - In ordinal and multinomial logistic regression, separation is checked by linear programming.
  - In Cox regression, the concordance index (C) is computed with the design weights.
  - In Cox regression and contingency table tests, observations with a missing analysis variable are kept in the design with zero contribution.
- **Multiple imputation:**
  - Each imputation uses an independent random number stream derived from a single seed. With the same seed, imputations and pooled results differ from the previous version.
  - FMI warnings use the Barnard–Rubin FMI.
  - The pooled R² interval uses the selected confidence level.
- **Mediation analyses:**
  - The significance decision for the indirect effect follows the selected bootstrap interval in every configuration.
  - In causal mediation, the sensitivity analysis uses the contrast of the main table.
  - In multilevel mediation and multilevel SEM mediation, each parameter has a single p-value: a Wald p for single parameters and, for effects that involve a product, a "draw p-value" from the same draws as the interval.
  - In multilevel mediation, the ML estimate no longer stops early.
- **GEE, GLMM and other models:**
  - In GEE, QIC and QICu follow the Pan (2001) definition. The order of QIC across models is unchanged; the absolute values change.
  - Conditional logit and propensity score analyses follow the common level-order rule.
- **Spatial analyses:**
  - In SDEM with a weight matrix that is not row-standardised, the indirect effect is scaled by the mean row sum.
  - In geographically weighted regression with Gaussian and exponential kernels, the bandwidth search extends down to the smallest neighbour distance. Neighbours for the residual Moran's I are found by great-circle distance for geographic coordinates.
  - In spatial lag and spatial error models, the decision follows the selected confidence level.
- **Degenerate data:** normality tests on a constant column, Mann–Kendall and ARIMA on a constant series, and positive-valued GLM, Bayesian linear regression and Bayesian ANOVA with a constant response no longer print a decision; they stop with a translated message. Under a perfect fit, the ANCOVA homogeneity-of-slopes check no longer reports "met". In the spatial lag model a negative LR is undefined.

Other fixes:
- **p-value display:** the forms "0.000", "0.000000" and "p = < .001" were removed. Very small p-values are written as "<0.0001" or, in APA style, "p < .001". When a simulation p-value is 0, the resolution limit of the simulation is written (e.g. "p < .002" with B = 1000).
- **Labels:** confidence-interval and credible-interval headings state the selected level. In ordinal logistic regression with a non-logit link, the exp(β) column is not labelled "OR". Very large test statistics are written in scientific notation.
- **Text and table consistency:** APA lines and interpretation sentences are built from the values in the table, the selected reference test and the values actually obtained (e.g. the achieved, not the requested, number of clusters).
- **Definition notes:** the output states the definition used, e.g. RMSR (Harman 1976), GFI/AGFI, the d_av denominator, the DEFF denominator, QIC, the averaging of precision/recall/F1, the bootstrap interval method and the covariate profile of the Cox baseline survival curve.
- **Warnings and messages:** raw library errors were turned into translated messages (e.g. singular matrix, perfect collinearity, identical variables). Boundary estimates, non-convergence, small samples and computation limits produce clear warnings.
- **Row numbers:** in anomaly detection, the Poisson/negative binomial diagnostics table and robust regression diagnostics, the row number is the 1-based row in the data view.
- **New minor options:** confidence level in mixed-design ANOVA, credible level in Bayesian ANOVA, bootstrap seed in SEM, control group in Glass's Δ, number of Monte Carlo replicates and seed in Cochran's Q, DEFF denominator and missing-value rule in survey analyses, and an "Automatic" event option in probit. Defaults follow the previous behaviour or the principles above.
- **Interface:** tooltips and descriptions were updated to match the actual behaviour of the code; labels left in English in the Turkish and Spanish interface were translated.

Validation: the code of every analysis was read and its formulas were written out step by step; the results were reproduced by hand and with independent computations. Where reference definitions disagreed, the decision was based, in this order, on the definition of the method in the primary source, statistical validity, the majority of reference definitions and internal consistency. Permanent regression tests were added for the fixes.

Robustness: all analyses were run on corrupted, missing and small-data variants, and the changed analyses also on option pairs; no raw exception remained in the final round. For the first time this release also checked semantic invariants: renaming levels and shuffling rows, different confidence levels, consistency between text and table values, equality of interface and script results, and the meaning of decisions on degenerate data. The deviations found were fixed and the changed analyses were scanned again.

---

## [2.6.0] — 13 November 2026 · **New Analyses and Validation Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su futuro."
> — Mustafa Kemal Atatürk

MerQur 2.6.0 adds two new analyses (content validity and a Naive Bayes classifier), the comparison of areas under the curve (AUC) in power analysis, and exact (full-enumeration) p-values for Kruskal-Wallis, Friedman and larger contingency tables. It also fixes errors found during the independent reproduction of published studies and the independent reference validation. The fixes mainly concern structural equation modelling (SEM), confirmatory factor analysis (CFA) and measurement invariance, ARIMA, decision trees, latent profile/class analyses and complex-sample ordinal logistic regression. New options are off by default. Apart from the cases listed under result-changing fixes, numerical results do not change.

New analyses and features:
- Content validity (Lawshe): the item content validity ratio (CVR), the exact binomial critical value (Ayre and Scally, 2014; the Lawshe 1975 table for information) and the content validity index (CVI). A 4-point relevance mode gives the item- and scale-level content validity indices (I-CVI, S-CVI/Ave, S-CVI/UA) and the modified kappa (κ*); the I-CVI decision rule can be Polit, Beck and Owen (2007; I-CVI ≥ .78, default) or Lynn (1986; 1.00 with five or fewer experts). Experts can be in rows or columns; codes are mapped from the form.
- Naive Bayes classifier: numeric predictors are modelled with a normal density and categorical predictors with conditional probability tables; both are combined for mixed data. Laplace smoothing, prior probabilities (training proportions, equal or user-defined), a probability floor, an optional kernel density and the missing-value rule can be chosen. Outputs are class-conditional parameter tables, training, test and cross-validation performance, the confusion matrix, ROC and savable posterior probabilities. If a class has fewer than 2 valid values for a numeric variable the analysis continues; the posterior probabilities of the affected rows are left undefined ("—") and a warning is shown.
- Power analysis, new "ROC / AUC" tab: sample size, power and detectable difference for a single AUC (against a null value) and for comparing two AUCs (paired or independent design). The variance can be the Obuchowski and McClish binormal formula or the Hanley and McNeil formula.
- Exact (full-enumeration) p: an optional exact p-value was added alongside the Monte Carlo p for Kruskal-Wallis, Friedman and tables larger than 2×2 (Fisher-Freeman-Halton; Fisher's exact test and Crosstabs panels). Ties are handled through the conditional distribution with midranks. If the computation limit is exceeded no exact p is given or the Monte Carlo p is used instead; this is stated in the "Requested and applied settings" block.

Result-changing fixes:
- A column marked categorical in the Data tab with three or more levels was silently dropped when used as level codes (e.g. subset splits of the decision tree), while the preprocessing note said it had been used. The column now enters the analysis; decision-tree results on such marked data may change.
- SEM, mean structure: in a single-group model, writing an intercept as `x ~ 1` in the syntax did not add the mean structure to the model. Degrees of freedom were undercounted (27 instead of 38 in the example data), RMSEA and TLI were wrong, and the information matrix was singular with the MLR estimator. The mean structure is now included, and degrees of freedom and fit indices are computed accordingly.
- SEM, second-order factor: when a latent variable was specified as an indicator of another latent variable, the second-order factor was not built; free covariances among the first-order factors were added instead (χ² = 79.49, df = 90 in the example data; correct: χ² = 115.84, df = 100). The second-order factor is now built and no extra covariances are added among the first-order factors.
- Measurement invariance, score (Lagrange multiplier) test of equality constraints: when the information matrix was singular, the test statistic was computed with a direct inverse of that matrix, printing very large values (6282.5 in the example data; correct: 0.052) and wrong significance marks. A generalized inverse is now used; if the matrix is singular, a warning accompanies the result and rows that cannot be computed are not printed.
- ARIMA, model with exogenous regressors: the final refinement step of estimation could accept an invalid point (negative error variance, non-stationary autoregressive or non-invertible moving-average coefficients). This step now accepts only valid points. Exogenous regressors are scaled during estimation, and coefficients and standard errors are transformed back to the original scale.
- ARIMA, automatic model selection: with automatic model selection on, entering a period (m ≥ 2) in the seasonal part now also searches seasonal models; the entered m takes precedence over the period detected from the date frequency. In earlier versions the entered seasonal component was silently dropped. The change is shown in the "Requested and applied settings" block; models without an entered m and manually specified models do not change.
- ARIMA, starting values: maximum likelihood estimation is also started from the conditional sum-of-squares estimate, and the solution with the higher likelihood is kept. This removes convergence to a local optimum in some models; automatic selection may find a model with a lower AICc.
- Decision tree (CART): the complexity parameter (cp) is now computed by default while the tree is grown, which is the reference definition of recursive partitioning. The tree, the cp table and predictions may change. The previous result is available with the "exact weakest link" option; the computation used is written in the "Requested and applied settings" block.
- Complex-sample (survey) ordinal logistic regression, logit link with the observed information matrix (default): for data with extreme linear predictors the logit derivative lost numerical precision and standard errors were too small (0.0035 instead of 0.0191 in an example data set), which also affected p-values, confidence intervals and the proportional-odds test. The derivative is now computed in a numerically stable way. Coefficients and results for moderate data are unchanged.

Other fixes and new options:
- Measurement invariance, scaled estimators (MLR, MLM): ΔCFI and ΔRMSEA labelled "scaled" were computed from unscaled values; they are now differences of the scaled values. Robust CFI and RMSEA and their differences were added in a separate table; with missing data (full-information maximum likelihood, FIML) they are computed from the missing-data-corrected test.
- Multi-group CFA and measurement invariance: much faster with many groups (with 85 groups the run time dropped from minutes to seconds); results are unchanged.
- CFA, two-indicator factors: two-indicator factors correlated with another factor are now estimated. A single-factor two-indicator model is not identified and stops with an explicit error message.
- Complex-sample (survey) analyses: the weight column is now optional. If none is selected, all weights are 1 and this is reported in the "Requested and applied settings" block.
- Gradient boosting: when run with the classic engine, the result printed a fixed and wrong settings label ("100 trees, depth 3"). The label now gives the engine used, the number of trees (the last round under early stopping), the learning rate, depth and subsampling. Numerical results do not change.
- Bootstrap confidence interval: the undocumented n < 10 lower limit was removed. The interval is computed for n ≥ 2; for n < 10 a warning that coverage may be low is given and written to the assumptions text. Results for n ≥ 10 do not change.
- ARIMA output:
  - The maximum likelihood and the degrees-of-freedom-corrected innovation variance are given on two separate, clearly named lines.
  - The applied forecast horizon is reported.
  - An optional approximate (conditional sum-of-squares) search was added to automatic selection; it is off by default.
- Machine learning panels and k-nearest neighbours: a "Test file" option was added. When a predefined split is used, the split line states the split applied.
- Confusion metrics: a multi-class summary with macro and weighted averages was added; classes are shown in level order.
- Latent profile and latent class analysis (LPA/LCA), new measures and options:
  - The smallest number of classes (K) can be chosen.
  - Entropy R² is printed.
  - Comparison of distal outcomes with the three-step BCH method was added.
  - In LPA the standard error type can be chosen: empirical information, observed information or sandwich.
- LPA/LCA output:
  - A note on the covariance definition of the VLMR test was added.
  - The 1/(B+1) floor of the bootstrap likelihood ratio test (BLRT) p value is noted.
  - Solutions for non-selected K are also shown.
- p value display: very small p values are no longer stored or printed as "0.0". In ANOM and Tolerance Intervals the inline "p = <0.0001" is now written as "p < 0.0001".
- Undefined statistics: in multiple-response cross-tabulations with df = 0, χ², df and p are printed as "—". When the correlation matrix is not positive definite, KMO is undefined ("—" and a warning).
- Hierarchical Bayesian regression: group intervals are named "conditional (empirical Bayes) intervals".
- Panel regression:
  - R² labels in two-way models were clarified.
  - A negative Hausman statistic is reported as undefined; a separate line gives |χ²| and p computed from the absolute value of the statistic as additional information.
- Exploratory factor analysis, parallel analysis: the output states that the method is component based. A factor-based parallel analysis option was added; the default is unchanged.
- Script compatibility: analysis scripts saved with the previous version now restore the Descriptive Statistics column selection without error, and selections in multi-select lists and checkable option groups are now saved to and restored from scripts.
- Negative binomial GLMM: when θ reaches its upper bound (no overdispersion), results are reported from the Poisson limit with a warning recommending the Poisson or binomial family; standard errors that cannot be computed are shown as "—" instead of 0, and z, p, confidence interval and significance are not reported for those rows.
- Labels left in English in the Turkish and Spanish interface were translated: scaled CFI/TLI/RMSEA, the Satorra-Bentler scaling factor and the log-likelihood in CFA; the confidence interval columns of the SEM parameter table; the root node in the decision tree text output.
- Stability: ARIMA with conditional least squares (CLS) estimation on very short series and CFA models that cannot be fitted numerically now give a translated error message instead of a library message.
- A program name in interface texts was removed; the note of the measurement-invariance score test gives the name of the method (one-degree-of-freedom Lagrange multiplier / score test).
- Positive-valued GLM (Gamma, inverse Gaussian, Tweedie): in term tests, a row whose reduced model fails to converge or cannot be fitted is no longer printed without warning; its values are shown as "—" with a † mark and a translated warning. For non-Tweedie families the settings block records both the power-method and power-value requests.
- Cox regression: with the Firth correction, a request for single-term likelihood-ratio tests is no longer dropped silently; it is listed with its reason in the settings block. Large hazard-ratio confidence limits are printed in fixed notation instead of scientific notation.
- Stepwise discriminant analysis (F criteria): removal steps now report their p-value.
- Randomization plan: the summary notes when an allocation ratio with a common divisor is reduced (e.g. 2:2 → 1:1); the duplicate-stratum message was fixed. The plan is unchanged.
- ANOM: large total N and group n values are printed as full integers, and small rates with at least four significant digits.
- Complex-sample ordinal and multinomial logistic regression: Wald-test p-values are now reported when the z distribution is selected; domain values (e.g. 1) match correctly in numeric columns that contain missing values; the observation count is printed without a thousands separator, the Wald-table model label is no longer truncated, and the note mentions only the statistics shown. When one of the cut-point binary models shows separation, the proportional-odds test no longer prints meaningless values and reports that it could not be applied.
- Stability (Windows): to prevent a crash when reading parquet files after certain module load orders, the relevant library is loaded early with the system memory allocator.

Validation: the corrected and added computations were compared with independent reference results. Degrees of freedom, χ², fit indices (including scaled and robust values) and the score test in SEM, CFA and measurement invariance; the log-likelihood, coefficients, standard errors and the automatically selected model with its AICc in ARIMA; the cp table and the tree in decision trees; entropy R², the BCH comparison and standard errors in LPA/LCA; the Hausman test in panel regression; and the unweighted design in complex-sample analyses agree with the reference. Permanent regression tests were added for each fix. Six analyses that had not been independently tested before (ANOM, tolerance intervals, positive-valued GLM, relative risk, complex-sample ordinal and multinomial logistic regression) and four further analyses were compared with independent reference computations on openly available data downloaded for this purpose, about 27,000 values in total; the errors found are fixed in this release.

Robustness: the 29 changed analyses were run 4,094 times on corrupted, missing and small-data variants and on option pairs; the two library messages found in the first round (ARIMA with CLS estimation on very short series, CFA models that cannot be fitted numerically) were turned into translated error messages, and no raw exception remained in the final round. p values lie in [0, 1] and confidence intervals contain the estimate; the only time-outs were runs with the largest settings (e.g. 10,000 bootstrap replicates, K = 12).

---

## [2.5.0] — 8 November 2026 · **Accuracy and Validation Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

MerQur 2.5.0 builds on the findings of independent validation studies (blind reproduction of published articles and an accuracy assessment with the NIST StRD certified datasets). Its aim is to improve computational accuracy and the reliability of results, and to add options whose absence these studies revealed. New options are off by default.

Highlights:
- Full precision: result values are stored at full precision while the on-screen display is unchanged; very small statistics and p values are printed with significant digits.
- Result-changing fixes: underscore-containing text values in data loading, natural response in probit analysis, sample-size lower bounds in GLMM/GEE and cointegration tests, complete separation in Cox regression.
- New options: small-sample correction for clustered standard errors in panel regression; between-within degrees of freedom in linear mixed models; nested MANOVA; seasonal search in automatic ARIMA; likelihood-ratio tests in Cox regression; t statistics and intercept inference in robust regression; one-sided Dunn test; predefined split column and grouped cross-validation in machine learning; adjustable seed for Monte Carlo and bootstrap; interaction terms and passive imputation in multiple imputation.
- Substantially faster multi-group confirmatory factor analysis and measurement invariance.
- Minor improvements to warning and result texts, script form restoration and stability.

Fixed and added items were verified against independent reference results.

---

## [2.4.1] — 5 November 2026 · **Bug-Fix Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

MerQur 2.4.1 fixes errors that gave wrong results for certain data structures in two groups of analyses. Results for other data do not change.

Fixes (results change):
- Variance Components, ANOVA (Type I) method: in nested designs with many terms and large samples (from about 1000 observations), sums of squares and component estimates were computed incorrectly. The cause was the numerical threshold that determines the rank of the design matrix; the threshold was corrected.
- Variance Components, REML and ML methods: when the name of one factor was the beginning of another factor's name (e.g. "pop" and "popfam", "rep" and "reppop"), the components were mixed up. In models with many terms and components on the zero boundary, the estimation could also stop short of the optimum. REML and ML now use the same computation engine as the Mixed Model analysis; components, their standard errors and confidence intervals come from the same model fit.
- Two-Way ANOVA, ANCOVA (two factors) and Crossed Mixed Model: when a combination of factor levels had no observations (empty cell), the interaction degrees of freedom were too large, the Type II sums of squares were wrong and no warning was given. In designs with empty cells, sums of squares are now computed by comparing nested models, degrees of freedom count only the non-empty cells, and the output says so. Type III sums of squares are not defined with empty cells, so Type II or Type I must be chosen in that case. Results for data without empty cells do not change.

The corrected analyses were validated against independent reference results (all 432 variance component and sum-of-squares values from a provenance–progeny trial agree); permanent tests were added for large samples, nested naming and empty cells.

---

## [2.4.0] — 5 November 2026 · **New Analyses and Randomization Plan**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su futuro."
> — Mustafa Kemal Atatürk

MerQur 2.4.0 adds six new analyses, a trial planning tool and new options for four existing analyses, and fixes the reading of numbers stored as text at data import. The new options are off by default; unless they are switched on, numerical results of earlier analyses on valid data do not change. Places where output changes are listed separately below.

New analyses:
- Gamma / Inverse Gaussian / Tweedie GLM (Regression): generalized linear model for a continuous, positive response; the Tweedie family also models a continuous response with exact zeros. Choice of link (canonical, log, inverse, identity, inverse squared), categorical variables, interaction terms and reference level; Tweedie power parameter fixed or estimated by profile likelihood (confidence interval and profile plot). Scale: Pearson χ²/df (default), deviance/df or maximum likelihood; information matrix: expected (default) or observed. Coefficient table (Wald or profile-likelihood confidence intervals, exp(β) with the log link), deviance, AIC/BIC, F and likelihood-ratio tests against the null model, term tests, residual diagnostics; observed vs fitted, residual, Q-Q and p-profile charts.
- Relative Risk and Prevalence Ratio (Log-Binomial / Modified Poisson) (Regression): relative risk or prevalence ratio for a binary outcome with confidence interval and p-value; log-binomial model or modified Poisson (robust sandwich standard errors). Adjusted and crude ratios, event proportion by level of categorical exposures, choice of reference level and event category; forest plot. If the log-binomial model does not converge or the estimate is on the boundary, an explicit warning is given; the analysis does not switch to modified Poisson on its own.
- Complex-Survey Ordinal Logistic Regression (Complex Survey): cumulative link model for an ordinal response with three or more levels (logistic, probit, complementary log-log, log-log). Weight, strata, clusters, finite population correction and subpopulation model; Taylor linearization standard errors; thresholds, slopes, odds ratios, adjusted Wald F tests and a design-based Brant-type test of the proportional odds assumption. The order of the levels of Y can be set by the user.
- Complex-Survey Multinomial Logistic Regression (Complex Survey): generalized logit model for a nominal response with three or more categories; choice of reference category, the same design options, odds ratios, overall and per-term adjusted Wald F tests, forest plot.
- Tolerance Intervals (Normal and Distribution-Free) (Descriptive): interval containing at least a chosen proportion of the population with a chosen confidence; two-sided or one-sided, by group. Exact (Odeh) or Howe factor for the normal interval; order statistics and achieved confidence for the distribution-free interval. If the sample is too small for the requested confidence, the limits are the smallest and largest observations; this is flagged in the table and the warning gives the minimum sample size needed. Histogram with tolerance limits.
- Analysis of Means (ANOM) (Parametric Tests): each group mean is compared with the overall mean; balanced and unbalanced group sizes, p-ANOM for proportions and u-ANOM for counts. The critical value is computed exactly, without simulation. Group deviations, adjusted p-values, out-of-limit groups and the ANOM chart.

New tool:
- Randomization Plan (Tools > Calculators): a trial planning tool that needs no data. Completely randomized, randomized complete block, Latin square, factorial (2–3 factors), split-plot and clinical trial randomization list (simple, fixed or variable block sizes, stratified); unequal allocation ratios (e.g. 2:1). Seed and plot numbering options; plan table, coloured field layout and method summary; export to Excel, CSV and the Data tab. The same seed and inputs reproduce the same plan.

New options in existing analyses:
- Cox Regression, Firth correction (penalized likelihood): coefficients come from the penalized partial likelihood, confidence intervals and p-values from the profile penalized likelihood; finite estimates are obtained under separation (e.g. no events in one group). Works with a stratified model. The Firth estimator is defined with Breslow ties; Efron/exact ties, cluster-robust standard errors and stepwise selection are not applied together with Firth, and this is stated in the "Requested and applied settings" block. In a standard Cox run, a sign of separation adds a warning recommending the Firth correction.
- Discriminant Analysis, stepwise selection: direction (stepwise / forward / backward) and criterion (F-to-enter/F-to-remove or p-to-enter/p-to-stay). The step table has new columns for partial R², the p-value of Wilks' Λ and the average squared canonical correlation. The previous default settings give the same selection and the same numbers.
- Linear Regression, all subsets: all subsets of at most 15 candidate terms are fitted; the best k models for each model size and a ranking by the chosen criterion (adjusted R², R², Mallows Cp, AIC, BIC). The dummy columns of a categorical variable enter and leave together as one term. Optionally the main regression output is given for the best model. AIC and BIC in this table are computed from the residual sum of squares; they differ from the likelihood-based values of the main model by a constant, and the ordering of models is the same.
- Weighted Logistic Regression (Complex Survey), observations with missing values: "Remove from the design" (default; previous behaviour) or "Keep in the design (zero contribution)". With the second option, cluster counts per stratum and the finite population correction come from the full design; estimates are unchanged, only standard errors can change.

Data import:
- Numbers stored as text: numbers that use a comma as decimal separator (e.g. `12,5`, `1.234,5`, `2,95e-13`; semicolon-separated CSV files and Excel cells stored as text) and numbers typed into text cells are now converted to numbers. Previously these columns were shown as numeric in the Data tab but their values stayed text, so forms such as normality, correlation and regression did not list them.
- Mixed columns: in columns where at least 90% of the values are numbers, numbers in text cells are converted and cells that are not numbers (e.g. "none", "-") are treated as missing. Converted columns and the number of cells treated as missing, with examples, are reported in the import log. Cells with several commas (e.g. multiple-response answers `1,2,3`), code columns with meaningful leading zeros (e.g. `007`) and date columns are left unchanged.
- In a CSV with decimal commas, a column made only of values such as "53,9" was taken for a date and could not be selected in analysis forms; it is now read as numeric (real date columns are unaffected). Semicolon-separated CSV files in which every cell has a decimal comma are no longer read as a single column.

Other fixes:
- Conditional Logit: choice sets that, after missing values are removed, have fewer than 2 alternatives or lose the chosen alternative do not contribute to the likelihood and are now excluded with a note; previously the whole analysis was rejected. Results on complete data are unchanged.
- Geographically weighted regression (GWR): lower and upper bounds can now be set for the automatic bandwidth search (number of neighbours for an adaptive bandwidth, distance for a fixed one). A value below the safe lower limit is raised to that limit; the bounds are not applied in MGWR or when a manual bandwidth is entered. Both cases are reported in the "Requested vs applied settings" block.
- Consistent terminology: in all analyses the outcome field is now "Dependent variable" and the explanatory field "Independent variables" (previously "Target column", "Predictors", "Independents (Features)" and similar). "Multiple Linear Regression" is now "Linear Regression" and "Logistic Regression" is "Binary Logistic Regression". Computations and saved scripts are unchanged.
- Survey preview: rows of Likert and matrix questions are aligned with their options; the separate scroll bar of the table was removed and long statements wrap.
- The tooltip of the Getis-Ord Gi* incremental spatial autocorrelation (ISA) option now names the window in which the table opens ("Table / Chart").
- macOS and Linux packages: `.sav`, `.dta`, `.sas7bdat`, legacy Excel and Parquet readers, survival analysis, GWR/MGWR, structural equation helpers and PowerPoint export were added to the packages (also published in the rebuilt 2.3.2 macOS and Linux packages).

Changes in results:
- Data import: columns that could not be selected in the cases above are now read as numeric and can be used in analyses; in mixed columns, cells that are not numbers are handled as missing values.
- Discriminant Analysis: a constant variable no longer enters stepwise selection (previously it could enter with an undefined F); the univariate Wilks table shows "—" for a constant variable instead of failing. Results change only for degenerate data.

Validation: The new analyses and options were compared, on the same data and with the same definitions, with the results of independent reference implementations (including published data: the McCullagh and Nelder clotting data and the Hosmer and Lemeshow low birth weight data); coefficients, standard errors, confidence intervals and test statistics agree to the printed digits. Points where definitions differ (e.g. the sign convention of slopes in the ordinal model, standard errors conditional on the power parameter in Tweedie, the classical normal-approximation definition of p-/u-ANOM) are explained in the output notes.

---

## [2.3.2] — 2 November 2026 · **Stable Release**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su futuro."
> — Mustafa Kemal Atatürk

MerQur 2.3.2 is a stable release. Errors found in an independent, blind reproduction study with data from published studies have been fixed, and the options of every analysis in the program were checked one by one to confirm that they are actually applied. With default settings and well-behaved data most results are unchanged; the places where results change are listed below.

**Errors found in the independent blind reproduction study**

- Count regression (negative binomial): with many zeros, the maximum likelihood estimate of θ could move without warning to its upper bound (Poisson); the omnibus LR χ² could be negative and the Type III tests and standard errors were wrong. θ now reaches the true maximum; results are unchanged where the estimate converges cleanly. The same fix applies to the negative binomial model of causal mediation.
- Exploratory factor analysis (polychoric correlations, pairwise missing data): with "pairwise" selected the polychoric matrix was still computed listwise and the n of Bartlett's test was inconsistent. The matrix is now really computed pairwise; KMO and Bartlett values change.
- Cronbach's alpha: with pairwise selected, ordinal α is now also obtained from the pairwise polychoric matrix (previously listwise and unlabelled).
- Exploratory factor analysis, oblique rotation: it was unclear what the "Rotation SS" column showed. The column is now labelled diag(ΦP′P), the structure-matrix sums of squares (ΣS²) are added next to it, and the "cannot be added" note appears only for oblique rotations. Numbers are unchanged.
- MANOVA (crossed design): when the computation fails, the actual reason (empty cell, singular design matrix, insufficient error degrees of freedom) is stated; previously a generic "post-hoc could not be computed" message was shown.
- Time series, automatic ARIMA: candidate models were compared without a convergence check, so very small input differences could change the selected model. A non-converged candidate is re-estimated with stronger settings and excluded with a note if it still does not converge.
- Confirmatory factor analysis, measurement invariance: with the MLM estimator selected the invariance steps were silently estimated with ML. The selected estimator (ML, MLM, MLR) is now used; with MLM the scaled χ² and the Satorra-Bentler (2001) difference test are used, and the table title states the estimator and the difference test. ML and MLR results are unchanged.
- CFA/SEM, multiple groups: impossible values in a non-converged group (χ² = 0, negative R², zero standard errors) were reported with only a warning. The model covariance matrix must now be positive definite; if the model does not converge a second set of starting values is tried, and otherwise a clear error names the problem group.
- Panel regression, two-way fixed effects: within, between and overall R² were computed without the time effects. They are now computed with the common definition that includes the time effects; the internal R² without time effects is given on a separate row. One-way and other models are unchanged.
- Numerically coded columns (such as 1/2/3) marked "categorical" in the Data tab were ignored by 50 analyses and used as a single numeric term. The mark is now passed to the analyses; fields that accept only numeric input give a clear warning. Results for unmarked data are unchanged.
- Chi-Square Independence and Crosstabs: for a 2×2 table with a zero cell the two panels gave different, unlabelled odds ratios. Both now give the same result with the Haldane–Anscombe correction (+0.5 added to every cell) and the Woolf confidence interval; the correction is stated and the raw odds ratio is given as a note. Tables without a zero cell are unchanged.
- Probit (LD/ED): the heterogeneity correction was not applied to the Fieller confidence limits. The limits are now computed with the scale factor and the t critical value; an optional heterogeneity threshold (always / goodness-of-fit p < 0.15 / p < 0.10) was added. Results without scaling are unchanged.
- One-way ANOVA (Welch): with a single-observation or zero-variance group, a request for Welch silently fell back to the classic F. Welch is now shown as "not computed" with the affected group named; the classic F appears only on a separately labelled information row. The same rule applies to Brown-Forsythe, Welch contrasts and Games-Howell.
- Survey-weighted logistic regression: there was no warning for complete or quasi-complete separation; a warning naming the separating variable is now given. Coefficients and standard errors are unchanged.
- Latent class / latent profile analysis: "LMR p" was computed with a χ² approximation. The Vuong-Lo-Mendell-Rubin likelihood ratio test and the adjusted LMR are now computed with the weighted sum of chi-squares distribution (sandwich covariance by default; Hessian as an option).

**New principle: the "Requested vs applied settings" block**

- If a selected option (estimator, correction, model, missing-data method, variable type, etc.) cannot be applied, the program no longer silently switches to another method or ignores the option. A "Requested vs applied settings" block at the top of the result text gives the requested value, the applied value and the reason. The block also appears in the Results tab, the result history, the project file and the Word/PDF/report output. When every option can be applied the output is the same as before.
- The options of all analyses were checked one by one; where an option is effective only under certain conditions (e.g. the Yates correction only for 2×2 tables) this is stated in the block or in a result note, and dependent options are enabled only when they take effect.

**Options found by the option audit that are now actually applied**

- Robust regression (MM): the tuning constant, maximum iterations, weight function (Tukey, Hampel) and scale estimator were ignored; they are now applied.
- Spatial autoregressive model: SDM with GMM/S2SLS (including the robust standard error option) silently fell back to maximum likelihood; it is now really estimated with GMM/S2SLS.
- Quantile regression: the test of equal slopes uses the selected kernel (Powell) standard errors.
- Repeated measures ANOVA (one factor): the selected adjustment of pairwise comparisons (LSD, Šidák; Holm added) is now really applied.
- Multiple comparisons: the reference group is applied on every change (previously only when the field lost focus).
- Linear regression: the lack-of-fit test is also carried out for weighted (WLS) models.
- Ridge and Lasso: with automatic α off, the selection criterion (GCV, HKB, L-W, k-fold λ_min / λ_1SE) and the number of cross-validation folds are applied; the suggested α is reported in a separate section.
- Count regression: the robust (sandwich) covariance is also applied to the zero part of zero-inflated and hurdle models.
- k-means clustering: the maximum number of iterations is applied.
- Mediation and moderation: with BCa selected, the conditional indirect effect curve now uses BCa limits (previously percentile); manually entered moderator values are applied; in path analysis and multilevel mediation, variables marked categorical are coded with indicator variables.
- Multi-location randomized complete block trial: the Variety×Location random option was ignored; it is now applied (Variety F is tested against the Variety×Location mean square).

**Other fixes**

- Multilevel mediation (stacked model): in non-identified cases the confidence interval and p value of the between-level direct effect silently fell back to the normal (z) approximation and an extremely large θ standard error was printed. The Satterthwaite degrees of freedom and the θ standard error are now computed finitely with a generalised inverse.
- GEE: when the time variable was also selected as a predictor, a categorical variable was silently converted to numeric; fixed.
- Switching panels quickly (ROC, TSS, confusion matrix, survey logistic, t-SNE/UMAP) could occasionally close the program without a message; fixed.
- Result history panel: a crash that could occur after the last card was hidden has been fixed.
- Convergence warnings that used to be suppressed (survival, multiple imputation, auxiliary fits, MGWR back-fitting, etc.) are now shown in the result; the use of a pseudo-inverse for a singular matrix is stated.
- Logistic and count regression: a profile likelihood confidence interval option was added (Wald by default; existing results unchanged).
- English terms left in the Turkish texts were translated.

---

## [2.3.1] — 30 October 2026 · **Maintenance Release**

- Custom contrasts (L matrix): contrast expressions accept parentheses, division, multiplication by numbers, unary minus and nested parentheses; for example `(A + B)/2 - C` now gives the same row as `0.5*A + 0.5*B - C`. Results of contrasts written in the earlier form are unchanged. Unbalanced parentheses, a product of two coefficients and division by zero or by a coefficient are reported with a translated error message.
- Closing the program: the occasional Windows error dialog (access violation) when closing after a long session, especially after using the Map tab, has been fixed. The main window is now closed in an orderly way before the exit clean-up. Analysis results and saved files were not affected.
- Likert analysis: with automatic scale range, a very large outlier now gives a clear error message instead of making the program hang.
- MGWR: the covariate-specific bandwidth search uses the global method of GWR (coarse full grid + refinement around the best points) instead of a golden-section search, both for the initial bandwidth and at every backfitting step. The golden-section search could miss small-scale bandwidths and stop at a local solution; MGWR bandwidths, AICc and all dependent MGWR results may change (the new solution has a lower AICc). For n > 2000 observations the previous method is used for speed and a note says so.
- GWR local R²: the default definition (map, distribution) is unchanged and is now stated in a result note. The local results table has a second definition, the column "Local R² (local fit)" (fit of the weighted local regression at each point).
- GWR local condition number (CN): now computed for models with a single explanatory variable (it was silently empty); the definition is the same as with several explanatory variables and is stated in a note in the result text. With a single explanatory variable the local VIF is undefined.
- GWR Monte Carlo test of local coefficient variability: the p value is now (b + 1)/(N + 1) (Phipson & Smyth 2010; b: number of permutations exceeding the observed standard deviation, N: number of permutations). The previous b/N definition gave p = 0 when no permutation exceeded; the smallest p is now 1/(N + 1). All Monte Carlo p values change slightly; the definition is stated in a result note.
- GWR local results table: a second local condition number column, "Local CN (W½X)", the condition number of W^½X with columns scaled to unit length. The default CN (W·X definition) and all other results are unchanged; both definitions are stated in result notes. MGWR has no such column.
- Hierarchical Bayesian regression: if the selected group variable or nested subgroup forms more levels than half the number of observations (fewer than two observations per level on average) or contains non-integer numeric values, a translated warning is shown before the computation with "Run anyway" and "Cancel" options; the same warning is written to the result notes. Previously such a choice (e.g. age as a subgroup) could run for minutes without any warning. Numerical results are unchanged.
- Running scripts from the command line (`--run`) or starting the program without a console: the program could close without a message on some Qt notices; fixed.
- macOS: the macOS packages of 2.3.0 (Intel and Apple Silicon) closed immediately after start on macOS 12–13; the numerical libraries are now packaged in a form compatible with older macOS versions, and a minimum-version check has been added to the build.

- Mixed models (LMM, GLMM, GEE, nested and crossed LMM): two new options for estimated marginal means. A "Level order" field (e.g. `time: Week1, Month1, Month3`) sets the order of levels in EMM tables, simple-effect comparisons, pairwise lists and the EMM line plot (levels were previously sorted alphabetically, e.g. Month1, Month3, Week1); estimates and reference levels are unchanged. In LMM, GLMM and GEE an "Adjustment scope" option corrects the simple comparisons either within each level of the second EMM factor (default, previous behaviour) or across all comparisons as one family (e.g. with 2 groups × 3 times, Bonferroni p = min(1, 3·p)); Tukey is not defined for one family, so Šidák is applied and noted. Holm (step-down Bonferroni) was added to the p-value adjustment list of EMM pairwise comparisons. Raw p values, differences and confidence intervals are unchanged; the default remains Bonferroni.
- Language: on first start the program opens in the language of the operating system (Turkish → Turkish, Spanish → Spanish, all other languages → English); previously it always opened in English. A language chosen in Settings is kept. The Windows setup wizard no longer asks for a language and follows the same rule; the licence agreement page is shown in the wizard's language (English text for Spanish).
---

## [2.3.0] — 29 October 2026 · **Moderation and Mediation**

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

> "Las sociedades que quieren vivir cómodamente sin trabajar, sin cansarse y sin producir están condenadas a perder primero su dignidad, luego su libertad y después su independencia y su futuro."
> — Mustafa Kemal Atatürk

> Published under the same DOI registration as v1.0.0 (2026/18517).

MerQur 2.3.0 gathers moderation and mediation analyses in a new "Moderation & Mediation" category and adds five new analyses. Mediation and Path Analysis were moved to this category. Numerical results of earlier analyses on valid data are unchanged; the places where output changes are listed separately below.

Conditional Process Engine: the moderation and mediation analyses run on a common engine that estimates templates 1–92 of Hayes's conditional process models. It provides conditional direct and indirect effects, simple slopes, Johnson-Neyman regions, the index of moderated mediation and contrasts of indirect effects; percentile and BCa bootstrap and Monte Carlo confidence intervals; covariates, multicategorical X and W, a logistic model for a binary outcome and correction for measurement error.

New analyses:
- Moderation Analysis (Models 1–3): simple-slope tables, the Johnson-Neyman region and interaction plots.
- Multilevel Mediation: 1-1-1, 2-1-1 and 2-2-1 designs; random slopes, within-cluster/cluster-mean centering, Kenward-Roger and Satterthwaite degrees of freedom, Monte Carlo confidence intervals.
- Causal Mediation Analysis: average causal mediation effect (ACME) and direct effect (ADE), the VanderWeele decomposition, X × M interaction and sensitivity analysis.
- Multilevel SEM Mediation (MSEM): random-intercept model with latent cluster means and maximum likelihood; 1-1-1, 2-1-1 and 2-2-1 designs; within- and between-level indirect effects.
- Bayesian Mediation Analysis: Models 4, 6, 7 and 14; continuous and binary outcome; equal-tailed and highest-density (HDI) credible intervals from the posterior, and the index of moderated mediation.

Mediation and Path Analysis: the Mediation and Conditional Process Analysis panel now runs on the Conditional Process Engine. Path Analysis gains specific indirect, total indirect and total effects (delta-method and bootstrap confidence intervals); direct, indirect and total effects are now reported in a single section using the selected estimation method.

Validation: the new analyses were validated against R, SAS and SPSS and against published data downloaded from the internet (including the data of Hayes's 2022 book). The technical note and the validation data package are among the files of this release.

Interface: long-running analyses (resampling, machine learning, time series, SEM) run with a progress window and can be stopped with Cancel. The "NEW" badges were removed from the menu. In the Turkish interface, analysis names, result-table headings and messages were translated and terminology was unified; program and package names were removed from interface texts. The About window shows an APA 7 citation (the version number is taken from the running version).

Changes in results:
- Mediation: the "full / partial mediation" classification was removed. The decision line now reads "indirect effect significant / not significant" and is accompanied by an explanatory note.
- In mediation and conditional process models, the logistic model for a binary outcome is estimated with R's convergence criterion (successive deviance change, 1e-8); the iteration limit is effective and a note is given if the model does not converge.
- Path Analysis: with MLM estimation, exogenous variables are treated as fixed (fixed.x); standard errors of path coefficients, the scaled χ² and standard errors of indirect effects match R lavaan MLM and may differ slightly from the previous version. Bootstrap confidence limits use percentile interpolation.
- Survey frequencies: the "Wald (symmetric)" proportion confidence interval is also applied at the 95% level (previously the logit interval remained at this level).
- VAR: the APA summary states whether residual autocorrelation is present according to the portmanteau test (previously it always stated "no autocorrelation"); the portmanteau test is skipped when the diagnostic lag reaches the number of observations.

---

## [2.2.0] — 26 October 2026 · **Multi-Location RCBD and Robustness Round**

> Published under the same DOI registration as v1.0.0 (2026/18517).

MerQur 2.2.0 adds one new analysis and the fixes from a robustness round in which every analysis was systematically tested with broken, missing and extreme data. Numerical results on valid data are unchanged; the places where output changes are listed separately below.

New analysis: Multi-Location Randomized Complete Block Design (Combined Analysis of Variance). It produces the standard table used in variety and value-for-cultivation trials (F, CV, LSD and letter groups per location; combined means) and the combined analysis of variance (location fixed or random). It includes all options found in SAS and R: ten mean-separation methods, Dunnett, candidate-versus-standard and free contrasts, slice analysis, effect sizes, rank-based tests, homogeneity-of-variance and normality diagnostics, Type I-IV sums of squares, LS-means, mixed models (REML, ML, TYPE3, MIVQUE0; Kenward-Roger and Satterthwaite), location-specific error variances, transformations, missing plot (Yates), covariates, and genotype-by-environment and stability analyses (AMMI, GGE biplot, Eberhart-Russell, Finlay-Wilkinson and eleven parametric and rank-based statistics), with twenty-two chart types. Results were validated against SAS 9.4 and R; the technical note and the SAS comparison are included among the files of this release.

Data sheet: the program opens with an empty data-entry sheet (columns var1, var2…, rows 1, 2, 3…); data can be typed or pasted from Excel and similar programs. The sheet grows automatically near its edges and when pasted data do not fit; if the first pasted row is text, using it as column names is offered. Decimal commas (3,5) are converted to numbers; columns containing only numbers become numeric, others categorical, and the type can be changed from the column header menu. Empty columns and trailing empty rows are not included in analyses or saved files. Pasting beyond the table edge is no longer rejected for loaded files either.

Report: the text of each card's Results tab is added to Word, PDF, HTML, LaTeX and Excel reports (on by default).

Robustness round: each of the 132 analyses was run with every option on data variants containing small samples, missing values, empty cells, constant columns, single-level factors, unbalanced designs, outliers and duplicated rows (about 9,000 runs), and checks confirmed that p values lie in [0, 1], confidence limits are ordered, information criteria are not below −2LL, and the Turkish and English interfaces give identical numbers. Crashes and untranslated library messages found were turned into translated, explanatory warnings or errors; undefined values are shown as "—" with a footnote instead of "nan" or "inf"; remaining English labels in the Turkish interface were translated. This round will be repeated before every release.

Changes in results:
- Meaningless results are no longer printed for degenerate data. With a constant dependent variable, t-tests, ANOVA, ANCOVA, mixed models, MANOVA, the permutation test, ICC, quantile regression, Tobit and the multi-location RCBD give an explanatory error or "—", as R and SAS do (earlier versions could, in some cases, print meaningless F or t values arising from floating-point noise). In crosstabs with a single-level row or column variable no chi-square statistic is computed (as in SAS PROC FREQ); the frequency table is shown. Variance components give an explanatory error for an unidentifiable component.
- Survey analyses behave like the R `survey` package: finite population correction (FPC) values below 1 are interpreted as sampling fractions; with negative weights, means, totals and frequencies are computed while regression models stop, as in R; a constant predictor in survey regression is dropped and shown as "not estimable".
- In mixed models a constant numeric covariate is dropped with a warning, as in lme4; in MANOVA a constant dependent variable is dropped, as in SAS.
- In the multi-location RCBD with the mixed model and random variety, BIC is corrected (same as SAS) and no pairwise difference table is given (a random factor has no LS-means).
- In the two-group permutation test and the classical t line, the difference is taken from the first group in the data to the second, as since 2.1.2; one-sided p values follow this direction.
- In survey Cox regression (Survey-PHREG), when the design degrees of freedom are zero or negative (no more PSUs than strata), coefficient p values and confidence limits and the global Wald test are shown as "—" with an explanatory note, as in R (previously one degree of freedom was used); a crash with a single-PSU cluster was fixed. In geographically weighted regression an infinite local condition number is shown as "—" with a note.
- In normality and descriptive statistics the standard error of skewness is shown for n = 3 (same as SPSS).

Updater: when merqur.sdu.edu.tr cannot be reached, the in-app updater reads version information from the GitHub release page. In versions before 2.2.0, while the site is unreachable, the new version can be downloaded manually from the GitHub release page.

---

## [2.1.2] — 23 October 2026 · **3D Charts and Chart Fixes**

> Published under the same DOI registration as v1.0.0 (2026/18517).

MerQur 2.1.2 adds no new analyses; it extends the chart layer and fixes the problems found by reviewing every chart one by one. Computational methods are unchanged; the places where output changes are listed separately below.

3D charts: Chart Studio gains 3D scatter (with floor projection), 3D surface (triangulated, grid interpolation and quadratic fit), contour, bivariate density surface and 3D histogram; 3D charts can be exported as a rotation animation (GIF; MP4 when ffmpeg is installed) and as interactive HTML. Analysis panels gain 3D options: a response surface in RSM; 3D scores, loadings and biplots in PCA, factor analysis, MDS and correspondence analysis; a two-predictor 3D surface in linear, logistic, GAM, LOESS, count, quantile, robust, ridge/lasso/regularized, nonlinear, probit, tobit, ordinal and multinomial logistic regression; the S(t|x) surface in Cox and parametric survival; 3D partial dependence and decision surfaces in machine learning; joint posterior surfaces in Bayesian models; 3D views in clustering, discriminant analysis, t-SNE, UMAP, CCA and PLS; kriging/IDW and kernel density surfaces in the Map tab; and a power surface in power analysis.

The Chart Studio catalogue is complete: horizontal bar, lollipop, strip, hexbin, parallel coordinates, correlation matrix, step, stacked area, treemap, sunburst, icicle, circle packing, dendrogram, network, radar, polar, Gantt, waterfall, streamgraph, Sankey and alluvial, ridge, pair and error-bar charts and the calendar heatmap were added or wired to the menu; charts can be saved as PNG, SVG or PDF.

Survey: saved JSON files now reload with question type, options and skip logic intact (loading failed in the previous version); "Open JSON" and "Add from JSON" were added to the toolbar; the Scale Library imports ready-made scale forms (TR/EN) into a survey; the PDF and DOCX participant form prints only the instructions, with citation and licence details kept in a separate "researcher notes" field; questions can be reordered by drag and drop. Data: importing from Excel now offers sheet, header row and column selection (the dialog opens automatically for multi-sheet files).

Changes in results: very small p values are written as "p < 0.0001" everywhere; in Mann-Whitney U the first group is now determined by category order (otherwise by order of appearance in the data), so when the first group in the data is not first in that order the sign of U, r, the Hodges-Lehmann estimate and its confidence interval and the direction of the one-sided p change, while the two-sided p is the same; the sign of the difference in the permutation test follows the same language-independent rule; in random forest, gradient boosting, SVM and MLP classifiers the train/test split and cross-validation folds no longer depend on the language of the class labels (previously the same data could give different accuracy in the Turkish and English interface, so accuracy values on the sample data may change); a folded/two-sided option was added for the Getis-Ord Gi* permutation p (default is the previous behaviour); in multinomial logistic and log-linear analyses the default reference level is no longer the alphabetically first level but follows the categorical order, the natural numeric/interval order or the order of first appearance in the data, so Turkish and English copies of a dataset take the same reference; only the coefficient rows (which level is compared against) change, while log-likelihood, AIC/BIC, deviance, G²/χ², likelihood-ratio tests and predicted probabilities are unchanged; the log-linear panel gains an optional "Reference levels" field and the output states the reference used and how it was chosen.

Chart fixes: the Chart Studio dark theme leaked into the rest of the application, so later analysis charts and PDF/DOCX report figures came out on a dark background, and charts lost their font family after a report export; both are fixed. All Studio and analysis charts were scanned for WCAG contrast, overflow and overlap; titles, axis and legend texts left in English in the Turkish interface (and in Turkish in the English one) are now translated; untitled charts received titles and unnamed axes received names; group order and colours are identical in both languages (ANOVA, Kaplan-Meier, the chi-square family, multiple response); forest plots use plain log-axis ticks, centre the rows when there are few coefficients and add a value column; Bayesian charts use posterior language instead of frequentist terms and the BF axis extends for large values; the two-way ANOVA residual plot came out empty and is fixed; the "Observed" line in ARIMA/ETS is the raw series; mediation diagrams no longer truncate variable names; in SAR/SEM the intercept is reported as a note so it no longer distorts the scale; multi-class targets get one-vs-rest ROC curves; the gradient boosting learning curve is drawn without early stopping too; 3D loading/biplot labels no longer overlap; in the Studio, pie/donut/bar percentages and tick values follow the locale, months are readable on time axes, forest and funnel plots use the inverse-variance weighted pooled estimate, and the calendar heatmap layout and the lollipop, radar, stage funnel, waffle, contour, icicle and circle-packing labels were corrected; in power analysis the HR/OR effect grid covers both sides of 1 (protective effects) and legends were completed; point pattern envelopes stay within 0-1 and the KDE unit is the same on the map and in 3D; the result card title under-counted the independent variables by one, now fixed.

Platform: the Linux AppImage is built on Ubuntu 22.04 and opens on distributions with glibc 2.35 or later (installation and troubleshooting notes are in the README); for macOS, Apple Silicon and Intel DMGs are provided separately.

---

## [2.1.1] — 19 October 2026 · **Maintenance Release**

> Published under the same DOI registration as v1.0.0 (2026/18517).

MerQur 2.1.1 is a maintenance release; no new analyses were added. The computational methods are unchanged; the places where output changes are listed below.

Two changes in results: the Kolmogorov-Smirnov line in the assumption section of the t-tests now uses the Lilliefors correction (the same test as the Normality analysis; because the mean and standard deviation are estimated from the sample, the uncorrected p value accepted normality too easily); in Moran's I, Getis-Ord Gi* and point pattern analysis a fixed seed (12345) is used when the seed is set to "Auto", so permutation p values are identical on every run.

Fixes: very small p values are written as "<0.0001" instead of "0.0000" in the MANOVA Bonferroni line, multiple comparison corrections, multiple imputation, Cox and parametric survival models, and SAR and spatial error models; the description of the Normality analysis now states how tests are chosen by sample size and that normality is examined separately in each group in grouped analyses; in hierarchical clustering and k-means the chart is now updated when only the chart option is changed; in exponential smoothing with automatic selection the header shows the selected model and seasonal type; in variance components, choosing a column that differs on every row as a fixed effect gives an explanatory warning instead of an error; event labels in competing risks follow the interface language; in the Survey tab an edited question now appears in the list, and the "Other" option and rating limits are kept when editing; the "Missing value" choice in Data > Encoding (fill with mode, mark as unknown, drop row) is now applied; the titles of violin, ridge and Q-Q plots and the percentage format in the sample size calculator follow the interface language; the Windows installer now upgrades a previous version without waiting for confirmation in silent mode, and an all-users installation defaults to Program Files; a department name was corrected in an English sample dataset.

---

## [2.1.0] — 17 October 2026 · **Eight New Analyses and SPSS/SAS-Level Options**

> Published under the same DOI registration as v1.0.0 (2026/18517).

MerQur 2.1 adds the analyses and options that a systematic comparison found in SPSS, SAS and R but missing in MerQur. Every new method was validated against R on independent datasets downloaded from the internet, and against the published examples of SAS and Stata where these exist.

Eight new analyses: PLS-SEM (partial least squares path modeling, with reliability, validity, HTMT and bootstrapped indirect effects), LOESS local regression, response surface regression (canonical and ridge analysis), k-nearest neighbors (KNN), age standardization and SMR, the unobserved components model (structural time series), Heckman sample selection and truncated regression, and point pattern analysis in the Map tab (Ripley's K/L, G/F/J, Clark-Evans and CSR envelopes).

Added to existing analyses: reference level selection, interaction terms in GLMM and GEE, group x time estimated marginal means with group comparisons at each time and a plot in mixed models; custom contrasts (L matrix) in LMM, GLMM, GEE, ANOVA, ANCOVA, logistic, count, IV and survey regression; jackknife, BRR, Fay and bootstrap replicate variance and supplied replicate weights in weighted survey analyses; panel unit root tests, SUR and 3SLS; Van der Waerden, Savage and scale tests; REGWQ, lack-of-fit, Breusch-Pagan/White and Chow tests; spectral windows, cross-spectrum, CLS/ULS estimation in ARIMA and VARX; survival (log-rank) power; monotone imputation and MNAR sensitivity analysis; kNN and kernel discriminant analysis; the parallel reliability model; WLS weight estimation and an overdispersion scale; axis, colour and zoom controls on charts; wide-to-long data reshaping and LaTeX table export.

Important: in weighted survey regression and survey logistic regression, Wald F tests, coefficient t tests and confidence intervals now use the same degrees of freedom as the R survey package (design df + 1 - number of coefficients); p values and confidence intervals in these analyses may differ slightly from the previous version. Elsewhere, the defaults of the new options leave earlier results unchanged.

Fixes: fully empty rows inside the data are now kept as observations when a file is loaded (only trailing empty rows are dropped, as in R) - n may change in multiple-response analyses; in survey bootstrap variance a diverging replicate is excluded and a warning is written; fixed an error in count regression when the offset column is also a predictor, an error when switching templates in path analysis, the "factor=level" syntax for numerically coded levels in custom contrasts, and the one-sided quadrat count test in point pattern analysis; robust regression now shows coefficient confidence intervals; undefined values are shown as "—" instead of "nan", and very small p values as "p < .001" instead of "p = 0.0000"; double rounding in Likert item statistics was removed; the GAM analysis is now named "Generalized Additive Model" (it was easily confused with Non-Linear Regression); points on map cluster maps are outlined and drawn on a light basemap for better visibility; dialog buttons and remaining labels follow the interface language.

The validation data for the new analyses have been added to the data package attached to this release.

---

## [2.0.0] — 12 October 2026 · **Validated Against R, SPSS and SAS**

> Published under the same DOI registration as v1.0.0 (2026/18517).

MerQur 2.0 is the validation release: all 133 analyses were recomputed with independent datasets downloaded from the internet and compared, option by option, with R, SPSS and SAS. The errors found were fixed, options that had no effect on the result now work, and the small differences that remain between programs are documented as differences in method definitions.

Important: some analyses may give results that differ from v1.0.26. The main ones are varimax/promax rotation in factor analysis (SPSS/SAS definition), the seasonal period of sub-hourly time series (e.g. 48 for 30-minute data), robust standard errors in GARCH models, the log-likelihood of the frailty model and the concordance index of Cox models, weighted survey analyses, REML estimation in mixed models, and STL decomposition. Ridge and Lasso now build the penalty grid from the data and warn when the selected value lies on the edge of the grid. We recommend re-running analyses made with the previous version before reporting them.

The datasets used in the validation are attached to this release, organised by analysis name, with the source URL and SHA-256 of every file: [MerQur-2.1.0-validation-datasets.zip](https://github.com/omerorucu/merqur/releases/download/v2.1.0/MerQur-2.1.0-validation-datasets.zip)

---

## [1.0.26] — 10 October 2026 · **New Accuracy and Display Fixes**

> Published under the same DOI registration as v1.0.0 (2026/18517).

The analyses in the Psychology-Sociology, Landscape Architecture and Forest Genetics sample packs were compared with R, SPSS and SAS, and the differences found were fixed. Log-linear analysis gains a frequency (count) column option. Fixes cover the ICC interval in the Bayesian hierarchical model, confidence intervals of variance components at the boundary, AIC in spatial models, the Kaplan-Meier median, and the parametric survival model with zero-length durations. Multinomial logistic regression now warns about complete separation. Quantile regression shows the intercept, and Moran's I reports the expected value, variance and z. Small coefficients and confidence intervals are printed with more digits. The event column in some sample datasets was corrected.

---

## [1.0.25] — 10 October 2026 · **Accuracy Fixes**

> Published under the same DOI registration as v1.0.0 (2026/18517).

All 130 analyses in the Medicine sample data pack were checked one by one against R, SPSS and SAS, and the differences found were fixed. Corrections cover the direction of Tukey pairwise comparisons, confidence-interval headings in ANOVA and regression tables, the exact Mann-Whitney p-value with tied data, canonical correlation tests, the Benzécri correction in multiple correspondence analysis, anti-image correlations, Tobit censoring, time ordering in repeated-measures models, the GEE AR(1) correlation, the log-logistic survival model, complex-survey outputs, Holt-Winters forecasts, trend analysis with a year column, propensity-score subclassification and GARCH estimation. Quantile regression now uses the quantiles you enter. The Cox regression sample dataset was replaced with more realistic survival data.

---

## [1.0.24] — 6 October 2026 · **macOS Startup Fix and New Sample Datasets**

> Published under the same DOI registration as v1.0.0 (2026/18517).

Fixed MerQur not opening on macOS after the licence agreement was accepted: settings are now
stored in the user data folder, which also stops settings from being reset after updates on
Windows. The sample data packs gain 15 field-specific datasets for the newer analyses. Some
confidence-interval labels in Turkish reports were corrected.

---

## [1.0.23] — 5 October 2026 · **Compact Interface and Accuracy Fixes**

> Published under the same DOI registration as v1.0.0 (2026/18517).

The interface is more compact: checkboxes, drop-down lists and text are smaller and
unnecessary scroll bars are gone. Overlapping parameters on the Map tab were fixed.
ANCOVA now uses Type III sums of squares by default, matching SPSS/SAS. Accuracy fixes
were made to mixed models, multiple imputation, Mann-Kendall and spatial neighbourhood
calculations; the chosen significance level is now honoured by more analyses.

---

## [1.0.22] — 5 October 2026 · **IRT, Latent Class, Econometrics and Analysis Scripts**

> Published under the same DOI registration as v1.0.0 (2026/18517).

New analyses: item response theory and Rasch, latent class and latent profile analysis,
panel data, instrumental variables, propensity scores and difference-in-differences,
VAR, cointegration and GARCH, decision trees and neural networks. Analyses can be saved
as scripts and re-run. The help document was updated in three languages. The new outputs
were validated against R.

---

## [1.0.21] — 5 October 2026 · **Meta-Analysis, Full SEM and Kriging**

> Published under the same DOI registration as v1.0.0 (2026/18517).

New analyses: meta-analysis, full structural equation modeling (with measurement
invariance and FIML) and variogram + kriging. Power analysis was extended to G*Power
level; error covariance structures were added to mixed models and multi-factor designs
to repeated-measures ANOVA. The new outputs were validated against R. The default method
of several analyses now matches SPSS, R and SAS; results of these analyses may differ
from the previous version, and the former methods remain available as options. The
upgrade installer was hardened.

---

## [1.0.20] — 5 October 2026 · **Professional Analysis Options Update**

> Published under the same DOI registration as v1.0.0 (2026/18517).

Many analysis options, assumption checks and outputs available in SPSS, R and SAS
were added; the new outputs were validated against R. Several calculation errors
were fixed, the regression crash in the English and Spanish interfaces was resolved,
and interface stability was improved.

---

## [1.0.19] — 4 October 2026 · **Statistical Accuracy Update**

> Published under the same copyright registration (2026/18517) as v1.0.0.

Analyses were cross-validated against IBM SPSS Statistics 27 and R 4.5, and the
calculation and reporting differences found were corrected. Maximum-likelihood
estimation (adaptive Gauss-Hermite) was added to generalized linear mixed models (GLMM).

---

## [1.0.18] — 28 September 2026 · **AI Interpreter + Multilingual Hardening**

> Published under the same copyright registration (2026/18517) as v1.0.0.

### ✨ New — AI Interpreter
You can now have a language model write the academic commentary in your report
output (Findings / Interpretation / Limitations). **It is OFF by default**; unless
you turn it on, MerQur runs entirely offline exactly as in previous versions.

- **Your raw data is never sent.** Only the already-computed statistical summary
  goes out (analysis name, n, variable names, values such as t/F/p/R²); the rows
  of your dataset, its cell values, file paths and figures are not sent.
- **Number verification.** Every number the model writes is checked automatically
  against the analysis output. If a value does not exist in the source, the whole
  commentary is rejected and MerQur's rule-based text is used instead. In other
  words the model performs no calculation; it only writes sentences around the
  numbers it is given.
- **Explicit consent.** On first use a dialog shows the complete content that
  would be sent; no request is made until you approve it.
- **Academic disclosure.** A sentence stating that the text was produced with
  language-model assistance is appended automatically to every AI-written
  commentary.
- **Providers:** Claude (Anthropic), NVIDIA NIM (free tier) and DeepSeek. You
  supply your own API key; it is kept in the operating system's credential vault,
  never in a plain-text file.
- Optional **variable-name masking** (V1, V2 …) for cases where the names
  themselves are sensitive.

- **Scope warning.** That the AI commentary is offered only to suggest ideas,
  that it does not replace scientific assessment or peer review, and that it must
  not be accepted as-is without checking, is stated explicitly in the consent
  dialog, at the end of the generated commentary, and in the help document.

### ✨ New — Preview Commentary
A button in the Report panel that shows the academic commentary for a single
selected card without generating the report. It reports which engine (AI /
rule-based) and which model wrote the text, and the text can be copied to the
clipboard.

### 🔧 Improved
- **Report progress indicator:** the bar was enlarged and a counter and status
  line added ("Writing AI commentary — 3 / 12 cards", then "Writing report file").
- **Model fallback chain:** if a model has been withdrawn or is saturated at the
  provider (404/410/503/timeout), the next model is tried automatically. Key and
  quota errors break the chain.
- **Refresh models** button: downloads the provider's current model list.
- Provider error messages were made intelligible; for example, when the Claude API
  balance is insufficient, instead of a raw error code you now see a notice
  explaining that a Claude.ai/Max subscription does not cover API usage.
- Settings keys with no counterpart in the settings panel are now preserved when
  settings are saved.

### 🌍 Multilingual — comprehensive hardening
Turkish text had been reported as appearing here and there in the English and
Spanish interfaces. In this version the **entire** application was scanned and
every user-visible Turkish remnant was removed.

- **Analysis help texts:** the ⓘ description (purpose / assumptions /
  interpretation) of 39 analyses came out in Turkish in the English and Spanish
  interfaces — 117 paragraphs translated.
- **Analysis output:** table headers, provenance lines, report body and figure
  labels.
- **Error and warning messages:** 227 message patterns carried into all three
  languages.
- **Interface:** the whole of the Data, Analyze, Map, Report and Tools tabs; the
  data-preparation dialogs (Missing Values, Transform, Add Column, Find/Replace,
  Column Summary, Composite Score, Import Photos).
- **Report output:** Excel sheet names, PDF/DOCX/HTML headings and — most
  importantly — **the entire academic commentary** (Findings / Interpretation /
  Limitations). Previously an English report could contain a fully Turkish
  academic paragraph.
- **Map:** hotspot and LISA legends, spatial-analysis warnings.

> The Turkish interface is unchanged. Turkish values in **your own data** (column
> names, category labels) are never translated — ordinal-variable detection and
> identifier-column heuristics rely on those values, so they were deliberately
> left alone.

### 🐞 Fixed
- The ⓘ help text of **CFA / SEM** did not appear in any language.
- The **Canonical Correlation (CCA)** frequency table did not merge correctly in
  the English and Spanish interfaces.
- Changing the interface language **after** running an analysis caused Anomaly
  Detection, Crossed Random Mixed Model and Variable Clustering to fail; the
  Ridge/Lasso coefficient plot was affected for the same reason.
- In the **GAM**, **Discriminant** and **Robust Regression** panels a choice made
  in a drop-down was not recognised in the English/Spanish interface and silently
  fell back to the default.
- Two crashes were fixed: one in report export and one in the Add Column dialog.

### 📄 Documentation
- An **AI Interpreter Guide** was added to the Help menu (TR/EN/ES): where to
  obtain an API key, approximate cost, step-by-step setup, troubleshooting.

---

## [1.0.17] — 22 August 2026 · **Critical Startup Crash Fix**

> Published under the same copyright registration (2026/18517) as v1.0.0.

### 🐞 Fixed — the application could crash on startup
During the multilingual interface work in v1.0.16, some translation calls in the
main window had been bound to the wrong name; as a result the application failed
to start with `name '_t' is not defined`, notably when the **recent-projects list
was empty** (first launch on a clean install). Every affected point was fixed;
startup and menu construction are sound again.

## [1.0.16] — 21 August 2026 · **English Edition Improvements**

> Published under the same copyright registration (2026/18517) as v1.0.0.

The English edition was reviewed end to end for international users.

### ✨ Improved — English is now the default language
- **The application now always starts in English**, including the licence
  agreement (EULA) acceptance screen; users can switch to Turkish or Spanish from
  Settings whenever they wish. (The default was moved to English at three separate
  layers: the application setting, the i18n start-up language, and the EULA
  dialog.)

### 🐞 Fixed — Turkish text remaining in the interface
- The **search box** in the Data panel appeared in Turkish in English mode; fixed.
- About 90 hard-coded Turkish strings in dialogs and panels were made multilingual
  (TR/EN/ES): the agreement window, the update dialog, the column/transform/
  missing-value tools, the advisor panel, the multiple-choice panel and the
  general buttons (Close / Clear / Add / Delete / Apply / Copy / Undo …).
- Hidden leaks caused by Turkish words without special characters were scanned;
  no untranslated text remains in the interface (the three language catalogues
  match exactly).

## [1.0.15] — 2 August 2026 · **Multilingual Interface Fixes + LMM Stability**

> Published under the same copyright registration (2026/18517) as v1.0.0.

### 🐞 Fixed — analyses broken in the English/Spanish interface
The "no selection" placeholder in drop-down lists is translated
(`(yok)` → `(none)` → `(ninguno)`), but the code compared against the fixed
Turkish string; the placeholder was taken for a real column name and the analysis
failed:

- **LMM** → `Random slope '(none - intercept only)' not in data`
- **Weighted Mean / Frequency / Total / Regression / Logistic** →
  `Cluster/PSU column not found: '(none)'`
- Also **VARCOMP** nested factor, **Competing Risks** group,
  **Poisson/NegBin** offset, **Survey-PHREG** weight/cluster/stratum,
  **Conditional Logit** alternative column, **Path Analysis** template selection.

A single language-independent check was added; the Turkish interface was not
affected and its behaviour is unchanged.

### 🐞 Fixed — LMM "Singular matrix" error
The mixed-model optimizer was pinned to `lbfgs`; when the random-effects
covariance approached singularity the analysis would not run at all. Now
`lbfgs → bfgs → powell` are tried in turn; the same model converges without
trouble under the other optimizers.

### 🔀 Changed — where Discriminant Analysis lives
Although LDA/QDA is a classification method, it sat under **Advanced** in the
sidebar. It was moved to the **Classification** category, after Gradient Boosting.
The total number of analyses is unchanged (110).

---

## [1.0.14] — 28 June 2026 · **Professional Parameter Panel + Advanced Output + i18n Cleanup**

> Published under the same copyright registration (2026/18517) as v1.0.0. Existing
> users are directed to the new installer via **Help → Check for Updates**.

### ✨ New — every analysis parameter is now under user control
SPSS/JASP style, through a common "Advanced Parameters" framework:
- **t-tests (one-sample/independent/paired):** hypothesis direction, Welch/Student,
  Hedges g / Glass Δ / CLES / d_av, confidence interval for the effect size,
  Shapiro/K-S/Levene/Bartlett, descriptives, bootstrap CI.
- **ANOVA family:** one-way (Welch, ω²/ε²), two-way (SS I/II/III, post-hoc,
  η²ₚ/η²/ω², cell/marginal means), **ANCOVA** (SS type, homogeneity of slopes,
  EMM post-hoc), **MANOVA** (reference test, Box's M, univariate follow-up),
  **repeated measures** (Greenhouse-Geisser, Mauchly, generalised η², post-hoc).
- **Non-parametric:** Mann-Whitney (direction/continuity/method/CLES), Wilcoxon
  (zero_method), Kruskal (ε² + Dunn post-hoc), Friedman (pairwise Wilcoxon
  post-hoc).
- **Correlation:** p-value, direction and p-adjustment (Bonferroni/Holm/FDR) for
  all three methods, plus CI for r.
- **Categorical:** chi-square (Yates, G-test, φ/C, expected values, standardised
  residuals).
- **Regression:** linear (robust SE HC0-3, standardised β), logistic
  (Cox-Snell/Nagelkerke, classification/AUC, Hosmer-Lemeshow, VIF), Ridge/Lasso
  (automatic α by cross-validation).
- **Advanced output:** Cox proportional-hazards (Schoenfeld) test, LMM Nakagawa
  marginal/conditional R², Probit classification metrics.

### 🔧 Fixes
- All remaining hard-coded Turkish labels in the English/Spanish interface were
  removed: provenance lines ("Group"/"Target"/"Tested μ"), confidence-interval
  labels ("%95 GA" → "95% CI"), form labels (37) and drop-down items
  ("Automatic"/"None" etc.). The three languages are in sync (~4,408 keys).
- An "Advanced Parameters" description was added to the dataset packs for every
  analysis.

### 🔄 Update
This installer removes the previous version automatically and installs v1.0.14
into the same directory; your settings, projects and data are preserved.

---

## [1.0.13] — 25 June 2026 · **Two New Analyses: Descriptives by Group + Mixed-Design ANOVA**

> Published under the same copyright registration (2026/18517) as v1.0.0. Existing
> users are directed to the new installer via **Help → Check for Updates**.

### ✨ New
- **Descriptive statistics by group (SPSS "Split File" logic).** An optional
  **"By group (Split-File)"** selector was added to the Descriptive Statistics
  analysis: when a categorical variable is chosen, all descriptives of the numeric
  variable (mean, SD, median, quartiles, skewness/kurtosis, confidence interval)
  are computed separately for each group in a single table, and a comparative box
  plot across groups is produced. The confidence level (90%/95%/99%) is adjustable.
- **Mixed-Design ANOVA (Split-Plot).** A new analysis for mixed designs with one
  between-subjects factor (e.g. experiment/control) and one within-subjects factor
  (e.g. pre-test/post-test/follow-up). It reports three effects: the
  between-groups main effect, the within-subjects main effect and the
  **group × time interaction**. The sphericity (Mauchly) test runs automatically;
  on violation, Greenhouse-Geisser corrected p and partial eta-squared (ηp²)
  effect sizes are given. This is the standard analysis for pre-test/post-test
  experiment-control designs in education and psychology.

### 🔧 Fixes
- Turkish phrases remaining in the English/Spanish interface for the two new
  analyses were removed; result text, provenance, table headers, the ⓘ
  description and figure titles are synchronised across the three languages.

### 🔄 Update
This installer removes the previous version automatically and installs v1.0.13
into the same directory; your settings, projects and data are preserved.

---

## [1.0.12] — 24 June 2026 · **Confidence Level Rolled Out + Stability**

> Published under the same copyright registration (2026/18517) as v1.0.0. Existing
> users are directed to the new installer via **Help → Check for Updates**.

### ✨ New
- **Adjustable Confidence Level (90% / 95% / 99% / Custom) rolled out to ~67
  analyses.** The selector, previously present in 10 parametric tests, is now
  available in most analyses that produce a confidence or credible interval:
  - **Regression:** Logistic (odds-ratio CI), Probit, Tobit, Log-Linear,
    Poisson/Negative Binomial, Multinomial, Ordinal, Conditional Logit, Quantile,
    Robust, Non-linear, Bayesian Linear.
  - **Mixed/Survey:** LMM, GEE, GLMM, Weighted (Survey) Regression/Logistic.
  - **Survival:** Cox, Kaplan-Meier, Parametric (AFT), Competing Risks,
    Frailty-Cox, Survey-PHREG, Interval-Censored, Time-Dependent Cox.
  - **Categorical:** CMH, Fisher (OR), Cohen's Kappa, Chi-Square Independence
    (2×2 OR), McNemar.
  - **Time series:** ARIMA, Mann-Kendall/Sen, Exponential Smoothing (forecast band).
  - **Other:** Bland-Altman, Bootstrap CI, Effect Size, Binomial, CFA/Path
    Analysis, Canonical Correlation, Nested/Crossed LMM, Cronbach's α, confusion
    matrix metrics, Sign/Permutation tests, Mann-Whitney/Wilcoxon
    (Hodges-Lehmann), Cross Tabulation, Descriptive Statistics, Multiple
    Imputation, Likert, Bayesian Correlation.

### 🐛 Fixes
- **Silent crash fixed** — running an analysis and then importing new data
  (particularly while on the Statistics tab) could close the application without
  an error. Rebuilding the analysis-output history was made safe; data reload and
  tab-switch stability were improved as well.

### 🔄 Update
This installer removes the previous version of MerQur automatically and installs
v1.0.12 into the same directory. Your settings, projects and data are preserved.

---

## [1.0.11] — 23 June 2026 · **Confidence Level and Multiple-Response Improvements**

> Published under the same copyright registration (2026/18517) as v1.0.0. Existing
> users are directed to the new installer via **Help → Check for Updates**.

### ✨ New
- **Confidence Level (adjustable confidence interval)** — selectable in 10
  hypothesis/regression panels; the confidence interval (90%/95%/99%) in result
  tables and figures is computed and labelled accordingly.
- **Manual Multiple-Response (MR) set definition** — columns already split in
  Excel (e.g. `Q10_1 … Q10_5`) can be declared directly to MerQur as a
  multiple-response set (raw counts or 0/1 binary form).

### 🐛 Fixes
- **Multiple-choice parsing** — separator selection was made deterministic (a
  wrong separator is now prevented), automatic question-number detection was
  improved, orphan helper columns are now cleaned up, and the low-frequency option
  threshold was made sensible.
- **Multiple-Response frequency chart** — switched to a single-colour palette (the
  two-colour leader highlight was removed).
- **Language-pack loading** — an old local language pack left behind by the
  updater could display new interface/result strings as raw keys; the bundled pack
  now fills in missing keys in all cases (layer merging).
- **Dark-theme readability** — the highlight colours in the multiple-choice column
  lists (manual/automatic/applied) now use light tones that remain readable on a
  dark background.
- **Interface** — several layout warnings and a stuck window reference were fixed.

### 🔄 Update
This installer removes the previous version of MerQur automatically and installs
v1.0.11 into the same directory. Your settings, projects and data are preserved.

---

## [1.0.9] — 12 June 2026 · **Improvements and Simplification**

> Published under the same copyright registration (2026/18517) as v1.0.0. Existing
> users are directed to the new installer via **Help → Check for Updates**.

### 🐛 Fixes
- **Bayesian Non-linear Regression** — numerical stability (overflow in
  logistic/exponential models eliminated, robust convergence from data-derived
  starting values).
- **Conditional Logit (Choice Model)** — coefficients collapsing to zero, and the
  accompanying warning, with large-scale predictors (price/income/distance) were
  fixed (feature scaling).
- **Conditional Logistic Regression** — the convergence warning was suppressed and
  the estimates are stable.

### ✨ Improvements
- **Plainer analysis descriptions** — the description texts were simplified.
- **Data loading** — the column-suggestion window shown on load was removed; the
  same detection is already available in the right-click menu.
- **Info icon (ⓘ)** — moved to the left of the analysis name, so the title row no
  longer requires scrolling.
- **Project file extension** — now `.mqr` (existing `.merqur` files still open).
- **Multilingual interface** — result texts, tables, tooltips and figures are in
  full sync across TR/EN/ES.

---

## [1.0.8] — 8 June 2026 · **Stability and Improvements**

> Published under the same copyright registration (2026/18517) as v1.0.0. Existing
> users are directed to the new installer via **Help → Check for Updates**.

### 🐛 Fixes
- **Startup stability** — the splash screen freezing at "Ready." without the
  interface appearing was fixed (window presentation moved into the event loop,
  plus a watchdog).
- **Canonical Correlation (CCA)** — Y variables are now added by selection just
  like X; the analysis works properly (previously it did not run because Y could
  not be read).
- **Mixed Models (LMM/GLMM/GEE/Bayesian Hierarchical)** — categorical variables
  can now be chosen in the fixed-effects list as well.
- **Gradient Boosting** — falls back to scikit-learn automatically when XGBoost is
  absent (the "Cannot find XGBoost Library" error is gone).
- **Nested LMM** — variance-table labels follow the selected variable names
  (instead of the former fixed Replication/Population/Family).
- **Data table** — columns whose values are all integers are displayed without
  decimals (397.00 → 397).
- **GLM table** — the empty "equation" column in Poisson/ordinal regression is
  hidden.

### 📦 New Sample Packs
- **Infectious Diseases** — an infection-themed dataset for every analysis (TR/EN).
- **Landscape — Cochran's Q** — a new sample dataset in multiple-choice format.

---

## [1.0.6] — 2 June 2026 · **Fully Multilingual Interface + Checkbox Variable Selection**

> Multilingual-interface completion update. Published under the same copyright
> registration (2026/18517) as v1.0.0. Existing users are directed to the new
> installer via **Help → Check for Updates**.

### 🌍 Fully Multilingual Interface (TR / EN / ES)

- Hard-coded Turkish labels in **89 analysis panels** were moved into the i18n key
  system. Users working in EN/ES now see form labels, drop-down options, result
  text headings and test names in the language they have selected.
- **~256 new keys × 3 languages = ~768 translation entries** were added:
  - **Form labels** (`form_*`): 135+ keys
  - **Result formatter** (`stats_*`): TEST / Statistic / p-value / df /
    Effect size / 95% CI / GROUP STATS / ANOVA TABLE / POST-HOC / DECISION / H₀
  - **Test names** (`test_*`): 17 names (Independent t-Test, Chi-Square Test of
    Independence, MANOVA Wilks' Lambda, etc.)
  - **Effect size** (`es_*`): Small / Medium / Large / Weak / Strong
  - **Cohen's Kappa** (`kappa_*`): agreement quality (poor → excellent) plus
    weighting type (none / linear / quadratic)
  - **Drop-down options**: Listwise/Pairwise, Type I/III SS, Random/Fixed,
    Ward/Complete/Average/Single, k-means++, Varimax, Bayesian modes,
    Pearson/Spearman/Kendall, etc.
  - **VariableSelector widget**: All/Clear/Profile + count + dialog
  - **Sidebar**: the analysis names of 8 Advanced categories (VARCOMP, Bayesian
    t/Correlation/ANOVA/Hierarchical, SAR/Error/GWR)
  - **Help → Licence Agreement** menu item

### ✅ Checkbox-Based Variable Selection

Multiple variables are now selected by **clicking checkboxes** instead of typing a
comma-separated list:

- **MANOVA** — dependent variables are now a checkbox list
- **Spatial Error Model (SAR Error)** — independent variables
- **Spatial Lag Model (SAR Lag)** — independent variables
- **GWR (Geographically Weighted Regression)** — independent variables
- **Hierarchical Bayesian Regression** — independent variables

With **Select All / Clear / Save Profile** buttons for fast work.

### 🐛 Fixes

- **Leftovers from a previous analysis are cleared when a new file is opened:**
  maps, figures and result texts produced from the previous file are deleted as
  soon as a new file is opened; worker threads are stopped; the method drop-down
  and the parameter form are reset.
- **Hierarchical Bayesian Regression — TypeError:** duplicate column names crashed
  the analysis (`arg must be a list, tuple, 1-d array, or Series`); column
  selection now filters duplicate names.

---

## [1.0.5] — 28 May 2026 · **Graphical Output Expansion + Multilingual Figures**

> Visualisation-focused update. Published under the same copyright registration
> (2026/18517) as v1.0.0. Existing users are directed to the new installer via
> **Help → Check for Updates**.

### 🆕 Analyses That Gained Figures (Chart tab)

- **Hierarchical Clustering** now draws a **dendrogram** (leaf labels = cultivar/ID
  names, Ward-coloured clusters).
- **Figures were added to 27 analyses** that previously had none:
  - **Group comparison (boxplot/interaction/profile)**: Independent/Paired/
    One-sample t-test, One-/Two-Way ANOVA, Repeated Measures ANOVA, Mann-Whitney,
    Kruskal-Wallis, Wilcoxon, Friedman, MANOVA.
  - **Categorical (bar)**: Chi-Square Independence, Chi-Square Goodness of Fit,
    Cross Tabulation.
  - **Ordination (2D scatter/biplot)**: MDS, UMAP, Correspondence, Discriminant.
  - **Regression**: Multiple Linear (residual plot), Logistic (probability
    distribution).
  - **Machine Learning**: Random Forest & Gradient Boosting (variable importance).
  - **Time series**: Time Series & STL (decomposition), ARIMA & Holt-Winters
    (forecast + 95% CI), Mann-Kendall (Sen's slope).

### 🌍 Multilingual Figures (TR / EN / ES)

- **All figure labels** (title, axes, legend, annotation) are now translated
  according to the selected interface language — both the newly added figures and
  all existing ones (PCA, Kaplan-Meier, ROC, Correlation, etc.). About 175 new keys
  were added to the language packs.

### 🐛 Fixes

- **Map (Map tab):** KDE/Hotspot maps now fill the screen; the legend and scale bar
  are visible on first run without scrolling (folium full-page render + full-height
  CSS).
- **Figure layout:** the "Tight layout not applied" warning on colorbar/multi-panel
  figures was eliminated (switched to constrained_layout).
- **Descriptive Statistics:** "Run" now shows the selected variable (it previously
  always reverted to the first variable).

---

## [1.0.4] — 21 May 2026 · **Import from Geotagged Photos**

> Feature update. Published under the same copyright registration (2026/18517) as
> v1.0.0. Existing users are directed to the new installer via **Help → Check for
> Updates**.

### 🆕 Import from Geotagged Photos (New Feature)

- **File → 📷 Import from Geotagged Photos…** (Ctrl+Shift+I).
- Pick a folder (subfolder scanning optional) — MerQur reads the EXIF + GPS
  metadata of every supported image file (JPG/JPEG/TIF/TIFF/HEIC/HEIF/PNG/WEBP)
  and turns it into a single table.
- The 22 columns produced: `foto_adi` (photo name), `dosya_yolu` (file path),
  `dosya_boyutu_kb` (size), `genislik_px`, `yukseklik_px` (width/height),
  `cekim_zamani` (DateTimeOriginal), `lat`, `lon`, `yukseklik_m` (altitude),
  `yon_derece` (GPSImgDirection), `hiz_kmh` (speed), `kamera_uretici`,
  `kamera_model`, `lens_model`, `focal_length_mm`, `apertur_f`, `pozlama_sn`
  (exposure), `iso`, `flash`, `beyaz_dengesi` (white balance), `geotag_var`
  (binary).
- DMS → decimal-degree GPS conversion; S/W reference → negative value.
- Capture time as an ISO 8601 datetime; speed converted to KPH automatically.
- A progress bar (16 px, petrol green) with the file name during the scan.
- Summary box: counts with/without GPS, camera-model distribution, date range,
  folder path.
- After import the DataFrame flows automatically into the Data/Analyze/Map panels;
  **lat/lon are detected automatically**, and KDE / Hotspot / Moran's I / vector
  layer analyses can be run directly on the Map tab.
- Full i18n (TR/EN/ES) — 5 new keys per language.

### 🐛 Fixes

- The urllib3/chardet version-mismatch warning from the `requests` library
  (RequestsDependencyWarning) is suppressed in main.py — no more harmless warning
  message at startup.

### 📥 Downloads

| File | Size |
|---|---|
| `MerQur-1.0.4-windows-x64-Setup.exe` | ~315 MB |
| `MerQur-1.0.4-windows-x64.zip` | ~467 MB |

---

## [1.0.3] — 19 May 2026 · **Vector Layers + UX & Bug Hotfix Update**

> Maintenance + feature update. Published under the same copyright registration
> (2026/18517) as v1.0.0. Existing users are directed to the new installer via
> **Help → Check for Updates**.

### 🆕 Vector Layers (New Feature)

- **SHP / KML / KMZ / GPKG / GeoJSON** overlay support on the Map tab. The
  researcher can drape a study-area boundary, points of interest or stream lines
  over analyses such as KDE / Hotspot / DBSCAN / Moran's I.
- A compact card per layer: ☑ show · name (inline edit) · 🎨 colour swatch ·
  🗑 delete · ◐ Filled (polygon; the boundary line is always visible) · ☑ Legend.
- Automatic **CRS transformation** (EPSG:4326 / WGS84) — KMZ is unzipped
  automatically.
- JS injection supporting both folium's **standalone HTML** and **iframe srcdoc**
  output (folium's quirky dual format).
- Legend stack: vector (top right) + analysis (below the vector) in a vertical
  stack.

### 🔧 UI / UX Fixes

- **Map tab toolbar**: the Run, Save Map and PNG buttons were moved from the left
  panel to the map's top toolbar (right-aligned, consistent with the other
  analysis tabs). More room in the left panel.
- **Left panel splitter**: min 280, max 560, default 340 px — the user can widen it
  with the splitter handle.
- **Analysis Assistant** = `data_welcome_dialog` (the card-based BRIEFING dialog
  added in v1.0.2). The old AdvisorPanel's sequential auto-runner behaviour was
  removed; it now only **suggests** and explains what each analysis is for, with no
  automatic execution. Both the automatic route (on data load) and the manual one
  (Tools → Calculators → 🎯 Analysis Assistant) open the same dialog.
- **ID column filter**: columns such as `ogrenci_id` are NOT suggested as analysis
  variables; auto-excluded columns are shown in an info banner.
- **Badge "Information"** (previously "BRIEFING").
- **"Don't show again"** wording clarified: "Do not open automatically when data is
  loaded (you can still open it from Tools → Analysis Assistant)".
- **🔍 Find/Replace** (Data tab toolbar): 3 modes (Contains/Whole cell/Regex),
  case-sensitivity option, all/selected column scope, with undo support.

### 🐛 Critical Bug Fixes

- **Map pan-cursor wheel-zoom regression**: after a mouse-wheel zoom the pan/grab
  cursor stayed stuck across all tabs. **`_override_poll_timer`** (200 ms) polls
  QGuiApplication.mouseButtons() — on NoButton, pan-type shapes are popped from the
  overrideCursor stack while Wait/Busy (the analysis hourglass) is preserved.
  `_cursor_enforce_timer.stop` was REMOVED — the timer runs continuously.
- **Data welcome dialog `t` shadow bug**: the loop variable in
  `for t in column_types.values()` shadowed the i18n `t()` function → TypeError
  silently caught → the dialog never opened. The loop variable was renamed to `ty`.
- **Settings migration**: a `_v103b_migrated_welcome` flag flips existing users'
  `show_data_welcome=False` to True once.

### 🌓 Dark Mode + Q1 Figure Hygiene

- **Hard-coded white backgrounds** (log panel, info popover, analysis card) became
  theme-aware via `palette(base)` + `palette(text)`.
- **Matplotlib figures always use the academic theme** (even when the GUI is dark).
  Because figures are embedded in reports and publications, they follow the Q1
  standard (white background, academic colour palette, thin grey grid).
  `apply_dark_theme()` is no longer called for matplotlib.

### 📥 Downloads

| File | Size |
|---|---|
| `MerQur-1.0.3-windows-x64-Setup.exe` | ~342 MB |
| `MerQur-1.0.3-windows-x64.zip` | ~515 MB |

---

## [1.0.2] — 18 May 2026 · **Bayesian + Spatial Regression + SEM Update**

> Feature update. Published under the same copyright registration (2026/18517) as
> v1.0.0. Existing users are directed to the new installer via **Help → Check for
> Updates**.

### 🆕 8 New Advanced Analyses

**The Bayesian quartet** (NO PyMC dependency — pingouin + Empirical Bayes):

- **Bayesian t-Test (BEST)** — the Bayesian counterpart of the one-sample/
  independent/paired t-test. JZS Cauchy prior, **BF₁₀** plus an 8-band Jeffreys
  interpretation-scale figure. Mode-aware form (Group / 2nd measurement / μ₀ fields
  enable/disable automatically).
- **Bayesian Correlation** — reports Pearson/Spearman/Kendall correlation with
  BF₁₀; direct evidence for "relationship present / absent".
- **Bayesian ANOVA** — pingouin `bayesfactor_anova` + BIC fallback for one-way and
  two-way (including interaction) ANOVA; a horizontal BF bar chart per effect.
- **Hierarchical Bayesian Regression** — statsmodels `MixedLM` + Empirical Bayes
  BLUP posteriors + BIC-based Bayes Factor (LMM vs OLS). A **caterpillar plot** of
  the group random intercepts with ±95% credible intervals.

**The spatial regression trio** (libpysal + spreg + mgwr):

- **SAR (Spatial Autoregressive Lag)** — `Y = ρWY + Xβ + ε`. KNN / DistanceBand
  neighbourhood matrices; spreg `ML_Lag`. Coefficient forest plot plus a ρ report.
- **Spatial Error Model** — `Y = Xβ + u, u = λWu + ε`. spreg `ML_Error`, with the
  λ spatial-error parameter.
- **GWR (Geographically Weighted Regression)** — mgwr `Sel_BW` AICc-optimal
  bandwidth plus local coefficient estimation. A spatial scatter map of local R²,
  and a min/Q25/median/Q75/max table with the percentage significant for each
  coefficient.

**CFA → SEM extension**:

- The CFA panel now accepts an optional **structural path** field
  (`"F2 ~ F1; F3 ~ F1 + F2"`). Left empty it is the classical measurement model
  (CFA); filled in it becomes a **full SEM** (measurement + structural). The semopy
  output parses latent~latent rows as structural paths.

### 🎨 Data Welcome Dialog (New)

- A modal welcome with a **"BRIEFING"** badge when the user loads a dataset. Based
  on column types (numeric / binary / categorical / datetime / geo), suitable
  analysis suggestions are laid out as cards: **icon · title · reason · example
  column roles (Group/Value/Target/Lat-Lon/…) · "Analyze → …" path**.
- Covers 13 analysis types: Descriptives, Normality, Correlation, Bayesian
  Correlation, t-Test, Bayesian t-Test, ANOVA, Chi-Square, Regression, Time Series,
  Spatial, Spatial Regression, Hierarchical Bayesian / LMM.
- The "Don't show again" preference is written to `settings.json`.
- Full **i18n**: TR/EN/ES (`welcome_*` keys, via t()).

### 🏷 Tab Renaming

- **"İstatistik" → "Analiz"** (TR), **"Statistics" → "Analyze"** (EN),
  **"Estadística" → "Analizar"** (ES). Consistent with the *Analyze* menu of
  SPSS/JASP/jamovi; a shorter name that also covers modern model classes such as
  Bayesian / SEM / Spatial Regression.

### 🐛 Bug Fixes (leaks from v1.0.1)

- Empty chart tab: 7 new ASCII_TYPEs in the `TAB_AVAILABILITY` filter; Turkish→ASCII
  mappings added to `_ANALYSIS_TYPE_MAP`; a delayed
  `QTimer.singleShot(50, canvas.draw)` redraw after Qt tab switching;
  `ax.set_facecolor("white")` to fix dark-mode contrast.
- BF₁₀ format overflow: a **scientific notation** threshold for `>1e6` or `<1e-6`;
  the old raw `200+ digit` astronomical float output was removed.
- VARCOMP nested model spec: thanks to the outer-as-dummy + nested ID chaining
  approach all factors sit under `vc_formula`, improving identifiability.

### 📦 Dependencies

- **Added**: `spreg` 1.9.0 (~5 MB), `mgwr` 2.2.1 (~10 MB).
- **Already in use**: `pingouin` (Bayesian BF), `semopy` (SEM), `libpysal` (spatial
  weights), `statsmodels.MixedLM` (Hierarchical Bayes).
- **NO PyMC** — an Empirical Bayes / BIC approach is used for Hierarchical
  Bayesian; ~500 MB saved in the bundle.

### 📥 Downloads

| File | Size |
|---|---|
| `MerQur-1.0.2-windows-x64-Setup.exe` | 342 MB |
| `MerQur-1.0.2-windows-x64.zip` | 515 MB |

---

## [1.0.1] — 15 May 2026 · **VARCOMP + Dark Theme Update**

> Maintenance and feature update. Published under the same copyright registration
> (2026/18517) as v1.0.0. Existing users are directed to the new installer via
> **Help → Check for Updates**.

### 🆕 New Analysis

- **VARCOMP (Variance Components Analysis)** — the Python equivalent of SAS
  *PROC VARCOMP*. A dynamic N-factor form (unlimited factors via the **"+ Add
  Factor"** button), a **nested / crossed** choice per factor, cumulative nested ID
  chaining, **a separate ICC for each component** plus heritability (h²)
  interpretation, and automatic diagnostic notes (singular fit, insufficient
  levels, confounding warning).

### 🐛 Critical VARCOMP / Mixed Model Fixes

- Fixed the problem where the `statsmodels` `lbfgs` optimizer returned `llf=inf` at
  the boundary and drove the result to zero (cascade: `bfgs` → `cg`).
- Fixed outer-factor variance **sticking at the 0 boundary** in multi-factor models
  (*dummy-outer strategy*) — all factors are now under vcomp, improving
  identifiability.

### 🌓 Dark Theme

- A full palette-based **dark theme** — switched on from Settings and hot-reloaded
  the moment it is enabled (no restart needed).
- The Survey Designer, the Statistics category sidebar, the Licence Agreement
  dialog and the Data tab toolbar are all theme-aware (they switch between
  light/dark automatically via `palette()`).
- Splash freeze fix: when the theme was changed and saved, the application used to
  hang at **"preparing…"** — resolved by extracting the `core/theme.py` module from
  `main.py`.

### 📋 Licence Agreement (EULA)

- A **modal EULA dialog** on first launch — the application will not open until it
  is accepted. Acceptance is written to `settings.json`; it is requested again on a
  version bump. Read-only viewing via the **Help menu**.

### ⏳ Modal Progress for Long Analyses

- **`gui/analysis_runner.py`** — a QThread-based worker plus a modal progress
  window for long analyses such as VARCOMP/LMM/GLMM. The UI no longer blocks, and
  a **cancel** button is supported. The Windows "MerQur is not responding" warning
  is gone.

### 📊 Data Tab Improvements

- A quick-action toolbar with 10 buttons: 🔍 Search, 📊 Column Summary, 🏷 Encode,
  🔗 Merge, ❌ Manage Missing, 🔄 Transform, 📤 Export, ➕ Add Column,
  🗑 Delete Column, ↶ Undo, ↷ Redo.
- **20-step undo / redo** (Ctrl+Z / Ctrl+Y) — `core/undo_redo.py`.
- A **continuous / discrete** numeric sub-type distinction plus per-column
  adjustable decimal precision.
- Discrete numeric columns (coded group IDs such as `okul_no = 1,2,3 …`) can now be
  chosen as random factors for **VARCOMP / LMM / Crossed LMM / Nested LMM**.

### 🗃 New Sample Data

- **`varcomp_orman_genetik_5faktor.xlsx`** — a 5-factor forest-breeding
  provenance/family trial: 6 sites × 5 populations × 30 families × 3 blocks ×
  3 individuals = 1,620 observations. The true variance components can be estimated
  correctly with VARCOMP (verified as test data).

### 🌐 Website

- The home-page badge was updated to **Version 1.0.1** (the DOI attribution keeps
  Version 1.0.0 as the baseline — the registered version).
- The `/indir/` (download) page is current with the v1.0.1 Setup.exe + ZIP links.
- A comprehensive analysis page was added for VARCOMP:
  `/bilim-dallari/ziraat-orman-su-urunleri/100-varcomp-varyans-bilesenleri/`.
- Acknowledgements were added to the home-page thanks band for the **SDÜ Rectorate**
  and the **Department of Information Technology**, together with the development
  tools **Python ecosystem + Visual Studio Code + Anthropic Claude Code**.

---

## [1.0.0] — 11 May 2026 · **Official SDÜ Launch Release**

> **MerQur** was officially published for the first time, hosted by **Süleyman
> Demirel University**. It is protected by **copyright registration no. 2026/18517**
> of the Republic of Türkiye Ministry of Culture and Tourism.
> Official address: **https://merqur.sdu.edu.tr**

---

### 🎯 101 Statistical Analyses

A complete set covering the basic and advanced statistical needs of academic
research:

- **Descriptive + Parametric** (13) — Descriptives, Normality, One-sample/
  Independent/Paired t-test, One-/Two-Way ANOVA, Repeated Measures ANOVA, MANOVA,
  ANCOVA, Bootstrap CI, Permutation, Multiple Comparison
- **Non-parametric** (7) — Mann-Whitney U, Wilcoxon, Kruskal-Wallis, Friedman,
  Binomial, Sign, Runs
- **Categorical** (12) — Chi-Square independence/goodness of fit, Fisher Exact,
  McNemar, Cohen's Kappa, CMH, Log-Linear, Cross Tabulation, MR Frequency,
  MR×Categorical, MR×MR, Cochran's Q
- **Correlation + Multivariate** (6) — Pearson/Spearman/Kendall, Bland-Altman,
  Effect Size, Canonical Correlation (CCA), Correspondence Analysis, VARCLUS
- **Regression** (12) — Multiple Linear, Logistic, Poisson, Multinomial, Ordinal,
  PLS, Probit, Tobit, Bayesian Linear, Non-linear, Ridge, LASSO
- **Mediation + Mixed Models** (9) — Mediation, Path Analysis, LMM, **Nested LMM**,
  **Crossed LMM**, Multiple Imputation, GEE, GLMM, Elastic Net, Robust, Quantile
- **Classification + Clustering** (13) — ROC, TSS, Confusion Matrix, Random Forest,
  SVM, Gradient Boosting, K-Means, Hierarchical, DBSCAN, PCA, t-SNE, MDS, UMAP
- **Reliability + Scale** (5) — Cronbach's α, Likert, EFA, ICC, CFA
- **Survey (Complex Sampling)** (5) — Means, Frequency, Total, Regression, Logistic
- **Modern + Survival** (11) — GAM, Discriminant, Conditional Logit, Kaplan-Meier,
  Cox, Parametric AFT, Competing Risks, Time-Dependent Cox, Survey-PHREG,
  Interval-Censored, Frailty Cox
- **Time Series + Anomaly** (6) — Descriptives, STL, ARIMA, ETS, Mann-Kendall + Sen,
  Anomaly Detection

### 🗺 5 Spatial Analyses (Map tab)

- **KDE Density Map** — automatic gradient legend, hotspot display
- **Hexbin Density** — hexagonal-grid density map
- **DBSCAN Spatial Clustering** — geographic density clusters with noise separation
- **Hotspot (Getis-Ord G\*)** — statistical hot/cold spot detection
- **Moran's I** — spatial autocorrelation + LISA local clusters

**Data Exploration mode:** before a spatial analysis, display the points on a map
**coloured automatically** by a categorical column (e.g. gender, age_group).
Automatic legend, LayerControl, scale bar, PNG export.

### 📄 One-Click APA 7 Report

Analysis output is interpreted automatically and turned into a Word report to the
American Psychological Association 7th-edition standard. The symbols *t*, *p*, *d*,
*F*, *r*, *M*, *SD* are italicised automatically. Tables and figures feed the report
on their own.

### 🎨 Chart Studio

30+ chart types: boxplot, violin plot, heatmap, sankey, stacked bar, ridge plot,
scatter matrix, dendrogram, parallel coordinates, and more. Titles and axis labels
are fully editable. PNG and interactive Plotly HTML output.

### 📋 Survey + Scale

A structured survey builder, branching logic, multiple-response questions, a
**sample-size calculator** (compact 2-column layout), Likert scale analysis
(Cronbach's α, EFA, CFA, ICC).

### 🌍 Trilingual Interface

**Turkish**, **English**, **Spanish** — not just the menus; analysis output, report
sentences, table headers and error messages are fully translated. Switch language
with one click.

### 📂 Multi-Format Support

Excel (.xlsx), CSV, SPSS (.sav), Stata (.dta), R (.rdata), Parquet. Built-in data
encoding, missing-value handling, transformation and merging.

### 🔄 In-App Update System

Download and install the latest version with one click via *Check for Updates* in
the Help menu. The manifest server runs on **merqur.sdu.edu.tr** — an SDÜ
institutional service.

### 🗺 11 Academic Sample Packs

Discipline-based ready-made datasets (each with 99 analyses + 5 spatial × .xlsx +
GUIDE.docx):

1. **Medicine / Health Sciences**
2. **Educational Sciences / Sociology**
3. **Sport Sciences**
4. **Agriculture / Forest Engineering**
5. **Landscape Architecture**
6. **Architecture · Urban & Regional Planning · Interior Architecture · Industrial
   Product Design**
7. **Visual Perception · Visual Quality · Sensory Landscape**
8. **Natural Sciences / Mathematics**
9. **Tourism**
10. **Social, Humanities / Administrative Sciences**
11. **Mixed (multidisciplinary)**

Plus a **shared Repeated Measures ANOVA reference dataset** (50 participants ×
4 time points, in both wide and long format).

### 📚 Documentation

- **User Guide** (in the Help menu, including a glossary of the 101 analyses)
- **MerQur SAS · SPSS Equivalence Table** (Word, 12 tables, SAS PROC + SPSS command
  equivalents for 104 analyses)
- **Statistics for Children Presentation** (PowerPoint, 50 slides, statistical
  concepts in a child's language)
- **EULA TR + EN** (Markdown + Word) — academic use open, commercial use by written
  permission, APA 7 citation required

### 🏛️ Registration and Institutional Identity

- **Republic of Türkiye Ministry of Culture and Tourism, Work Registry No:
  2026/18517**
- **Süleyman Demirel University** institutional subdomain: **merqur.sdu.edu.tr**
- Developer: **Ömer K. Örücü** (SDÜ Department of Landscape Architecture)
- Official contact: **merqur@sdu.edu.tr**

### 🔧 Technical Foundation

- A **Python 3.11 / PyQt6** desktop application
- Standalone Windows / macOS / Linux distribution via **PyInstaller --onedir**
- **Bundled multiprocessing fix** — `freeze_support()` + spawn start method for
  packages such as libpysal/esda
- **esda analytic mode** — no crand worker spawning for Hotspot/Moran, no BLAS
  int64 trouble
- **Map cursor v6** — a multi-layered Chromium WebEngine cursor-leak fix (CSS
  injection + Qt setCursor + CursorChange event filter)
- **QProgressDialog** — a modal waiting dialog for long analyses (Nested LMM,
  Crossed LMM)

---

*With this release MerQur officially entered publication as the first comprehensive
data analysis platform of Turkish origin offered free of charge to the academic
statistics community.*
