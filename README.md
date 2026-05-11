# Factor Model Analysis of US Mega-Cap Equity Returns (2012–2026)

Fama-French 3/5-factor and Carhart 4-factor regressions with Newey-West HAC standard errors, residual diagnostics, and BIC-based per-asset model selection — applied to 8 US mega-cap stocks and an equal-weight portfolio over ~14 years of monthly returns.

## Headline finding

**Once factor exposures and HAC standard errors are properly accounted for, none of the 8 individual stocks in this universe exhibit alpha that is statistically distinguishable from zero under FF5.** The equal-weight portfolio shows a statistically significant ~6% annualized alpha, but this is attributable to (a) variance reduction from diversification tightening the standard error and (b) ex-post selection bias from constructing the universe out of 2026 mega-caps. The data is consistent with all observed mega-cap outperformance being captured by exposure to standard equity factors — there is no statistical evidence of unspanned skill or mispricing in this sample.

This is the *correct* answer to the question "does this portfolio have alpha?", and it differs from how factor regressions are typically read in retail-tier analyses, which tend to report large point estimates without inspecting their standard errors or specification stability.

## Why this is structured as a question, not an exercise

A typical Fama-French exercise reports a regression table and stops. This project asks three connected questions and answers each with appropriate statistical care:

1. **Are the model's assumptions met?** Residual diagnostics (Breusch-Pagan, Ljung-Box at lags 1/6/12, Jarque-Bera) on every fit.
2. **Is FF5 actually the right model, or is something simpler better?** AIC, BIC, and adjusted R² across CAPM, FF3, Carhart 4-factor, and FF5 — per asset.
3. **Are the headline "alphas" real or artifacts of poor inference?** All regressions use Newey-West HAC standard errors (6 lags) to handle heteroskedasticity and any residual autocorrelation.

## Methodology

| Component                  | Choice                                                                 |
|----------------------------|------------------------------------------------------------------------|
| Universe                   | AAPL, MSFT, GOOGL, META, JPM, JNJ, XOM, WMT + equal-weight portfolio   |
| Sample                     | Monthly, ~2012-06 to 2026-01 (T = 164, constrained by META IPO)         |
| Factor data                | Ken French data library — FF5 factors + Carhart momentum factor        |
| Return data                | yfinance, adjusted closes, resampled to month-end, simple returns      |
| Estimation                 | OLS with Newey-West HAC standard errors, 6 lags                        |
| Specifications             | CAPM (1 factor), FF3 (3), Carhart (4), FF5 (5)                         |
| Residual diagnostics       | Breusch-Pagan (heteroskedasticity), Ljung-Box at lags 1/6/12 (serial correlation), Jarque-Bera (normality) |
| Model selection            | AIC, BIC, and adj-R² compared per asset; BIC used as primary criterion |

**Why HAC and not plain OLS?** Plain OLS standard errors assume residuals are i.i.d. — clearly false for monthly equity returns, which exhibit volatility clustering and (in some assets) mild serial dependence. Newey-West HAC corrects for both. Six lags is the standard monthly-data choice, between the Schwert rule of thumb `floor(T^(1/4)) ≈ 3` and the conservative cap of 12.

**Why BIC for model selection?** AIC and BIC are both information criteria, but BIC penalizes additional parameters more aggressively (≈ 5.1 per parameter at T = 164 vs AIC's 2). Where the two criteria disagree, BIC's choice is the more parsimony-respecting one — appropriate when asking "does this extra factor *really* earn its keep?"

## Detailed findings

### 1. Residual diagnostics validate the FF5 specification dynamically

Across the 9 assets, at the 5% level:

| Test                                  | Rejection rate |
|---------------------------------------|----------------|
| Breusch-Pagan (heteroskedasticity)    | 22% (2 of 9)   |
| Ljung-Box, lag 1 (autocorrelation)    | 0%             |
| Ljung-Box, lag 6                      | 11% (1 of 9)   |
| Ljung-Box, lag 12                     | 0%             |
| Jarque-Bera (normality)               | 56% (5 of 9)   |

Ljung-Box at lags 1 and 12 fails to reject for every asset, indicating no residual serial correlation that the FF5 specification is missing. Heteroskedasticity is concentrated in the two most macro-cyclical names — **JPM** (BP p = 0.0045) and **XOM** (BP p = 0.0134) — reflecting regime-switching residual variance from financial-sector stress and oil-price cycles that the FF5 factors do not span. Non-normality (5 of 9 assets) is driven by elevated kurtosis (META at 6.74, MSFT at 4.80, WMT at 4.96) and is the expected pattern for equity residuals; it does not invalidate point estimates but means t-distribution inference is approximate.

The diagnostics empirically justify HAC standard errors — the "H" (heteroskedasticity) component does meaningful work even though the "AC" (autocorrelation) correction does not.

### 2. The asset universe partitions into three regimes by factor explanatory power

| Group              | Assets                          | FF5 adj-R²  | Interpretation                                |
|--------------------|----------------------------------|-------------|-----------------------------------------------|
| **Factor stocks**  | Portfolio, JPM, MSFT, XOM        | 0.50 – 0.85 | Returns dominated by systematic exposures     |
| **Mixed**          | AAPL, GOOGL, JNJ                 | 0.33 – 0.45 | Factors explain a meaningful chunk; rest is firm-specific |
| **Idiosyncratic**  | META, WMT                        | 0.22        | Factor models barely explain them             |

Notably, **META's adjusted R² *decreases* from FF3 (0.230) to FF5 (0.222)** — the profitability and investment factors are adding noise without signal. The social-media business is poorly characterized by these dimensions, consistent with META's returns being driven by ad-market shocks, content moderation events, and large discretionary capital allocation decisions (Reality Labs) rather than steady-state factor exposures.

The largest CAPM → FF3 improvements in adjusted R² are:

- **XOM: +26 pp** (0.223 → 0.484) — a textbook value stock; HML does massive work
- **JPM: +18 pp** (0.511 → 0.692) — financials load on value/size heavily
- **MSFT: +16 pp** (0.368 → 0.527) — driven by strongly negative SMB loading, reflecting MSFT's behavior as the textbook "anti-small-cap" stock

### 3. BIC-based model selection splits the universe 4/5 along economically interpretable lines

Under BIC, the most parsimony-respecting criterion:

| Preferred model | Assets                                       |
|-----------------|----------------------------------------------|
| FF3             | Portfolio, MSFT, META, XOM                   |
| FF5             | AAPL, GOOGL, JPM, JNJ, WMT                   |
| Carhart         | (none)                                       |
| CAPM            | (none)                                       |

The split tracks economic structure:

- **FF5 wins for defensive/quality-tilted businesses (JNJ, WMT, JPM)** and **growth names with profitability exposures (AAPL, GOOGL)** — exactly the businesses whose returns load meaningfully on RMW (profitability) and CMA (conservative investment).
- **FF3 wins for the equal-weight portfolio and for stocks whose returns are dominated by a single FF3 dimension** — XOM (value), MSFT (mega-cap size), META (idiosyncratic anyway, so extra parameters cost more than they help).
- **Momentum (Carhart) is not preferred under BIC for any asset.** Its only adj-R² wins (MSFT, META) are below 0.5 percentage points and not parameter-efficient.

The disagreement between adj-R² and BIC on 4 of 9 assets is itself informative: the additional FF5 factors improve in-sample fit but, under a parsimony penalty, do not earn their parameter cost outside the businesses they were designed to characterize.

### 4. Alpha is statistically insignificant for every individual stock under FF5

Under FF5 with HAC standard errors at the 5% level:

| Specification | Significant assets                              | Count |
|---------------|--------------------------------------------------|-------|
| CAPM          | Portfolio, GOOGL, WMT                            | 3     |
| FF3           | Portfolio                                        | 1     |
| Carhart       | Portfolio, MSFT (borderline)                     | 2     |
| **FF5**       | **Portfolio only**                               | **1** |

Point-estimate alphas under FF5 are large for several names (META +11.1% annualized, GOOGL +9.5%, MSFT +6.4%, AAPL +5.6%) but their HAC standard errors are wide enough that none are statistically distinguishable from zero. As specifications grow from CAPM to FF5, both the magnitude *and* statistical significance of individual-stock alphas erode.

Two cross-sectional patterns are interpretable:

- **Defensive/quality stocks shed the most alpha from CAPM to FF5.** WMT (8.6% → 6.2%, −2.4 pp), MSFT (9.2% → 6.4%, −2.8 pp), JNJ (5.7% → 3.7%, −2.0 pp). Their CAPM "alpha" was largely a quality/profitability premium that RMW and CMA recover.
- **META's alpha is resistant to absorption** (12.3% → 11.1%, only −1.2 pp shed despite four added factors), consistent with FF5's poor fit for META. When a model fits poorly, more variance is forced into the intercept by construction.

**XOM functions as a useful negative control**: it has near-zero alpha under every specification (0.4% → 0.1% annualized). The factor model prices it correctly precisely because XOM did not dramatically outperform during 2012–2026 — there is no survivorship-style residual return to explain.

**JPM is the one anomaly worth flagging**: its alpha *grows* slightly under FF5 (5.1% → 5.7%). The likely mechanism is JPM's positive HML (value) loading combined with the weak average performance of HML over this sample window — the model predicts JPM should have lost return from its value tilt, so the residual relative to that prediction grows. This is a statistical artifact of the HML factor's poor sample, not an economic signal.

## Limitations

1. **Selection bias dominates the cross-section.** The universe is 8 mega-caps as of 2026, every one of which is a survivor. Any factor model applied to this universe will leave positive residual return that the factors cannot span. The portfolio's significant alpha is a direct consequence — average 8 ex-post winners and the mean residual reliably differs from zero. This is the *single most important caveat* and is the main reason the headline framing is "no evidence of skill" rather than "evidence of skill."

2. **Sample period.** ~2012-06 to 2026-01 covers an unusual macro regime — zero rates, US equity dominance, multiple major shocks (COVID, 2022 selloff). Factor loadings are likely regime-dependent. The notebooks do not implement rolling-window estimation; this would be a natural extension.

3. **Inference under non-normal residuals.** Jarque-Bera rejects for 5 of 9 assets, driven by fat tails. At T = 164 the CLT does most of the heavy lifting for t-tests, but bootstrap confidence intervals would be a more rigorous reporting choice for a deep-dive analysis.

4. **Carhart momentum factor exclusion.** Inclusion of momentum did not improve any model under BIC, but the analysis does not include other extensions (low-vol/BAB, liquidity, quality-minus-junk). Their omission is a modeling choice, not a verified non-result.

5. **Monthly frequency.** All analysis is at monthly frequency. Higher-frequency analysis (weekly or daily) would change residual properties (more autocorrelation, more heteroskedasticity) and likely magnify the case for HAC or GARCH-style corrections.

## Repository structure

```
factor-model-analysis/
├── README.md                                       # this file
├── requirements.txt                                # pinned dependencies
├── notebooks/
│   ├── 01_ff5_hac_comparison.ipynb                 # OLS vs HAC standard errors
│   └── 02_diagnostics_and_model_comparison.ipynb   # residual tests + CAPM/FF3/Carhart/FF5
└── reports/
    └── figures/                                    # exported PNGs for this README
```

## Reproduction

```bash
git clone <repo-url>
cd factor-model-analysis

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook notebooks/
```

Data is fetched at runtime from Ken French's data library and yfinance — no local data files are required. Internet access is needed for the first run. Both notebooks are self-contained and can be executed top-to-bottom; the second notebook does not depend on the first.

## Future work

- **Rolling-window factor betas.** Estimate FF5 loadings in rolling 36-month windows to characterize regime change (e.g., COVID, 2022 rate-driven rerating). The current point estimates assume parameter stability over 14 years.
- **GRS joint test.** Implement the Gibbons-Ross-Shanken (1989) test of joint α = 0 across the 8 stocks, providing a single portfolio-level test of model adequacy.
- **Performance attribution.** Decompose cumulative excess returns into contributions from each factor plus alpha plus residual, presented as stacked area charts per asset.
- **Out-of-sample alpha persistence.** Estimate loadings on 2012–2020 and test whether alphas persist over 2021–2026. Most "alpha" should disappear out-of-sample if the estimates reflect overfitting rather than structural mispricing.
- **Universe expansion.** Re-run analysis on a survivorship-bias-free universe (e.g., constituents of the S&P 100 as of 2012, regardless of subsequent performance). This would directly address the selection-bias caveat that drives the current headline finding.

## References

- Fama, E. F., & French, K. R. (1993). *Common risk factors in the returns on stocks and bonds.* Journal of Financial Economics, 33(1), 3–56.
- Fama, E. F., & French, K. R. (2015). *A five-factor asset pricing model.* Journal of Financial Economics, 116(1), 1–22.
- Carhart, M. M. (1997). *On persistence in mutual fund performance.* Journal of Finance, 52(1), 57–82.
- Newey, W. K., & West, K. D. (1987). *A simple, positive semi-definite, heteroskedasticity and autocorrelation consistent covariance matrix.* Econometrica, 55(3), 703–708.
- Gibbons, M. R., Ross, S. A., & Shanken, J. (1989). *A test of the efficiency of a given portfolio.* Econometrica, 57(5), 1121–1152.
- Kenneth R. French Data Library: https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html

---

*Author: [Your name]. Built with Python, statsmodels, and yfinance.*
