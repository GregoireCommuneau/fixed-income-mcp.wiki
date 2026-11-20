# MacroQuant wiki: VaR backtesting, from zero

A guide to the theory behind MacroQuant's `backtest_var` tool: what Value at Risk is, how the three VaR models in the project compute it, how a backtest decides whether a model can be trusted, and how to run one yourself.

No prior statistics is assumed beyond "an average" and "a standard deviation". Every number in the worked examples was produced by the project's own code (`macro_quant/analytics/backtest.py`), so you can rerun them and get the same digits.

## Reading path

Read the pages in order: each one builds on the previous. If you only have ten minutes, read [Value at Risk](Value-at-Risk), then jump to [Results](Real-Results) and come back to the tests when a column of the tables is unclear.

| # | Page | Covers | Sections |
|---|---|---|---|
| 1 | [Value at Risk and the three models](Value-at-Risk) | Value at Risk in one paragraph, The three VaR models in MacroQuant | 1-2 |
| 2 | [Why backtest, and just enough statistics](Why-Backtest) | Why a VaR must be backtested, Just enough statistics: hypothesis tests and p-values | 3-4 |
| 3 | [Kupiec: is the number of exceptions right?](Kupiec-Test) | Test 1: Kupiec, is the number of exceptions right? | 5 |
| 4 | [Christoffersen: do exceptions come in bunches?](Christoffersen-Tests) | Test 2: Christoffersen, do exceptions come in bunches?, Test 3: conditional coverage, both at once | 6-7 |
| 5 | [The Basel traffic light](Basel-Traffic-Light) | The Basel traffic light | 8 |
| 6 | [Results on 10 years of bond ETF data](Real-Results) | Reading the real results | 9 |
| 7 | [How to use the system](Using-the-Backtest) | How to use the system | 10 |
| 8 | [Pitfalls, glossary, references](Pitfalls-Glossary-References) | Pitfalls, Glossary, References | 11-13 |

Section numbers are kept across pages, so "section 5.4" always means the same place.

The code lives in `macro_quant/analytics/backtest.py`; the MCP tool is `backtest_var`.
