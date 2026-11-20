## 6. Test 2: Christoffersen, do exceptions come in bunches?

Kupiec only counts. A model could have exactly 1% exceptions, all of them in the same three weeks of a crisis. Christoffersen's **independence test** (1998) checks promise 2.

### 6.1 Transition counts

Look at every pair of consecutive days (yesterday, today) in the hit sequence and count the four possible transitions:

|  | today: no exception | today: exception |
|---|---|---|
| **yesterday: no exception** | $n_{00}$ | $n_{01}$ |
| **yesterday: exception** | $n_{10}$ | $n_{11}$ |

From them, two conditional probabilities:

$$
\pi_{01} = \frac{n_{01}}{n_{00}+n_{01}} \quad \text{(exception after a quiet day)}
\qquad
\pi_{11} = \frac{n_{11}}{n_{10}+n_{11}} \quad \text{(exception after an exception)}
$$

and the overall rate $\pi = \dfrac{n_{01}+n_{11}}{n_{00}+n_{01}+n_{10}+n_{11}}$.

If exceptions are independent, yesterday tells you nothing: $\pi_{01} = \pi_{11}$. If they cluster, $\pi_{11}$ is much larger than $\pi_{01}$.

### 6.2 Formula

$$
\ln L(\pi) = (n_{00}+n_{10})\ln(1-\pi) + (n_{01}+n_{11})\ln \pi
$$

$$
\ln L(\pi_{01},\pi_{11}) = n_{00}\ln(1-\pi_{01}) + n_{01}\ln\pi_{01} + n_{10}\ln(1-\pi_{11}) + n_{11}\ln\pi_{11}
$$

$$
LR_{\text{ind}} = -2\left[\ln L(\pi) - \ln L(\pi_{01},\pi_{11})\right] \sim \chi^2_1
$$

When a cell is empty (for example no exception was ever followed by another, $n_{11} = 0$), the same $0 \ln 0 = 0$ convention applies, and when no exception was ever followed by anything ($n_{10}+n_{11} = 0$, the last day is the only exception) $\pi_{11}$ is set to 0 so the statistic stays finite.

### 6.3 Worked example

A 30-day hit sequence with two pairs of back-to-back exceptions:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hit_sequence-dark.svg">
  <img alt="Thirty day cells with exceptions on days 11, 12, 16 and 17, forming two back-to-back pairs" src="images/hit_sequence-light.svg" width="720">
</picture>

The same sequence as zeros and ones:

```
0 0 0 0 0 0 0 0 0 0 | 1 1 0 0 0 1 1 0 0 0 | 0 0 0 0 0 0 0 0 0 0
```

| Quantity | Value |
|---|---|
| $n_{00}, n_{01}, n_{10}, n_{11}$ | 23, 2, 2, 2 |
| $\pi_{01} = 2/25$ | 0.08 |
| $\pi_{11} = 2/4$ | 0.50 |
| $\pi = 4/29$ | 0.138 |
| $\ln L(\pi)$ | $-11.635$ |
| $\ln L(\pi_{01},\pi_{11})$ | $-9.742$ |
| $LR_{\text{ind}}$ | 3.785 |
| p-value | 0.0517 |

An exception is six times more likely right after another one (50% against 8%), yet with only 30 days the test stops just short of rejecting ($0.0517 > 0.05$). Again: small samples make tests weak.

```python
>>> from macro_quant.analytics.backtest import christoffersen_independence
>>> hits = [0]*10 + [1, 1, 0, 0, 0, 1, 1, 0, 0, 0] + [0]*10
>>> christoffersen_independence(hits)
CoverageTest(statistic=3.785365973937399, p_value=0.0517026026897345, reject_5pct=False)
```

Independence can also be rejected in the other direction: exceptions that are *too regularly* spread out (fewer back-to-back pairs than chance would give). On the synthetic normal series used in the tests, one seed produced only 1 back-to-back pair where about 6.5 were expected, and independence was rejected at 95% for that reason. Repeated over 40 independent normal series, the rejection rate was 7.5%, consistent with the nominal 5% false alarm rate: that seed was simply unlucky.

## 7. Test 3: conditional coverage, both at once

Christoffersen's **conditional coverage** test simply adds the two statistics:

$$
LR_{cc} = LR_{\text{pof}} + LR_{\text{ind}} \sim \chi^2_2
$$

Two degrees of freedom because it tests two constraints at once (right rate *and* independence). It is the single best summary of whether a VaR model works, and the column the README results lead with.

On the example of section 6.3 with $p = 0.05$: $LR_{\text{pof}} = 3.073$ (p = 0.080) and $LR_{\text{ind}} = 3.785$ (p = 0.052). Neither rejects on its own, but together $LR_{cc} = 6.858$, p = **0.032**: rejected. Two pieces of weak evidence pointing the same way add up.

---

Previous: [Kupiec: is the number of exceptions right?](Kupiec-Test) | Next: [The Basel traffic light](Basel-Traffic-Light)
