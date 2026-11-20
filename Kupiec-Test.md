## 5. Test 1: Kupiec, is the number of exceptions right?

Kupiec's **proportion of failures (POF)** test (1995) checks promise 1 only.

### 5.1 Formula

With $n$ days tested, $x$ exceptions observed, $p$ the promised exception probability and $\hat p = x/n$ the observed rate:

$$
LR_{\text{pof}} = -2 \Big[ (n-x)\ln(1-p) + x \ln p \Big] + 2 \Big[ (n-x)\ln(1-\hat p) + x \ln \hat p \Big]
$$

The first bracket is the log-likelihood of the data if the true rate is $p$ (the model is right); the second is the log-likelihood with the best possible rate, the observed one. Under $H_0$, $LR_{\text{pof}}$ follows a chi-squared with 1 degree of freedom.

Edge cases: with $x = 0$ or $x = n$, a term like $0 \times \ln 0$ appears. By convention it equals 0 (the limit of $x \ln x$ as $x \to 0$), which the code implements in `_xlogy`.

### 5.2 Worked example

One year of a 99% VaR: $n = 250$, $x = 5$, $p = 0.01$, so $\hat p = 0.02$.

| Step | Value |
|---|---|
| $\ln L(p) = 245 \ln 0.99 + 5 \ln 0.01$ | $-25.488$ |
| $\ln L(\hat p) = 245 \ln 0.98 + 5 \ln 0.02$ | $-24.510$ |
| $LR = -2(-25.488 + 24.510)$ | $1.957$ |
| $p$-value $= P(\chi^2_1 > 1.957)$ | $0.162$ |

$0.162 > 0.05$: **not rejected**. Twice the expected number of exceptions over one year is still plausible luck.

```python
>>> from macro_quant.analytics.backtest import kupiec_pof
>>> kupiec_pof(250, 5, 0.01)
CoverageTest(statistic=1.956809788230622, p_value=0.1618549171960387, reject_5pct=False)
```

### 5.3 The whole picture on one year

The p-value for every possible count on 250 days at 99% (2.5 expected):

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/kupiec_pvalues-dark.svg">
  <img alt="Kupiec p-value for 0 to 10 exceptions over 250 days; 0 and 7 or more are rejected" src="images/kupiec_pvalues-light.svg" width="720">
</picture>

| Exceptions | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Kupiec p | **0.025** | 0.278 | 0.742 | 0.758 | 0.381 | 0.162 | 0.059 | **0.019** | **0.005** | **0.001** | **0.000** |

Two things to notice. **Zero exceptions is rejected** ($p = 0.025$): a model that is never beaten is too conservative, and Kupiec penalises both directions. And on the high side, a model needs 7 exceptions in a year before Kupiec rejects it.

### 5.4 How much data does Kupiec need?

That last point is a real limitation. Suppose a model is actually wrong by a factor of two: it is beaten 2% of the time instead of 1%. How often would Kupiec catch it? Computed exactly from the binomial distribution:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/kupiec_power-dark.svg">
  <img alt="Probability that Kupiec rejects a 99% VaR that is really beaten 2% of the time, against the number of days tested: 24% at 250 days, 78% at 1,000, 98% at 2,262" src="images/kupiec_power-light.svg" width="720">
</picture>

The curve climbs in steps rather than smoothly because exception counts are whole numbers: the rejection threshold jumps from one count to the next as the sample grows.

| Days tested | Chance of catching the bad model (power) | False alarm rate on a correct model |
|---|---|---|
| 250 (1 year) | 24% | 9.5% |
| 1,000 (4 years) | 78% | 5.5% |
| 2,262 (9 years, the README setup) | 98% | 4.4% |

On a single year, Kupiec misses a model that is twice too optimistic three times out of four. This is why the README results use nine years of tested days, and why the Basel rule (section 8) is a coarse traffic light rather than a fine-grained test. (The false alarm rate is not exactly 5% because exception counts are whole numbers.)

---

Previous: [Why backtest, and just enough statistics](Why-Backtest) | Next: [Christoffersen: do exceptions come in bunches?](Christoffersen-Tests)
