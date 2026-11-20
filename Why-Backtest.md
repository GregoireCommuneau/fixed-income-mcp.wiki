## 3. Why a VaR must be backtested

A VaR is a **falsifiable promise**. A 99% VaR promises two things:

1. **Right frequency.** The loss exceeds VaR on about 1% of days. Not 2%, but not 0.1% either: a VaR that is never beaten is too conservative and ties up capital for nothing.
2. **No clustering.** The bad days are spread out at random. If an exception today makes one tomorrow more likely, the model is too slow to react when markets change, which is exactly when you need it.

A **backtest** checks both promises against what actually happened.

### 3.1 Exceptions and the hit sequence

A day is an **exception** (also called a breach or violation) when the realised loss is larger than the VaR forecast for that day:

$$
I_t = \begin{cases} 1 & \text{if } r_t < -\text{VaR}_t \\ 0 & \text{otherwise} \end{cases}
$$

The list $I_1, I_2, \dots, I_n$ of zeros and ones is the **hit sequence**. Everything that follows is a test on this sequence. In code: `exceptions(returns, var)` returns it as a boolean Series.

### 3.2 Out-of-sample: never let the model see the answer

The VaR for day $t$ must be computed only from returns **strictly before** $t$. Otherwise the crash of day $t$ would already be in the window used to forecast it, and the model would look better than it is. This is called **look-ahead bias**, and it is the most common way to fake a good backtest.

`rolling_var(returns, method, confidence, window=250)` slides a 250-day window one day at a time:

```
day:      1 ............... 250 | 251
          [ window for day 251 ]  ^ forecast VaR(251), then compare with r(251)

day:      2 ................ 251 | 252
           [ window for day 252 ]  ^ forecast VaR(252), compare with r(252)
...
```

The first 250 days only seed the window and are never tested. A test in the suite (`test_rolling_var_has_no_look_ahead`) changes every return from day 300 on and checks that the VaR forecasts up to day 300 do not move by a single digit.

## 4. Just enough statistics: hypothesis tests and p-values

Suppose a 99% VaR was beaten 5 times in 250 days, where 2.5 were expected. Is the model wrong, or was it bad luck? Some randomness is unavoidable: even a perfect model will not produce exactly 2.5 exceptions. A **hypothesis test** turns this into a number.

- The **null hypothesis** $H_0$ is "the model is correct".
- We compute a **test statistic** that measures how far the data are from what $H_0$ predicts. Larger means further.
- The **p-value** is the probability that a correct model would produce a statistic at least this large by pure luck.

**Decision rule used throughout MacroQuant:** if $p < 0.05$, reject the model (it is called "rejection at the 5% level"). In the code this is the field `reject_5pct`.

Two consequences to keep in mind:

- A correct model is still rejected **5% of the time** (a "false alarm"). Run 20 tests and you should expect one false rejection.
- "Not rejected" does not mean "proven correct". It means "the data are not strong enough to say it is wrong". With few observations, a test can miss a bad model (section 5.4).

### Likelihood ratio, in one sentence

All three tests below are **likelihood ratio (LR)** tests. The *likelihood* of a hypothesis is the probability it assigns to the data actually observed. The LR statistic compares the best explanation allowed under $H_0$ with the best explanation without restriction:

$$
LR = -2 \left[ \ln L(H_0) - \ln L(\text{best fit}) \right] \geq 0
$$

If $H_0$ explains the data almost as well as the best fit, $LR$ is close to 0. Statistical theory says that, when $H_0$ is true, $LR$ follows a **chi-squared distribution** whose "degrees of freedom" equal the number of constraints $H_0$ imposes. That is how a statistic becomes a p-value: `scipy.stats.chi2.sf(LR, dof)`. Useful landmarks: at 1 degree of freedom, $LR > 3.84$ means $p < 0.05$; at 2 degrees, $LR > 5.99$.

---

Previous: [Value at Risk and the three models](Value-at-Risk) | Next: [Kupiec: is the number of exceptions right?](Kupiec-Test)
