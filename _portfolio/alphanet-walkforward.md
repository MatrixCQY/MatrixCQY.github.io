---
title: "AlphaNet for A-Share Stock Selection: A Walk-Forward Evaluation"
excerpt: "An AlphaNet-v3 stock-selection pipeline in PyTorch, evaluated walk-forward over six years on 499 A-shares. A 5-seed ensemble reaches daily RankIC 0.0594 (NW-t 13.4) and keeps 0.049 after controlling for reversal, volatility and turnover. A LightGBM on the same features is not significantly worse, and the long-only top quintile breaks even at about 22 bp one-way."
collection: portfolio
order: 0
---

AlphaNet (Huatai Securities, 2020) is a network for cross-sectional stock selection. Its first layer is built from the operators of formulaic alpha research (rolling correlation, covariance, volatility, return and decay-weighted mean). The network then only has to learn how to combine them. I built the full pipeline in PyTorch: data and labels, model, GPU-resident training, and a walk-forward evaluation against a LightGBM control.

## 1. Data

- **Universe**: 499 A-shares, daily, 2011-01 to 2022-08, 15 price and volume fields. Delisted stocks are excluded. On each entry day, suspended stocks and stocks closing at the limit-up or limit-down price are excluded.
- **Input**: each stock's last 30 days of the 15 fields.
- **Label**: 5-day return from close(t) to close(t+5), clipped at median ± 5 MAD and z-scored within each day.
- **Evaluation return**: close(t+1) to close(t+6). The signal is formed after the close of t and traded one day later.

## 2. Model

| Layer | Content |
| :--- | :--- |
| Operators | Rolling correlation and covariance for every pair of fields, plus volatility, z-score, return and linear decay, applied over 10-day and 5-day segments. This gives 2,430 features per stock. |
| Learner | Each branch passes through batch norm, a 30-unit GRU and batch norm; the two branches are concatenated into a linear output. |
| Training | MSE loss, Adam, learning rate 10⁻⁴, L2 10⁻⁴ on the output layer. Each batch holds two trading days of stocks. Early stopping on validation daily Rank IC. |

## 3. Walk-Forward Protocol

| | Setting |
| :--- | :--- |
| Test period | 2016-07 to 2022-06: 12 half-year windows, retrained for each window |
| Split per window | 1,200 training days → 6-day gap → 150 validation days → 6-day gap → test. The gaps keep labels from crossing a boundary. |
| Seeds | 5; the ensemble averages daily ranks |
| Control | LightGBM on the same 2,430 features, same splits |
| Simple factors | 5-day reversal, 20-day volatility, 20-day turnover |

All hyperparameters were fixed in advance; nothing was tuned on test data.

## 4. Results

![Cumulative daily Rank IC](/images/portfolio/alphanet/cumulative_ic.png)

| Signal | Daily RankIC | ICIR | NW-t | Partial IC |
| :--- | ---: | ---: | ---: | ---: |
| **AlphaNet, 5-seed ensemble** | **0.0594** | 0.61 | **13.43** | **0.0487** |
| LightGBM, same features | 0.0537 | 0.44 | 9.39 | 0.0474 |

Partial IC is the IC left after controlling for reversal, volatility and turnover each day.

- The signal is stable (positive IC on 73% of days) and mostly new: its correlation with the three simple factors is 0.13–0.18.
- It is not significantly better than LightGBM on the same features (IC difference NW-t 1.53).

## 5. Portfolio and Costs

The portfolio holds the top fifth of stocks for 5 days, built in five overlapping tranches. Excess return is measured against the equal-weight universe.

![Top-quintile excess NAV](/images/portfolio/alphanet/top_quintile_excess_nav.png)

| Top quintile | Annualised excess | Sharpe | NW-t |
| :--- | ---: | ---: | ---: |
| Before costs | 13.02% | 3.06 | 7.39 |
| 10 bp one-way | 7.21% | 1.69 | 4.09 |
| 15 bp one-way | 4.30% | 1.01 | 2.44 |

The five quintiles are monotone. One-way turnover is about 58% per rebalance, so the break-even cost is about **22 bp** one-way.

## 6. Limitations

- There is no size or industry control.
- The top-quintile portfolio does not model impact costs or exits blocked by a limit-down.

## References

- Huatai Securities (2020). AlphaNet: A Factor-Mining Neural Network (AI series No. 32), and Revisiting AlphaNet (No. 34).
- Newey, W. K., & West, K. D. (1987). *Econometrica*, 55(3), 703–708.

*Code available on request. The underlying market data are not redistributed.*
