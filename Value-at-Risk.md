## 1. Value at Risk in one paragraph

You hold a portfolio worth \$1,000,000. Tomorrow it will gain or lose some amount you cannot know in advance. **Value at Risk (VaR)** answers one precise question:

> What loss will I *not* exceed tomorrow, with 99% confidence?

If the answer is "\$23,000", it means: on 99 days out of 100 the loss should stay below \$23,000, and on about 1 day in 100 it will be worse. VaR says nothing about *how much* worse that bad day is (that is the job of Expected Shortfall, also called CVaR, which MacroQuant also computes).

Formally, call $r$ tomorrow's return (a fraction: $-0.02$ means a 2% loss) and $c$ the confidence level (0.95 or 0.99). VaR is the number such that

$$
P\left(r < -\text{VaR}\right) = 1 - c = p
$$

$p$ is the **exception probability**: 5% at 95% confidence, 1% at 99%. In MacroQuant, VaR is reported as a **positive fraction of the portfolio** (`VaRResult.var_pct`), so a VaR of 0.0233 means "2.33% of the portfolio".

Graphically, VaR is a point on the left tail of the distribution of returns, the point that leaves exactly $p$ of the probability to its left:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/var_tail-dark.svg">
  <img alt="Normal distribution of daily returns with the left 1% shaded; VaR 99% sits at -2.33%" src="images/var_tail-light.svg" width="720">
</picture>

The entire difficulty is that we do not know this distribution. We only see the past, and each VaR model is a different guess at the shape of the left tail.

## 2. The three VaR models in MacroQuant

All three live in `macro_quant/analytics/risk.py` (`RiskEngine.var_historical`, `var_parametric`, `var_cornish_fisher`). Each one takes a window of past daily returns and returns a VaR.

### 2.1 Historical VaR: trust the past as it was

Sort the past returns from worst to best and read off the one that has 1% of the observations below it. No assumption about the shape of the distribution.

$$
\text{VaR}_{\text{hist}} = - Q_{p}(r_1, \dots, r_n)
$$

where $Q_p$ is the empirical $p$-quantile (numpy's `percentile`, which interpolates linearly between neighbours).

**Example.** With a window of 250 returns at 99%, the quantile sits at position $(250-1)\times 0.01 = 2.49$ in the sorted list (counting from 0), so the VaR is an interpolation between the 3rd and the 4th worst day of the year. That is the weak spot of this method: the whole 99% VaR rests on two or three observations. One more crash in the window and it jumps; the crash leaves the window 250 days later and it drops.

### 2.2 Parametric VaR: assume a bell curve

Assume returns follow a normal distribution, estimate its mean $\mu$ and standard deviation $\sigma$ from the window, and read the quantile from the normal table:

$$
\text{VaR}_{\text{param}} = -(\mu + z_p \sigma)
$$

$z_p$ is the standard normal quantile: $z_{0.05} = -1.645$, $z_{0.01} = -2.326$.

**Example.** $\mu = 0$, $\sigma$ = 1% daily, 99% confidence:

$$
\text{VaR} = -(0 + (-2.326) \times 0.01) = 0.02326
$$

That is 2.33% of the portfolio: on \$1,000,000, \$23,263. Smooth and stable, but if real returns have **fat tails** (big moves more frequent than the bell curve says, which is the rule in credit markets), this VaR is too small and gets beaten too often. The figure compares a normal distribution with a fat-tailed one of exactly the same volatility: beyond the normal 99% VaR, the fat-tailed market puts 1.51% of days instead of 1%, so a normal VaR would be beaten half as often again as it promises.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/fat_tails-dark.svg">
  <img alt="Left tail of a normal and a fat-tailed distribution with the same volatility; beyond the normal VaR the fat-tailed one leaves 1.51% of days instead of 1%" src="images/fat_tails-light.svg" width="720">
</picture>

### 2.3 Cornish-Fisher VaR: bend the bell curve

Keep the parametric formula but replace $z_p$ by a corrected quantile that accounts for the two ways real returns differ from a bell curve:

- **Skewness** $S$: asymmetry. Negative skew means the big moves are mostly losses.
- **Excess kurtosis** $K$: fat tails. 0 for a normal distribution, positive when extreme days are more frequent.

$$
z_{cf} = z + \frac{(z^2-1) S}{6} + \frac{(z^3-3z) K}{24} - \frac{(2z^3-5z) S^2}{36}
\qquad
\text{VaR}_{cf} = -(\mu + z_{cf} \sigma)
$$

**Example.** Same $\mu = 0$, $\sigma$ = 1%, 99%, but now $S = -0.5$ and $K = 3$ (typical of a credit ETF):

| Term | Value |
|---|---|
| $z$ | $-2.326$ |
| $(z^2-1)S/6$, skew correction | $-0.368$ |
| $(z^3-3z)K/24$, fat-tail correction | $-0.701$ |
| $-(2z^3-5z)S^2/36$, second-order skew | $+0.094$ |
| $z_{cf}$ | $-3.301$ |

The VaR goes from 2.33% to **3.30%**: about 42% larger, purely because the tails are fatter and skewed toward losses.

### 2.4 Summary

| Model | Assumption | Strength | Weakness |
|---|---|---|---|
| Historical | the next year looks like the last one | no shape assumption | 99% VaR rests on 2 or 3 points; jumps when a crash enters or leaves the window |
| Parametric | returns are normal | smooth, stable | underestimates fat tails |
| Cornish-Fisher | normal, corrected for skew and kurtosis | captures fat tails | skew and kurtosis are themselves noisy on 250 days |

All three share one more assumption, which will matter in section 9: every day of the window counts **equally**. A calm day eleven months ago weighs as much as yesterday's turmoil.

---

Next: [Why backtest, and just enough statistics](Why-Backtest)
