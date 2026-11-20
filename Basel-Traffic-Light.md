## 8. The Basel traffic light

Banks regulated under the Basel framework must backtest their 99% one-day VaR on the last 250 trading days, and the number of exceptions decides a penalty. The rule does not use a p-value; it asks where the count sits in the distribution of counts that a **correct** model would produce.

If the model is correct, each day is an independent coin flip with probability 1% of an exception, so the count follows a **binomial distribution** $\text{Bin}(250, 0.01)$. Its cumulative probability $P(X \leq x)$ decides the zone:

- **green** if $P(X \leq x)$ is below 95%
- **yellow** if between 95% and 99.99%
- **red** if $P(X \leq x)$ is 99.99% or more

| Exceptions in 250 days | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Probability of exactly that many | 8.1% | 20.5% | 25.7% | 21.5% | 13.4% | 6.7% | 2.7% | 1.0% | 0.3% | 0.08% | 0.02% |
| Cumulative $P(X \leq x)$ | 8.1% | 28.6% | 54.3% | 75.8% | 89.2% | 95.9% | 98.6% | 99.6% | 99.9% | 99.975% | 99.995% |
| Zone | green | green | green | green | green | yellow | yellow | yellow | yellow | yellow | red |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/basel_zones-dark.svg">
  <img alt="Binomial probability of 0 to 12 exceptions in 250 days for a correct 99% VaR, coloured by Basel zone: green 0 to 4, yellow 5 to 9, red 10 or more" src="images/basel_zones-light.svg" width="720">
</picture>

So: **0 to 4 green, 5 to 9 yellow, 10 or more red**. In the Basel framework (1996, carried into Basel II) the zone raises the multiplier applied to VaR when computing market-risk capital, from 3 in the green zone up to 4 in the red zone. (Those multiplier values come from the regulatory text, not from this project's code.)

```python
>>> from macro_quant.analytics.backtest import basel_zone
>>> basel_zone(6)
'yellow'
```

In MacroQuant the Basel zone is reported only at 99% and computed on the **last 250 tested days**, so it describes the most recent year, not the whole history. On fewer than 250 tested days it is `None`.

---

Previous: [Christoffersen: do exceptions come in bunches?](Christoffersen-Tests) | Next: [Results on 10 years of bond ETF data](Real-Results)
