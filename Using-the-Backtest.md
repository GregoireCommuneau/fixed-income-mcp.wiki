## 10. How to use the system

### 10.1 Through the assistant (MCP)

With the MCP server running (`python macro_quant/main.py --serve`, already configured in `.mcp.json` for Claude Code), just ask in plain language:

```
> Backtest the VaR models on HYG over the last 10 years
> Run a VaR backtest on an equal-weight portfolio of TLT, IEF and LQD at 97.5% and 99%
> Which VaR model would have held up best on LQD since 2018?
```

The assistant calls the tool `backtest_var` with these parameters, all optional:

| Parameter | Default | Meaning |
|---|---|---|
| `tickers` | `["TLT", "LQD", "HYG"]` | One ticker: backtest that ETF. Several: their equal-weight portfolio, rebalanced daily. |
| `years` | 10 | Years of daily history loaded from Yahoo. The first `window` days only seed the window. |
| `confidences` | `[0.95, 0.99]` | Each strictly between 0 and 1. |
| `window` | 250 | Rolling estimation window, in trading days. Minimum 30. |

It returns JSON with:

- `results`: one entry per method and confidence, with `n_exceptions`, `expected_exceptions`, `exception_rate`, and for each test (`kupiec`, `independence`, `conditional_coverage`) its `statistic`, `p_value` and `reject_5pct`, plus `basel_zone` at 99%.
- `summary`: the same as a text table (see below).
- `chart`: path to a PNG like the one above, for historical VaR at 99% (or the highest confidence requested).

Errors come back as JSON too, for instance a confidence of 1.5 (`ValueError: confidence 1.5 must be strictly between 0 and 1`) or a ticker with less history than the window (`ValueError: window of 250 days exceeds the 120 available observations`).

### 10.2 From Python

The backtest is a set of pure functions on a pandas Series of daily returns: no network, no files. You can feed it anything, including made-up data, which is the best way to build intuition. This snippet backtests fat-tailed fake returns (Student-t with 3 degrees of freedom):

```python
import numpy as np
import pandas as pd

from macro_quant.analytics.backtest import backtest_var

rng = np.random.default_rng(42)
returns = pd.Series(rng.standard_t(3, 2000) * 0.006)   # fat-tailed fake returns

result = backtest_var(returns, "fat-tailed demo")
print(result.describe())
```

Output:

```
VaR backtest: fat-tailed demo | 250 to 1999 | rolling window 250 days
method           conf    obs   exc  expected    rate  Kupiec p   Indep p     CC p  Basel
----------------------------------------------------------------------------------------
historical        95%   1750    92      87.5   5.26%     0.624     0.679    0.814  -
historical        99%   1750    22      17.5   1.26%     0.299     0.454    0.440  green
parametric        95%   1750    76      87.5   4.34%     0.197     0.421    0.315  -
parametric        99%   1750    37      17.5   2.11%     0.000     0.810    0.000  yellow
cornish_fisher    95%   1750    92      87.5   5.26%     0.624     0.939    0.884  -
cornish_fisher    99%   1750    11      17.5   0.63%     0.094     0.709    0.229  green
p < 0.05 rejects the model at the 5% level.
```

Read it with the guide: on fat tails the normal model is beaten twice as often as promised at 99% (37 against 17.5, Kupiec p = 0.000), while independence is fine (the fake returns have no clustering by construction). Cornish-Fisher overcorrects slightly here (11 against 17.5) but stays within what luck allows (p = 0.094).

Individual results are on `result.results`:

```python
cf99 = next(m for m in result.results if m.method == "cornish_fisher" and m.confidence == 0.99)
cf99.n_exceptions, cf99.kupiec.p_value, cf99.basel     # (11, 0.0937, 'green')
```

The building blocks can be used one by one:

| Function | Does |
|---|---|
| `rolling_var(returns, method, confidence, window=250)` | Out-of-sample VaR series, one value per tested day |
| `exceptions(returns, var)` | Hit sequence (True on exception days) |
| `kupiec_pof(n_obs, n_exceptions, p)` | Section 5 |
| `christoffersen_independence(hits)` | Section 6 |
| `christoffersen_cc(hits, p)` | Section 7 |
| `basel_zone(n_exceptions, n_obs=250, p=0.01)` | Section 8 |
| `portfolio_returns({ticker: close_prices, ...})` | Equal-weight daily returns on common dates |
| `chart_var_backtest(result, method, confidence)` (in `analytics/charts.py`) | The chart, returns the PNG path |

### 10.3 Reproducing the README results

```bash
pip install -e ".[dev]"
python scripts/var_backtest_report.py      # needs network (Yahoo)
```

It prints one Markdown table per instrument and writes `docs/images/var_backtest_portfolio.png`. The figures of this guide come from `python scripts/guide_figures.py` (offline): every number they draw is computed by the project's code or by scipy's exact distributions. The setup (instruments, 10 years, window 250, 95% and 99%) is fixed in the script on purpose: changing it until the results look good would defeat the point of a backtest.

### 10.4 Running the tests

```bash
pytest macro_quant/tests/test_backtest.py -q
```

The tests are the best executable summary of this guide. They check the formulas against hand-computed values (sections 5.2 and 6.3), the edge cases (zero exceptions, no transition out of an exception), the absence of look-ahead, and three behaviours on synthetic data with known properties: normal returns do not reject the normal model, fat-tailed returns do, and volatility clustering (a GARCH process) makes the independence test reject.

---

Previous: [Results on 10 years of bond ETF data](Real-Results) | Next: [Pitfalls, glossary, references](Pitfalls-Glossary-References)
