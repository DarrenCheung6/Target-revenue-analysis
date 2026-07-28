# README — Target Revenue Analysis (`Quiz_11.ipynb`)

## What this notebook is

A time-series regression case study prepared as if by **QuantFolio Solutions** for **Chapman Wealth Management**, analyzing **Target Corporation (TGT)** quarterly revenue. It fits an OLS model with a time trend and two seasonal dummy variables, tests it on held-out quarters, and closes with a BLUF-style client memo.

## Required input

- **`qSales_2024.csv`** — must be uploaded to the Colab file panel before running. Contains quarterly financials for multiple tickers (AAPL, TGT, NTDOY, etc.).
- Key columns used: `tic` (ticker), `datadate`, `fqtr` (fiscal quarter number), `saleq` (quarterly revenue, USD millions).
- Note: Target's fiscal year ends January 31, so **fiscal Q4 = Nov–Jan**, the holiday season.

## Libraries

`pandas`, `numpy`, `statsmodels.api`, `matplotlib.pyplot`

## Notebook structure

| Section | Content |
|---|---|
| 1. Setup and data load | Imports; loads `qSales_2024.csv`; isolates TGT rows |
| 2. Data exploration | Plots raw revenue over time; visually identifies trend + recurring seasonal spike |
| 3. Time index and dummies | Builds `time` (sequential period counter), `holiday_dummy` (=1 if `fqtr`==4), `holiday_interaction` (= `time` × `holiday_dummy`) |
| 4. Train/test split | 75% train (69 quarters, Jan 2001–Jan 2018) / 25% test (24 quarters, Apr 2018–Jan 2024) |
| 5. Fit the regression | `saleq ~ const + time + holiday_dummy + holiday_interaction` via `sm.OLS` |
| 6. Test the model | Predicts held-out quarters; computes errors vs. actuals |
| 7. Actual vs. predicted plot | Applies model across full sample and charts both series |
| Model summary + memo | `model1.summary()` output, then the client-facing memo |

## Model specification

```
Revenue = const + b1(time) + b2(holiday_dummy) + b3(holiday_interaction)
```

- **`time`** — captures the underlying quarterly growth trend
- **`holiday_dummy`** — captures the level shift from the holiday quarter
- **`holiday_interaction`** — tests whether the holiday premium is growing over time (slope shift)

## Key results (from the fitted model, training sample)

| Term | Coefficient | p-value |
|---|---|---|
| const | 9,470.64 | < 0.001 |
| time | 134.90 | < 0.001 |
| holiday_dummy | 4,006.81 | < 0.001 |
| holiday_interaction | 15.53 | 0.338 |

- **R² = 0.896**, Adjusted R² = 0.891
- **Durbin-Watson = 0.194** — strong positive residual autocorrelation, meaning the standard errors (and the 80% prediction intervals in Section 6) are understated
- `holiday_interaction` is **not statistically significant** — the holiday premium is durable but not evidently growing

## Central finding: the 2020 structural break

Out-of-sample test errors are not random — the model over-predicts through 2018–2019, then under-predicts every quarter from mid-2020 onward by roughly $2.4bn–$5.2bn. Revenue stepped up to a permanently higher level during the pandemic and hasn't reverted; a linear trend fit on 2001–2018 data can't capture that step.

## Bottom line (per the memo)

Target's revenue = a ~$135M/quarter trend + a stable ~$4.0bn holiday premium, together explaining ~90% of quarterly variation through 2018. The mid-2020 break limits the model's forward-looking accuracy — useful for understanding revenue composition and seasonality, not as a basis for a price target.

## Stated limitations / next steps

1. Re-estimate on post-2020 data or add a structural-break dummy
2. Deflate revenue to isolate real volume growth from inflation
3. Benchmark against Walmart and Costco to test sector-wide vs. company-specific effects
4. Add margin data (2022 markdown pressure compressed earnings despite steady revenue)

---
*Figures above are pulled directly from the executed outputs in `Quiz_11.ipynb`, not independently verified against Target's financial statements — treat them as this notebook's output, not audited figures.*
