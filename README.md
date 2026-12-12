# Blog 11: When the Fed Tightens

## A reproducibility guide to the Bayesian SVAR study of US homebuilding

**Author:** Yixin Yang  
**Study period:** January 1984–December 2007  
**Original run completed:** December 12, 2026 at 01:16:48 UTC (December 11, 2026, US Eastern time)

This README explains how the blog was developed, from choosing variables and retrieving real data to estimating the Bayesian model, checking MCMC convergence, and interpreting the results. It is intended for the teaching assistant and future students who want to inspect or reproduce the analysis.

The four core files are:

| File | Purpose |
|---|---|
| `README_blog11.md` | This guide, including data provenance, methods, execution instructions, and interpretation limits |
| `blog11_housing_svar.ipynb` | The complete English-language, Colab-ready code notebook |
| `blog11_results.zip` | The original output archive from the authenticated FRED API run |
| `fred_raw.csv` | The frozen, merged dataset used in that run, supplied separately for convenience |

Keep these files together when downloading the reproducibility package. The notebook is the existing English version; its estimation code has not been changed for this package. The results ZIP is the original submitted output archive. The standalone CSV is byte-for-byte identical to `fred_raw.csv` inside that archive.

## 1. The question and the project workflow

The economic question is: **After an unexpected monetary policy tightening, how does US homebuilding respond over the following three years?**

A plausible mechanism is that tighter financial conditions discourage housing purchases and construction. However, observing that interest rates and construction move together does not isolate a causal effect. The Federal Reserve also adjusts rates in response to the economy, and multiple shocks may occur simultaneously.

The workflow was therefore organized as follows:

1. Select monthly indicators for activity, prices, housing construction, and the policy interest rate.
2. Retrieve them programmatically through the official FRED API.
3. Align observations by month, check data quality, and save the original observations.
4. Transform the variables, standardize them, and construct a six-lag VAR.
5. Specify Bayesian priors and draw from the posterior using a two-block Gibbs sampler.
6. Impose recursive structural identification and normalize the policy shock.
7. Calculate an impulse response for every posterior draw.
8. Inspect convergence, effective sample sizes, numerical consistency, and stability.
9. Summarize responses with posterior medians and credible intervals.
10. Write the blog around those results, including findings that do not match the initial economic intuition.

The project uses actual FRED observations. It does not use simulated macroeconomic data or a prepackaged model's example dataset.

## 2. Data source and dictionary

All four series were obtained through FRED, maintained by the Federal Reserve Bank of St. Louis. FRED is the common access platform; the underlying statistical sources differ by series.

| CSV column / FRED ID | Description | Raw measurement | Role in the model |
|---|---|---|---|
| `date` | Observation month | ISO date, recorded as the first day of the month | Index for alignment, not a regressor |
| `INDPRO` | Industrial Production: Total Index | Seasonally adjusted production index | Broad economic activity |
| `CPIAUCSL` | CPI for All Urban Consumers: All Items in US City Average | Seasonally adjusted price index | Consumer prices |
| `HOUST` | New Privately-Owned Housing Units Started: Total Units | Thousands of units, seasonally adjusted annual rate | New residential construction |
| `FEDFUNDS` | Federal Funds Effective Rate | Percent, monthly, not seasonally adjusted | Policy interest rate |

The series pages provide the units, index base, release information, and original-source attribution:

- [INDPRO](https://fred.stlouisfed.org/series/INDPRO)
- [CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL)
- [HOUST](https://fred.stlouisfed.org/series/HOUST)
- [FEDFUNDS](https://fred.stlouisfed.org/series/FEDFUNDS)

Production and policy-rate data originate with the Federal Reserve Board; CPI originates with the Bureau of Labor Statistics; housing-start statistics originate with the Census Bureau and HUD.

**Interpretation matters:** housing starts are neither house prices nor completed homes nor transactions. The reported housing-start number is an annualized rate, not a count of actual starts during that month. Monthly dates identify observation periods rather than announcement dates. The model's monthly CPI change is not annualized or year-over-year inflation.

### The frozen data file

The standalone `fred_raw.csv` has:

- 288 rows of monthly observations and five columns, including the date;
- first observation: `1984-01-01`;
- last observation: `2007-12-01`;
- one row per month, with no duplicate or missing months;
- no missing values in the four economic variables;
- untransformed observations in the downloaded units.

The notebook calls this file “raw” because the economic series have not yet been logged, differenced, or standardized. It is nevertheless a merged CSV created from four JSON API responses. The original JSON responses are preserved separately in `fred_api_responses.json` within the results ZIP.

### Data revisions and the recorded vintage

The original API responses record `realtime_start` and `realtime_end` as `2026-12-11`. This is the vintage returned by the original request, not evidence that these revised values were available in the 1980s or 1990s. No real-time-information-set analysis is claimed.

FRED can revise historical observations. A fresh API download may therefore produce different numbers even with identical observation start and end dates. For replication of the reported numerical results, use the supplied CSV. Use the API route to reproduce the acquisition workflow with currently available data.

The SHA-256 checksum of the supplied CSV is:

```text
c769181cf2edd4866572add7214054c9ec03b677660482fabe31c76b8c429b92
```

## 3. How the API download works

The notebook uses the official endpoint:

```text
https://api.stlouisfed.org/fred/series/observations
```

It sends a separate request for each series using these parameters:

| Parameter | Value | Reason |
|---|---|---|
| `series_id` | One of the four IDs above | Selects the economic series |
| `api_key` | The individual user's private key | Authenticates the request |
| `file_type` | `json` | Returns structured observations |
| `observation_start` | `1984-01-01` | Restricts the sample start |
| `observation_end` | `2007-12-31` | Includes all of December 2007 |
| `units` | `lin` | Requests original observations rather than API-side transformations |
| `sort_order` | `asc` | Returns observations in chronological order |
| `limit` | `100000` | Exceeds the size of this small monthly sample |

No frequency conversion is required: all four chosen series are already monthly.

The `fetch_fred()` function extracts each observation's `date` and `value`, converts dates to a monthly datetime index, converts values to numbers, and combines the four series by date. Non-numeric missing-value markers become missing values and are caught by subsequent validation. The function also checks for empty responses and unexpected pagination. It retries some temporary failures and raises an error rather than silently substituting another data source.

The API key is obtained either from the `FRED_API_KEY` environment variable or a hidden `getpass` prompt. The notebook does not deliberately print authenticated request URLs or write the key to the CSV, response snapshots, or model metadata. Readers should use their own key and should not commit it to a public repository.

The official documentation is available at [FRED API keys](https://fred.stlouisfed.org/docs/api/api_key.html) and [series observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## 4. Run the original API workflow in Google Colab

1. Open Google Colab and upload `blog11_housing_svar.ipynb` using **File → Upload notebook**.
2. Start with a fresh runtime, particularly if a different ArviZ version was previously imported.
3. Select **Runtime → Run all**. The first code cell installs the required packages.
4. At `FRED API Key (hidden):`, enter your own key and press Enter. It is normal that the characters are not displayed.
5. Check that all four series download and that validation reports 288 raw months and 281 usable observations.
6. Allow all four Gibbs chains and the diagnostics to finish.
7. Inspect the displayed figures and tables. The final cell downloads a ZIP containing the regenerated results.

There is no separate `.py` file or requirements file required for the notebook route. The output folder is normally `blog11_results`, and the downloaded archive is `blog11_results.zip`. Preserve the original archive elsewhere if you want to compare it with a newly generated run of the same name.

A new API run reproduces the procedure but may not reproduce the historical CSV exactly if the source data have been revised.

## 5. Reproduce the analysis from the supplied CSV without an API key

This route avoids a new FRED request. Software installation may still require an internet connection.

1. Upload the notebook and the standalone `fred_raw.csv` to Colab. Upload the CSV using the Files sidebar; uploading a notebook alone does not upload companion files.
2. Run notebook Sections 1 and 2, then the function-definition cell in Section 3 containing `fetch_fred()` and `prepare()`.
3. In a working copy of the notebook, replace **only** the Section 3 execution cell that starts with `key = ...` with the cell below. Keep the function-definition cell and all subsequent estimation cells.
4. Run that replacement cell, then run the remaining Sections 4–7 unchanged.

```python
# Use the frozen input data instead of making new API requests.
args.data_csv = "fred_raw.csv"
args.out = "blog11_snapshot_results"
out = Path(args.out)
out.mkdir(parents=True, exist_ok=True)

raw = pd.read_csv(args.data_csv, index_col=0, parse_dates=True)
source = "Frozen original FRED CSV supplied with the reproducibility package"
raw, transformed, z, X, Y, mean, scale = prepare(raw, args)
raw.to_csv(out / "fred_raw.csv", index_label="date")

print(f"Verified {len(raw)} raw months; no missing values; {len(Y)} usable observations.")
display(raw.head())
display(transformed.head())
```

Use a clean output folder so that files from an older API run cannot be mistaken for newly generated artifacts. This replacement uses the same preprocessing and estimation functions; it changes only the acquisition step and output location. The result archive will be named `blog11_snapshot_results.zip`. It will not generate a new API-response JSON because no API request occurred. The original API snapshots remain available in the supplied original results archive.

For a simple input-integrity check, run:

```python
import hashlib
from pathlib import Path

expected = "c769181cf2edd4866572add7214054c9ec03b677660482fabe31c76b8c429b92"
actual = hashlib.sha256(Path("fred_raw.csv").read_bytes()).hexdigest()
assert actual == expected, "The input file differs from the supplied snapshot."
```

The notebook's original default remains the authenticated API route. The CSV route above is an explicitly documented alternative, not an automatic fallback.

## 6. Data validation, transformation, and the estimation sample

The `prepare()` function performs the following steps:

1. Select the requested date window and the four named columns.
2. Require exactly one observation for every month in the window.
3. Reject missing, nonfinite, or duplicate observations.
4. Require positive values for the three series that will be logged.
5. Apply `100 * log(x).diff()` to `INDPRO`, `CPIAUCSL`, and `HOUST`.
6. Leave `FEDFUNDS` in percentage-point levels.
7. Remove the first observation, which has no preceding month for differencing.
8. Subtract the transformed sample means and divide by sample standard deviations (`ddof=1`).
9. Construct the dependent variables and six lag blocks, plus an intercept.

The transformed, unstandardized data are saved as `model_data.csv`. Standardization means and scales are recorded in `run_metadata.json`.

There are 288 raw months, 287 transformed observations after differencing, and 281 usable observations after constructing six monthly lags. The estimation sample runs from August 1984 through December 2007. The standardization statistics use all 287 transformed observations, including the six presample observations used to initialize lags. This is an in-sample structural analysis, not a held-out forecast exercise.

Using growth rates reduces reliance on stable autoregressive dynamics in trending index levels. It does not prove stationarity. No unit-root-test results or cointegration model are claimed. Lag length and prior tightness are specified explicitly rather than presented as outcomes of an unperformed model-selection procedure.

## 7. The reduced-form VAR and why identification is needed

The estimated model is

$$
z_t=c+\sum_{\ell=1}^{6}A_\ell z_{t-\ell}+u_t,
\qquad u_t\sim N(0,\Sigma).
$$

Here `z` contains the standardized transformed variables in this order:

1. industrial production growth;
2. monthly CPI inflation;
3. housing-start growth;
4. the federal funds rate.

The implementation stacks the model as `Y = X @ B + E`. `Y` has shape `(281, 4)`, `X` has shape `(281, 25)`, `B` has shape `(25, 4)`, and `Sigma` has shape `(4, 4)`. The 25 regressors consist of one intercept and 24 lagged variables. There is no deterministic trend or additional exogenous regressor.

A reduced-form forecast error is an unexplained movement conditional on the VAR. It need not be a pure policy shock. Several economic shocks can move the observed variables together, and the residual covariance does not uniquely determine a structural impact matrix.

For each posterior draw, the code imposes

$$
u_t=P\varepsilon_t,\qquad PP'=\Sigma,\qquad E[\varepsilon_t\varepsilon_t']=I,
$$

where `P` is the lower-triangular Cholesky factor. The last structural shock is interpreted as monetary policy. Policy can respond contemporaneously to the other variables' shocks; production, prices, and housing construction cannot respond to a policy shock within the impact month.

These timing restrictions identify the shock under the chosen model. They are assumptions, not discoveries from the data. In particular, the zero impact response of housing is imposed, and housing could in reality respond quickly or anticipate policy decisions. Bayesian estimation accounts for parameter uncertainty conditional on these restrictions; it does not eliminate identification uncertainty.

## 8. Bayesian specification and Gibbs sampling

The Gaussian likelihood is combined with a matrix-normal inverse-Wishart prior:

$$
B\mid\Sigma\sim MN(B_0,V_0,\Sigma),\qquad
\Sigma\sim IW(S_0,\nu_0).
$$

Bayes' rule gives a posterior proportional to likelihood times prior. The prior is Minnesota-style conjugate shrinkage, with a dependence between coefficient uncertainty and the error covariance. It is not an independent-normal-coefficient prior.

The prior choices in standardized units are:

- `B0`: all means are zero except the interest rate's own first lag, centered at one;
- intercept multiplier in the diagonal row covariance `V0`: 100;
- lag-`l` multiplier in `V0`: `(0.2 / l)**2`, repeated for all four predictors;
- `nu0 = K + 2 = 6` for `K = 4` variables;
- diagonal `S0`: sample variances of deviations from the prior AR(1) means, with a lower bound of `1e-6`.

The prior AR(1) mean is zero for the growth/inflation variables and a random walk for the interest rate. This calibration uses the observed standardized sample, so it is an empirical prior-scale choice rather than fully external prior information. The lag multiplier is a covariance multiplier; actual conditional coefficient variances also depend on `Sigma`.

Let `N = 281` and `M = 25`. The Gibbs sampler alternates between:

$$
V_n=(V_0^{-1}+X'X)^{-1},\qquad
B_n=V_n(V_0^{-1}B_0+X'Y),
$$

$$
B\mid\Sigma,Y\sim MN(B_n,V_n,\Sigma),
$$

and

$$
\Sigma\mid B,Y\sim IW\left(
S_0+(Y-XB)'(Y-XB)+(B-B_0)'V_0^{-1}(B-B_0),
\nu_0+N+M\right).
$$

The conditional degrees of freedom include `M` because the coefficient prior depends on `Sigma`. The marginal posterior for `Sigma`, after integrating over `B`, instead has degrees of freedom `nu0 + N`.

The run uses four chains, 1,000 warmup iterations per chain, and 2,000 retained draws per chain: 8,000 retained draws in total. There is no thinning. The base seed is `630011`; chain `c`, indexed from zero, uses `630011 + 1009*c`. Initial covariance matrices are scaled by 0.5, 1, 2, and 4 across chains.

MCMC produces posterior samples that can be passed through nonlinear structural identification and response calculations. This particular conjugate model also admits direct independent posterior sampling. Gibbs is used as an explicit MCMC implementation for the assignment; it is not mathematically indispensable for this prior family.

## 9. Constructing posterior impulse responses

The `impulse_responses()` function performs the following for every retained draw:

1. Convert each predictor-by-equation lag block in `B` into the equation-by-predictor matrix `A_l`.
2. Compute the Cholesky factor of the drawn covariance matrix.
3. Select its last column, corresponding to the recursively identified policy shock.
4. Undo standardization and scale the impact so the interest rate increases by exactly 0.25 percentage points (25 basis points).
5. Recursively propagate the response from impact month 0 through month 36.
6. Cumulate the three growth/inflation responses within that draw to recover effects on levels. Do not cumulate the rate response.
7. Summarize the pooled draws with medians and quantiles.

Cumulation must precede quantile calculation. Summing pointwise medians or interval endpoints would ignore posterior dependence across horizons and is not the implemented procedure.

The first three reported responses are in **100 log points**, approximately percentage deviations from a no-shock path. For an exact percentage interpretation of a draw `r`, use `100 * (exp(r/100) - 1)`. The interest-rate response is in percentage points, not percent growth.

The model does not impose a permanent 25-basis-point policy-rate increase. It normalizes the impact movement; subsequent rate movements are determined by the model.

### Intervals and diagnostic summaries

`irf_summary.csv` reports equal-tailed, pointwise intervals:

- 90% interval: 5th and 95th percentiles;
- 68% interval: 16th and 84th percentiles;
- median: 50th percentile;
- `posterior_prob_negative`: fraction of draws below zero at that horizon.

These are not simultaneous bands covering the entire response path. They are conditional on the chosen sample, prior, lag length, and identification.

ArviZ's `hdi_5%` and `hdi_95%` columns in the diagnostics tables are endpoints of a 90% highest-density interval. They need not match the equal-tailed 90% endpoints in the impulse-response table. Use `irf_summary.csv` for the intervals shown in the response figure and blog table.

## 10. Convergence, numerical checks, and stability

Diagnostics cover all 100 regression coefficients, the 10 distinct lower-triangular covariance elements, and the four variables' responses at months 12 and 24: 118 monitored quantities. They include rank-normalized split R-hat, bulk and tail effective sample sizes, Monte Carlo error estimates, and selected chain plots.

The notebook's screening rule requires finite diagnostics, maximum R-hat below 1.01, and minimum bulk/tail ESS of at least 400. This is a practical screening rule, not a proof of convergence.

The original run produced:

| Check | Original result |
|---|---:|
| Maximum rank-normalized split R-hat | 1.001063 |
| Minimum bulk ESS | 6427.74 |
| Minimum tail ESS | 6520.03 |
| Relative error of sampled vs. analytical covariance mean | 0.002002, approximately 0.20% |
| Unstable VAR draws | 6 / 8000, or 0.075% |

The analytical check uses relative Frobenius norm error. It is a check of the Gibbs implementation's numerical consistency with the conjugate posterior, not an economic goodness-of-fit measure.

For stability, the code constructs a 24-by-24 companion matrix for each draw and records its spectral radius. A radius at least one is flagged as unstable. The sampler does **not** reject or delete unstable draws; doing so would change the posterior. All draws are included in the finite-horizon response estimates. The stability calculation applies to the modeled growth/inflation/rate system, not to a claim that cumulated price or production levels return to their original paths.

Good convergence does not establish that the recursive timing assumptions are correct or that all relevant economic information has been included.

## 11. Output-file guide

The original `blog11_results.zip` contains:

| Output | Contents and purpose |
|---|---|
| `fred_raw.csv` | The merged raw monthly input snapshot |
| `fred_api_responses.json` | Original JSON observations and response metadata, without the API key |
| `model_data.csv` | Log-differenced/level data before standardization |
| `run_metadata.json` | Settings, transformations, means/scales, full prior matrices, diagnostics, stability, software versions, and run timestamp |
| `mcmc_diagnostics.csv` | Diagnostic summaries for all 118 monitored quantities |
| `diagnostics_selected.csv` | Four selected quantities for compact presentation |
| `irf_summary.csv` | Response medians, equal-tailed intervals, and negative-response probabilities for four variables at horizons 0–36 |
| `posterior_draws.npz` | Compressed arrays of coefficients, covariance matrices, responses, stability radii, and variable order |
| `01_data.png` | Raw-data time-series figure |
| `02_mcmc_diagnostics.png` | Selected retained traces and chain-specific distributions |
| `03_impulse_responses.png` | Response medians with 68% and 90% pointwise credible intervals |

In `posterior_draws.npz`, the coefficient array `B` has shape `(4, 2000, 25, 4)`, `Sigma` has shape `(4, 2000, 4, 4)`, and `IRF` has shape `(4, 2000, 37, 4)`. The first two dimensions are chain and retained draw. Response horizons include month 0, which explains the length 37. Read the saved `order` array rather than assuming a different variable order.

## 12. The results and their limits

The original housing-start level responses are:

| Months after shock | Median, approximate % | Equal-tailed 90% interval, approximate % | Probability of a negative response |
|---|---:|---|---:|
| 6 | -0.269 | [-0.573, 0.038] | 92.74% |
| 12 | -0.495 | [-0.995, 0.002] | 94.88% |
| 24 | -0.843 | [-1.726, 0.003] | 94.96% |
| 36 | -1.099 | [-2.305, 0.026] | 94.74% |

The medians suggest weaker construction after tightening, but every reported 90% interval includes zero. The blog therefore describes evidence favoring a contraction with remaining uncertainty; it does not claim a precisely established negative causal effect.

Production's median response is also negative. CPI instead rises, with a median price-level response of approximately 0.045% at month 12. This resembles the price puzzle discussed in monetary VAR research. Omitted forward-looking information is one possible explanation, but the present analysis does not establish the cause or resolve the puzzle. The result is retained rather than hidden or relabeled.

The housing pattern is consistent with a financing-related channel, but mortgage rates and lending conditions are not directly included. The model cannot establish which mechanism generates the response. A negative response at month 36 is a deviation from the counterfactual path, not proof of a decline from the observed starting month or an estimate of the eventual recovery date.

Prior sensitivity, lag sensitivity, alternative identification, longer samples, and additional financial or expectations variables are possible extensions. They have not been performed in this project. The sample ending in 2007 limits what can be said about later policy regimes.

## 13. Environment and what numerical replication means

The original output metadata records the following environment:

| Component | Recorded version |
|---|---|
| Python | 3.13.18 |
| NumPy | 2.4.6 |
| pandas | 2.2.3 |
| SciPy | 1.16.3 |
| ArviZ | 0.22.0 |
| Matplotlib | 3.10.0 |
| requests | 2.34.2 |

These are the values stored in the original run metadata, not a fully locked environment specification. The notebook pins ArviZ to 0.22.0 because later major versions change the API used here; its other dependency constraints permit compatible newer installations. Therefore the default notebook installation does not guarantee an exact recreation of every listed version.

Using the same input snapshot, settings, seed, and compatible dependencies should reproduce the substantive estimates. Exact floating-point arrays, plotted image bytes, or diagnostic values can still differ across software and numerical libraries. A fresh API run can additionally differ because of data revisions. Compare the input snapshot and numerical tables before assuming an estimation error.

## 14. Common issues and a final review checklist

**API request fails:** check the private key and network access. Read the HTTP-status guidance printed by the notebook. Use the documented CSV route if the goal is to reproduce the original snapshot without FRED access.

**CSV not found in Colab:** confirm it appears in the Files sidebar under the notebook's working directory and is named exactly `fred_raw.csv`. Do not use a local computer path that does not exist in the Colab runtime.

**ArviZ API error:** install the notebook's pinned version and restart the runtime if another version was already imported. Run the notebook from the beginning.

**Variables such as `X`, `B`, or `args` are undefined:** earlier cells were skipped or the runtime restarted. Run the notebook in order. In the CSV route, keep the data-function definitions before running the replacement data-loading cell.

**A CSV link opens text in a browser:** the data are accessible; the browser is displaying them inline. On the Quarto HTML page, a link can request a download with `[raw monthly dataset](results/fred_raw.csv){download="fred_raw.csv"}`. Keep download files in the published resources alongside the rendered page.

**Results do not exactly match:** first check the input checksum, sample, variable order, lag length, transformations, prior tightness, seed, and software versions. Do not compare a fresh revised-data run to the frozen result as if the inputs were identical.

Before interpreting a replication, confirm that the sample has 288 raw rows, the model has 281 usable observations, the rate response is 0.25 percentage points on impact, the first three impact responses are zero by identification, the convergence diagnostics are acceptable, and the response units and credible intervals are read correctly.

## References and source documentation

- [FRED observations API](https://fred.stlouisfed.org/docs/api/fred/series_observations.html)
- [FRED API keys](https://fred.stlouisfed.org/docs/api/api_key.html)
- [Matrix-normal inverse-Wishart Bayesian VAR framework](https://www.mathworks.com/help/econ/conjugatebvarm.html)
- [ArviZ 0.22 summary documentation](https://python.arviz.org/en/v0.22.0/api/generated/arviz.summary.html)
- [ArviZ 0.22 R-hat documentation](https://python.arviz.org/en/v0.22.0/api/generated/arviz.rhat.html)
- Boivin, Kiley, and Mishkin (2010), [How Has the Monetary Transmission Mechanism Evolved Over Time?](https://www.federalreserve.gov/pubs/feds/2010/201026/index.html)

Please retain the original-source attribution when reusing the data. This README documents the analysis actually performed and distinguishes implemented checks from suggested future extensions.
