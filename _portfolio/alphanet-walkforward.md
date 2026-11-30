---
title: "AlphaNet for A-Share Stock Selection: A Walk-Forward Evaluation"
excerpt: "An AlphaNet-v3 stock-selection pipeline in PyTorch, evaluated walk-forward over six years on 499 A-shares. A 5-seed ensemble reaches daily RankIC 0.0594 (NW-t 13.4) and keeps 0.049 after controlling for reversal, volatility and turnover. A LightGBM on the same features is not significantly worse, and the long-only top quintile breaks even at about 22 bp one-way."
collection: portfolio
order: 0
---

AlphaNet (Huatai Securities, 2020) is a network for cross-sectional stock selection. Formulaic alpha research usually works in two steps: first mine factors (for example by genetic programming), then combine them with a separate model. AlphaNet does both in one network. Its first layer is built from the operators that formulaic alphas are made of (rolling correlation, covariance, volatility, return and decay-weighted mean). The layers after it learn how to combine the operator outputs, and the whole network is trained end to end on the return label. I built the full AlphaNet-v3 pipeline in PyTorch: data and labels, model, GPU-resident training, and a walk-forward evaluation against a LightGBM control.

## 1. Data

- **Universe**: 499 A-shares, daily, 2011-01 to 2022-08 (2,815 trading days). The list is fixed over the whole sample and matches the CSI 500 constituents after the June 2022 rebalance (498 of 499 names). On each entry day, suspended stocks and stocks closing at the limit-up or limit-down price are excluded.
- **Input**: for each stock, the last 30 days of 15 fields form a 15 × 30 "data picture", the way a CNN takes an image.

| Fields | Definition |
| :--- | :--- |
| return1 | daily return from back-adjusted closes |
| open, high, low, close, vwap, volume | daily prices, volume-weighted average price and volume |
| turn, free_turn | turnover and free-float turnover |
| close / free_turn, open / turn, volume / low, vwap / high, low / high, vwap / close | six ratio fields, added in AlphaNet-v2 |

- **Label**: 5-day return from close(t) to close(t+5), clipped at median ± 5 MAD and z-scored within each day.
- **Evaluation return**: close(t+1) to close(t+6). The signal is formed after the close of t and traded one day later.

## 2. Model

**Feature extraction layer.** Each operator is a custom network layer with no trainable weights. It slides along the time axis of the data picture in non-overlapping segments of *d* days (stride = *d*). Within a segment covering days s = t−d+1, …, t, X̄ and Ȳ are the segment means of fields X and Y.

*Binary operators*, applied to every pair of fields (C(15, 2) = 105 pairs):

| Operator | Name | Definition | Outputs per segment |
| :--- | :--- | :--- | ---: |
| ts_corr(X, Y, d) | rolling correlation | Σ(Xₛ − X̄)(Yₛ − Ȳ) / √[Σ(Xₛ − X̄)² · Σ(Yₛ − Ȳ)²] | 105 |
| ts_cov(X, Y, d) | rolling covariance | Σ(Xₛ − X̄)(Yₛ − Ȳ) / (d − 1) | 105 |

*Unary operators*, applied to each of the 15 fields:

| Operator | Name | Definition | Outputs per segment |
| :--- | :--- | :--- | ---: |
| ts_stddev(X, d) | rolling standard deviation | √[Σ(Xₛ − X̄)² / (d − 1)] | 15 |
| ts_zscore(X, d) | rolling mean over standard deviation | X̄ / ts_stddev(X, d) | 15 |
| ts_return(X, d) | return over the segment | X(t) / X(t−d+1) − 1 | 15 |
| ts_decaylinear(X, d) | linearly decaying weighted mean | Σ wₛXₛ, with weights 1, 2, …, d from the oldest to the newest day, normalised to sum to 1 | 15 |

A convolution only sees neighbouring rows. The binary operators instead run over every pair of fields, so the order of the fields in the picture does not matter. Each segment yields 2 × 105 + 4 × 15 = 270 features. Their scales differ by orders of magnitude: a correlation lies in [−1, 1], while the standard deviation of volume can be in the millions. Every operator output is therefore followed by batch norm.

**Recurrent layer.** The extracted features are still a time series, with one vector per segment. AlphaNet-v2 therefore replaced v1's pooling and fully connected layers with an LSTM. v3 uses a GRU, which has a quarter fewer parameters, and runs two extraction branches with different look-backs.

| Layer | Setting | Output | Trainable parameters |
| :--- | :--- | :--- | ---: |
| Extraction 1 + BN | operators with d = stride = 10 | 3 segments × 270 | 540 |
| Extraction 2 + BN | operators with d = stride = 5 | 6 segments × 270 | 540 |
| GRU 1 + BN | 30 units over the 3 steps of branch 1 | 30 | 27,180 + 60 |
| GRU 2 + BN | 30 units over the 6 steps of branch 2 | 30 | 27,180 + 60 |
| Output | linear, on the two final states concatenated | 1 | 61 |

The network has 55,621 trainable parameters, none of them in the operators. The operators are fixed: this is how the prior from formulaic alpha research enters the network.

**Design choices.** The task is cross-sectional, so every step that touches the target works within a day.

| Component | Choice |
| :--- | :--- |
| Label scaling | Clip and z-score across stocks each day, so the loss measures how well stocks are ranked on the same day. |
| Batches | Each batch holds two trading days of stocks (about 650), so batch norm roughly standardises each day's cross-section. |
| Loss and optimiser | MSE, Adam, learning rate 10⁻⁴, L2 10⁻⁴ on the output layer only. |
| Sampling | One training day every 5 days, so consecutive 5-day labels do not overlap. |
| Early stopping | Mean daily validation Rank IC, patience 10, at most 100 epochs; the best epoch is restored. |

## 3. Walk-Forward Protocol

| | Setting |
| :--- | :--- |
| Test period | 2016-07 to 2022-06: 12 half-year windows (1,458 test days), retrained for each window |
| Split per window | 1,200 training days → 6-day gap → 150 validation days → 6-day gap → test. The gaps keep labels from crossing a boundary. |
| Seeds | 5; the ensemble averages daily ranks |
| Control | LightGBM on the same 2,430 features (3 + 6 segments × 270), ranked within each day, same splits |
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

- The universe is the June 2022 CSI 500 list applied back to 2011, when only 92 of the 499 names were index members. It contains no delisted stocks, so it has survivorship and look-ahead selection bias.
- ST stocks and stocks listed for fewer than 60 trading days are not excluded; they are 0.6% of the evaluated stock-days.
- There is no size or industry control.
- The top-quintile portfolio does not model impact costs or exits blocked by a limit-down.

## 7. Code Structure

```
src/alphanet_legacy/          AlphaNet core (operators, AlphaNetV3, losses)
src/alphanet_eval/
├── panel.py      load_panel                      features, labels, tradability masks
├── splits.py     make_splits                     12 walk-forward windows with gaps
├── train.py      train_window, run               GPU-resident training and prediction
├── baselines.py  simple_factors, run_lgbm        simple factors and the same-feature LightGBM
└── metrics.py    daily_ic, partial_ic, nw_tstat, quantile_portfolios, portfolio_stats
```

## References

- Huatai Securities (2020). AlphaNet: A Factor-Mining Neural Network (AI series No. 32), and Revisiting AlphaNet (No. 34).
- Newey, W. K., & West, K. D. (1987). *Econometrica*, 55(3), 703–708.

*Code available on request. The underlying market data are not redistributed.*
