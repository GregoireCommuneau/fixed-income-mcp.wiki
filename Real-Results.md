## 9. Reading the real results

**Setup, fixed before looking at the results.** Instruments TLT (long Treasuries), LQD (investment-grade credit), HYG (high yield) and their equal-weight portfolio rebalanced daily. Ten years of daily adjusted closes from Yahoo, run on 2026-11-20; the first 250 days only seed the window, so the tested days run from 2017-11-20 to 2026-11-19 (2,262 days). Rolling window 250 trading days, confidence 95% and 99%. Reproduce with `python scripts/var_backtest_report.py`.

How to read the tables: *Kupiec p* tests whether the number of exceptions matches the promise, *Christoffersen cc p* tests the number and the clustering together; a p-value below 0.05 rejects the model. The Basel zone is the regulator's traffic light on the last 250 days at 99%.

**Equal-weight TLT+LQD+HYG**, 2017-11-20 to 2026-11-19

| Method | Conf. | Exceptions | Expected | Rate | Kupiec p | Christoffersen cc p | Basel (last 250 d) |
|---|---|---|---|---|---|---|---|
| Historical | 95% | 135 | 113.1 | 5.97% | 0.040 | 0.001 | - |
| Historical | 99% | 46 | 22.6 | 2.03% | 0.000 | 0.000 | yellow |
| Parametric (normal) | 95% | 129 | 113.1 | 5.70% | 0.133 | 0.000 | - |
| Parametric (normal) | 99% | 49 | 22.6 | 2.17% | 0.000 | 0.000 | yellow |
| Cornish-Fisher | 95% | 126 | 113.1 | 5.57% | 0.221 | 0.003 | - |
| Cornish-Fisher | 99% | 31 | 22.6 | 1.37% | 0.094 | 0.000 | green |

<details>
<summary>TLT</summary>

**TLT**, 2017-11-20 to 2026-11-19

| Method | Conf. | Exceptions | Expected | Rate | Kupiec p | Christoffersen cc p | Basel (last 250 d) |
|---|---|---|---|---|---|---|---|
| Historical | 95% | 128 | 113.1 | 5.66% | 0.159 | 0.083 | - |
| Historical | 99% | 32 | 22.6 | 1.41% | 0.062 | 0.006 | green |
| Parametric (normal) | 95% | 113 | 113.1 | 5.00% | 0.992 | 0.213 | - |
| Parametric (normal) | 99% | 32 | 22.6 | 1.41% | 0.062 | 0.006 | yellow |
| Cornish-Fisher | 95% | 123 | 113.1 | 5.44% | 0.346 | 0.170 | - |
| Cornish-Fisher | 99% | 29 | 22.6 | 1.28% | 0.196 | 0.009 | green |

</details>

<details>
<summary>LQD</summary>

**LQD**, 2017-11-20 to 2026-11-19

| Method | Conf. | Exceptions | Expected | Rate | Kupiec p | Christoffersen cc p | Basel (last 250 d) |
|---|---|---|---|---|---|---|---|
| Historical | 95% | 129 | 113.1 | 5.70% | 0.133 | 0.001 | - |
| Historical | 99% | 39 | 22.6 | 1.72% | 0.002 | 0.000 | green |
| Parametric (normal) | 95% | 118 | 113.1 | 5.22% | 0.639 | 0.000 | - |
| Parametric (normal) | 99% | 43 | 22.6 | 1.90% | 0.000 | 0.000 | green |
| Cornish-Fisher | 95% | 126 | 113.1 | 5.57% | 0.221 | 0.000 | - |
| Cornish-Fisher | 99% | 28 | 22.6 | 1.24% | 0.273 | 0.001 | green |

</details>

<details>
<summary>HYG</summary>

**HYG**, 2017-11-20 to 2026-11-19

| Method | Conf. | Exceptions | Expected | Rate | Kupiec p | Christoffersen cc p | Basel (last 250 d) |
|---|---|---|---|---|---|---|---|
| Historical | 95% | 134 | 113.1 | 5.92% | 0.050 | 0.000 | - |
| Historical | 99% | 41 | 22.6 | 1.81% | 0.000 | 0.000 | green |
| Parametric (normal) | 95% | 125 | 113.1 | 5.53% | 0.259 | 0.000 | - |
| Parametric (normal) | 99% | 60 | 22.6 | 2.65% | 0.000 | 0.000 | green |
| Cornish-Fisher | 95% | 142 | 113.1 | 6.28% | 0.007 | 0.000 | - |
| Cornish-Fisher | 99% | 30 | 22.6 | 1.33% | 0.137 | 0.008 | green |

</details>

### What the chart shows

The backtest applies all of the above to TLT (long Treasuries), LQD (investment-grade credit), HYG (high yield) and their equal-weight portfolio, over 2,262 tested days from 2017-11-20 to 2026-11-19. The chart for the portfolio is the best way into the numbers:

![Equal-weight portfolio: daily returns against the 99% historical VaR](images/var_backtest_portfolio.png)

How to read it: grey bars are daily returns, the blue line is $-\text{VaR}$ (the loss the model said would not be exceeded), red dots are exceptions. Three things stand out, and each one maps to a concept from this guide.

**Exceptions cluster** (section 6). March 2020 alone produces six exceptions within a few days, the 2022 rate shock another long series, April 2025 a group of three. This is why the Christoffersen independence test rejects every 99% model in the results (highest p-value 0.010), including Cornish-Fisher, the one that gets the count right.

**The VaR line lags, then overreacts.** The line only drops after the crash, once the crash days are inside the window. It then stays at its widest for exactly 250 trading days and falls off a cliff in March 2021, the day March 2020 leaves the window. This is the "every day counts equally" assumption from section 2.4, made visible.

**Fat tails break the normal model** (section 2.2). At 99%, parametric VaR is beaten 2.65% of the time on HYG, more than twice the promise, while Cornish-Fisher, which corrects for fat tails, passes the count test (Kupiec) on all four instruments.

The conclusion follows from the three tests together. The tail **shape** problem is fixed by Cornish-Fisher; the **timing** problem is fixed by none of the three models, because none of them weights recent days more than old ones. A model that does (EWMA volatility scaling, filtered historical simulation, GARCH) is the natural next step, and this backtest is the tool that will tell whether it actually helps.

---

Previous: [The Basel traffic light](Basel-Traffic-Light) | Next: [How to use the system](Using-the-Backtest)
