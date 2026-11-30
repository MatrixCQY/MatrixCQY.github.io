---
title: "factor_lab — A Reproducibility Framework for Published Equity Factors"
excerpt: "An independent factor-research stack built to answer one question: how many published sell-side equity factors survive a careful replication and a proper multiple-testing correction? Includes a live 29-panel factor dashboard."
collection: portfolio
order: 3
---

`factor_lab` is a self-contained **cross-sectional** equity factor research stack for the A-share universe: monthly rebalanced sorts, evaluated by cross-sectional IC and long–short spreads. It is built around one question:

> Of the factors published in sell-side quantitative research, how many survive an **independent replication** and a **proper multiple-testing correction**?

This is the domestic-market analogue of the replication literature (Harvey, Liu & Zhu, 2016; Hou, Xue & Zhang, 2020), applied to Chinese A-shares. The answer depends on details that summary tables rarely report: point-in-time discipline, the neutralisation scheme, transaction costs, and how many candidates were searched before the winner was chosen. So the whole pipeline had to be built.

**[→ Open a live factor dashboard](https://kb.matrixcqy.org/dashboards/htsc_turn_1m)**

## 1. Data Layer

Every module is checked against a naive implementation and an explicit look-ahead test.

| Component | What it does | Verification |
| :--- | :--- | :--- |
| Trading calendar | Master calendar plus a whole-library check | Detected **29 panels contaminated with 4,261 non-trading days each** |
| Point-in-time expansion | Financial statements from report-period to daily frequency | Matches a naive implementation; **zero look-ahead violations** |
| Price adjustment | Back-adjusted prices and returns | `fwd1[t] == ret[t+1]` holds exactly; **15 adjustment-factor defects** flagged and masked |
| Universes | 9 index universes plus a tradability mask | CSI 300 **first and last constituent sets overlap in only 124 of 300 names** |
| Barra CNE5 | Style exposures, industry dummies, factor returns | Industries mutually exclusive; design matrix full rank, 40/40 |
| Minute bars | 12 daily statistics derived from intraday bars | Reconciled against daily aggregates to a **median ratio of 1.0000** |

Minute-bar statistics use the continuous session only; the opening and closing call auctions are excluded.

## 2. Operator and Expression Layer

33 time-series operators and 13 cross-sectional operators, exposed through a **factor expression DSL** with 53 operators:

```python
f = evaluate("-1 * ts_mean(turn, 20)", env)     # 20-day turnover factor
```

The DSL parses to an AST against a whitelist, with **no `eval`**. Ten adversarial expressions written to break out of it are all rejected. The WLS neutralisation satisfies its first-order condition `X'Wε = 0` to **3.9 × 10⁻¹³**, and the multivariate rolling-regression residual operator agrees with `lstsq` everywhere.

## 3. Evaluation Layer

- **IC / RankIC with Newey–West HAC standard errors**, because monthly IC series are autocorrelated and heteroskedastic. Output matches `statsmodels` exactly.
- **Layered backtest** with turnover and transaction-cost modelling, including drift.
- **Multiple-testing suite**: Benjamini–Hochberg FDR, Probabilistic Sharpe Ratio, **Deflated Sharpe Ratio**, and Hansen's SPA test. BH is cross-checked against `statsmodels`; the `E[max SR]` term inside DSR is verified by Monte Carlo.

## 4. Result

**Full library.** 406 factor records from 30 batches, deduplicated to **341 distinct expressions** and re-run on one common window, so that the multiple-testing correction uses the true number of trials. Deduplication matters: `-1 * ts_return(close, 20)` alone is registered 10 times.

| Criterion | Result |
| :--- | :--- |
| Unadjusted *p* < 0.05 | 277 / 341 |
| Benjamini–Hochberg FDR, *q* ≤ 0.05 | 276 / 341 |
| **Deflated Sharpe Ratio > 0.95** (N = 341) | **0 / 341** |

Across 341 trials, the expected maximum annualised Sharpe under pure luck is ≈ 2.6. No factor's Barra-neutralised long–short Sharpe reaches that level, and the DSR count stays at zero whether N is set to 341, 636 or 2,269. FDR control asks whether each factor beats zero; DSR asks whether the best factor beats what luck would produce given how many were tried.

- **Replicated performance falls short of the published figure.** Of the 105 factors whose source report gave a comparable long–short figure, 100 (95%) replicated below it, with a median shortfall of −15.4% annualised.
- **Neutralisation reorders the ranking.** In the first two batches (35 factors), book-to-price flips to *significantly negative* once Barra CNE5-neutralised (t = −3.74), earnings-to-price loses significance (t = 0.79), turnover and decay-weighted reversal are the strongest survivors (t ≈ 10), and the volatility family keeps significant IC while its long–short return collapses.

## 5. The Factor Dashboard

Every replicated factor gets a **self-contained HTML dashboard**: no CDN, no build step, no server. The examples below reproduce factors from Huatai Securities (2017-01-09) and Soochow Securities (2020-06-19, 2021-03-01):

**[→ 1-Month Average Turnover · factor dashboard](https://kb.matrixcqy.org/dashboards/htsc_turn_1m)**

**[→ Candlestick Upper-Shadow Std Dev · factor dashboard](https://kb.matrixcqy.org/dashboards/dwzq_candle_up_std)**

**[→ Turnover-Distribution Uniformity (minute-bar) · factor dashboard](https://kb.matrixcqy.org/dashboards/dwzq_utd)**

The third one shows NW *t* = 8.91 on RankIC, yet the 20 bp long–short annualises at only +1.6% and DSR = 0.000.

Each dashboard has up to 29 panels in five groups. Beyond the layered net-value curve and IC series, the main panels are:

| Panel | The question it answers |
| :--- | :--- |
| **Long-only vs benchmark** | Does the factor beat the selection universe equal-weighted, rebalanced by the same engine? |
| **Parameter plateau** | Does performance survive in a neighbourhood of the chosen lookback, or is it a lone peak? |
| **Cost sensitivity and breakeven** | At what one-way cost does the strategy stop paying? |
| **Neutralisation ladder** | Market-cap 1st/2nd/3rd order versus full Barra CNE5 style: how much of the signal is just size? |
| **Barra CNE5 style correlation** | Is this factor a proxy for a style factor? |

## 6. Limitations

- **Capacity is not modelled**: there is no ADV-based capacity analysis and no market-impact cost.
- **The replicated factors are not a random sample** of the literature. They were selected to be replicable from the available data, which biases towards factors with simple, fully specified definitions. Read the DSR result as "none of the 341 factors I could replicate survives", not "no published factor survives".

## References

**Research reports replicated in the public dashboards**

- Huatai Securities (2017-01-09). 多因子系列之五：华泰单因子测试之换手率类因子 [Multi-factor series no. 5: Huatai single-factor tests of turnover factors].
- Soochow Securities (2020-06-19). 「技术分析拥抱选股因子」系列研究（二）：上下影线，蜡烛好还是威廉好？ [Technical analysis meets stock-selection factors, part 2: upper and lower shadows].
- Soochow Securities (2021-03-01). 「技术分析拥抱选股因子」系列研究（四）：换手率分布均匀度，基于分钟成交量的选股因子 [Technical analysis meets stock-selection factors, part 4: turnover-distribution uniformity].

**Literature**

- Harvey, C. R., Liu, Y., & Zhu, H. (2016). …and the Cross-Section of Expected Returns. *The Review of Financial Studies*, 29(1), 5–68.
- Hou, K., Xue, C., & Zhang, L. (2020). Replicating Anomalies. *The Review of Financial Studies*, 33(5), 2019–2133.

*Built on a licensed commercial data vendor; the underlying data and source documents are not redistributed. Individual dashboards cite the source report.*
