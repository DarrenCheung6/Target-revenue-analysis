#Target Revenue Analysis

What this notebook is

A time-series regression case study prepared as if by QuantFolio Solutions for Chapman Wealth Management, analyzing Target Corporation (TGT) quarterly revenue. It fits an OLS model with a time trend and two seasonal dummy variables, tests it on held-out quarters, and closes with a BLUF-style client memo.

Required input


qSales_2024.csv — must be uploaded to the Colab file panel before running. Contains quarterly financials for multiple tickers (AAPL, TGT, NTDOY, etc.).
Key columns used: tic (ticker), datadate, fqtr (fiscal quarter number), saleq (quarterly revenue, USD millions).
Note: Target's fiscal year ends January 31, so fiscal Q4 = Nov–Jan, the holiday season.


Libraries

pandas, numpy, statsmodels.api, matplotlib.pyplot

Notebook structure

SectionContent1. Setup and data loadImports; loads qSales_2024.csv; isolates TGT rows2. Data explorationPlots raw revenue over time; visually identifies trend + recurring seasonal spike3. Time index and dummiesBuilds time (sequential period counter), holiday_dummy (=1 if fqtr==4), holiday_interaction (= time × holiday_dummy)4. Train/test split75% train (69 quarters, Jan 2001–Jan 2018) / 25% test (24 quarters, Apr 2018–Jan 2024)5. Fit the regressionsaleq ~ const + time + holiday_dummy + holiday_interaction via sm.OLS6. Test the modelPredicts held-out quarters; computes errors vs. actuals7. Actual vs. predicted plotApplies model across full sample and charts both seriesModel summary + memomodel1.summary() output, then the client-facing memo

Model specification

Revenue = const + b1(time) + b2(holiday_dummy) + b3(holiday_interaction)


time — captures the underlying quarterly growth trend
holiday_dummy — captures the level shift from the holiday quarter
holiday_interaction — tests whether the holiday premium is growing over time (slope shift)


Key results (from the fitted model, training sample)

TermCoefficientp-valueconst9,470.64< 0.001time134.90< 0.001holiday_dummy4,006.81< 0.001holiday_interaction15.530.338


R² = 0.896, Adjusted R² = 0.891
Durbin-Watson = 0.194 — strong positive residual autocorrelation, meaning the standard errors (and the 80% prediction intervals in Section 6) are understated
holiday_interaction is not statistically significant — the holiday premium is durable but not evidently growing


Central finding: the 2020 structural break

Out-of-sample test errors are not random — the model over-predicts through 2018–2019, then under-predicts every quarter from mid-2020 onward by roughly $2.4bn–$5.2bn. Revenue stepped up to a permanently higher level during the pandemic and hasn't reverted; a linear trend fit on 2001–2018 data can't capture that step.

Bottom line (per the memo)

Target's revenue = a ~$135M/quarter trend + a stable ~$4.0bn holiday premium, together explaining ~90% of quarterly variation through 2018. The mid-2020 break limits the model's forward-looking accuracy — useful for understanding revenue composition and seasonality, not as a basis for a price target.

Stated limitations / next steps


Re-estimate on post-2020 data or add a structural-break dummy
Deflate revenue to isolate real volume growth from inflation
Benchmark against Walmart and Costco to test sector-wide vs. company-specific effects
Add margin data (2022 markdown pressure compressed earnings despite steady revenue)
