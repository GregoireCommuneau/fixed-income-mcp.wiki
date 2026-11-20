## 11. Pitfalls

- **Many tests, some false alarms.** The README results run 24 tests at the 5% level per test type. Even with perfect models, about one rejection in twenty is luck. Look for patterns (all 99% models fail on credit) rather than at a single cell.
- **"Not rejected" is weak on short histories.** One year of data cannot tell a 1% model from a 2% model (section 5.4). Prefer long backtests.
- **Too few exceptions is also a failure.** A VaR that is never beaten is overstating risk.
- **Basel zone versus Kupiec.** They answer different questions: the Basel zone looks at the last 250 days only, Kupiec at the whole history. A model can be green today and rejected over nine years, or the reverse.
- **Data gaps.** Missing returns are dropped before the window is built, never counted as exceptions. In a portfolio, only dates where every ticker traded are kept.
- **Short histories.** A ticker with less than `window + 1` daily returns cannot be backtested; the tool raises a clear error instead of returning empty results.
- **Tiny windows.** A window under 30 days is refused: Cornish-Fisher needs at least 4 points to estimate kurtosis, and a VaR that cannot be computed would otherwise silently count as "never beaten".

## 12. Glossary

| Term | Meaning |
|---|---|
| VaR (Value at Risk) | Loss not exceeded with probability $c$ over one day |
| Confidence $c$ | 95% or 99%; $p = 1 - c$ is the promised exception probability |
| Exception, breach, violation | A day where the loss exceeded VaR |
| Hit sequence | The 0/1 list of exceptions, day by day |
| Out-of-sample | Forecast built only from data before the forecast day |
| Look-ahead bias | Using information from the future, makes a backtest look better than reality |
| Fat tails, excess kurtosis | Extreme moves more frequent than under a normal distribution |
| Skewness | Asymmetry of returns; negative means large moves are mostly losses |
| Volatility clustering | Calm and turbulent periods each tend to persist |
| p-value | Probability a correct model would look at least this bad by luck |
| Likelihood ratio (LR) | Statistic comparing the best fit under $H_0$ with the best fit overall |
| Chi-squared ($\chi^2$) | Distribution of LR statistics when $H_0$ is true |
| Power | Probability a test catches a model that is actually wrong |
| POF | Proportion of failures (Kupiec test) |
| Conditional coverage | Right rate and independence tested together |
| Expected Shortfall, CVaR | Average loss on the days beyond VaR |

## 13. References

- Kupiec, P. (1995). *Techniques for verifying the accuracy of risk measurement models.* Journal of Derivatives, 3(2), 73-84.
- Christoffersen, P. (1998). *Evaluating interval forecasts.* International Economic Review, 39(4), 841-862.
- Basel Committee on Banking Supervision (1996). *Supervisory framework for the use of "backtesting" in conjunction with the internal models approach to market risk capital requirements.*
- Jorion, P. *Value at Risk: The New Benchmark for Managing Financial Risk.* McGraw-Hill. Chapter on backtesting: the most readable textbook treatment.
- Cornish, E. A. and Fisher, R. A. (1938). *Moments and cumulants in the specification of distributions.* Revue de l'Institut International de Statistique, 5(4), 307-320.

---

Previous: [How to use the system](Using-the-Backtest)
