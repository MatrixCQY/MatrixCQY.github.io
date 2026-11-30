---
title: "AlphaNet for A-Share Stock Selection: A Walk-Forward Evaluation"
excerpt: "AlphaNet turns the operators of formulaic alpha research (rolling correlation, covariance, volatility, decay-weighted mean) into network layers. I built an AlphaNet-v3 stock-selection pipeline in PyTorch and evaluated it walk-forward over six years on 499 A-shares. A 5-seed ensemble reaches daily RankIC 0.0575 (NW-t 12.9) and keeps 0.047 after controlling for reversal, volatility and turnover; but it does not beat a LightGBM trained on the same operator features (IC difference NW-t 0.97), and the long-only excess breaks even at about 20 bp one-way."
collection: portfolio
order: 0
---

AlphaNet (Huatai Securities, 2020) is a network for **cross-sectional** stock selection. Each stock's last 30 trading days of 15 price and volume series form a 15 × 30 "data picture". Instead of convolutions, the first layer applies the operators that formulaic alpha research already uses (rolling correlation and covariance between every pair of series, rolling volatility, mean-over-volatility, return, linearly decaying mean), so the network only has to learn how to combine them. The input is each stock's own history; the target and the evaluation are cross-sectional: the label is standardised within each day, and the metric is the daily cross-sectional Rank IC.

This is a personal project: an AlphaNet-v3 stock-selection pipeline in PyTorch, covering the data panel and labels, the operator network, GPU-resident training, and a walk-forward evaluation against a LightGBM control that sees the same information.

## 1. Data

- **499 A-shares**, daily, 2011-01-05 to 2022-08-03 (2,815 trading days), 15 fields: return, open, high, low, close, VWAP, volume, turnover, free-float turnover, and six ratios of these (close / free turnover, open / turnover, volume / low, VWAP / high, low / high, VWAP / close).
- **The universe is fixed after the fact.** 498 names still trade in the last 20 days of the sample and none stops before 2021, so delisted stocks are missing. Only 314 names trade on the first day; 128 start after 2015 and enter as they list. Between 206 and 499 stocks are tradable on a given day.
- **Labels are recomputed.** The supplied label is roughly a 5-day return, but its formula could not be confirmed (rank correlation 0.95 with the recomputed one) and it contains extreme values. The training label is the compounded back-adjusted return from close(t) to close(t+5), clipped each day at median ± 5 MAD and z-scored within the day. The **evaluation return** is close(t+1) to close(t+6): the signal is formed after the close of t and the position is entered one day later.

## 2. Design Choices

The task is cross-sectional, so every step that touches the target works within a day.

| Component | Choice | Reason |
| :--- | :--- | :--- |
| Label scaling | Each day: clip at median ± 5 MAD, then z-score across stocks. | The model is judged on how it ranks stocks on the same day. Scaling each stock along its own history would mix up that ranking, and raw 5-day returns have extreme values that would dominate the MSE. |
| Decay operator | Linear decay weights run along the time axis inside each segment and are broadcast over the 15 series. | The newest day gets the largest weight, which is the point of a decay-weighted mean. |
| Loss | MSE on the per-day standardised label. A differentiable IC loss is also implemented (Pearson correlation; the rank variant pairs predictions and labels through a double argsort), but the reported runs use MSE. | Fixed in advance; the IC loss was not tried on these windows, so the comparison is not loss-tuned. |
| Regularisation | L2 on the output layer only, learning rate as an explicit argument. | Follows the original paper. |
| Sampling | One training sample every 5 days. | Consecutive 5-day labels would otherwise overlap by 80%. |

## 3. Walk-Forward Protocol

| | Setting |
| :--- | :--- |
| Test period | 2016-07 to 2022-06 in 12 half-year windows (1,458 test days), retrained for each window |
| Split per window | 1,200 training days (sampled every 5 days) → 6-day gap → 150 validation days → 6-day gap → test. Each gap is at least the label span plus one day, so no label crosses a boundary. |
| Network | AlphaNet-v3: two operator branches (strides 10 and 5; 270 features per segment), each followed by batch norm, a 30-unit GRU and batch norm; the last states are concatenated into a linear output. Adam, learning rate 10⁻⁴, output-layer L2 10⁻⁴, MSE. |
| Batches | Two trading days of all eligible stocks per batch (about 700), so batch norm approximates a per-day cross-sectional standardisation. |
| Early stopping | Mean daily validation Rank IC, patience 10, at most 100 epochs; the best epoch is restored. |
| Seeds | 5; the ensemble averages daily cross-sectional ranks. |
| Control | **LightGBM on the same information**: the identical operator outputs (3 + 6 segments × 270 = 2,430 features), ranked within each day, same splits, fixed parameters, 5 seeds. |
| Simple factors | 5-day reversal, 20-day volatility and 20-day turnover, signs fixed in advance from the literature. |

All hyperparameters were fixed before the test period was looked at; nothing was tuned on test data. The output layer uses the original paper's Keras default initialisation (standard deviation 0.05); a standard deviation of 1.0 left training stuck. This choice was made from training and validation curves of the last window only; that window's validation period overlaps the test periods of two earlier windows.

## 4. Results

![Cumulative daily Rank IC](/images/portfolio/alphanet/cumulative_ic.png)

| Signal | Mean daily RankIC | ICIR | NW-t (5 lags) | IC > 0 | Partial IC | Partial NW-t |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **AlphaNet, 5-seed ensemble** | **0.0575** | 0.59 | **12.87** | 72.3% | **0.0466** | 13.83 |
| LightGBM, same features, 5 seeds | 0.0538 | 0.45 | 9.39 | 67.2% | 0.0475 | 10.34 |

Partial IC: each day, the signal's ranks are regressed on the ranks of reversal, volatility and turnover, and the residual is correlated with the evaluation return. The data have no market capitalisation, so size is not controlled.

- **The signal is stable and mostly new.** Its daily rank correlation with each of the three simple factors is 0.13–0.18, and most of the IC survives controlling for them.
- **It does not beat the fair control.** The daily IC difference to LightGBM is 0.0036 (NW-t **0.97**). On this data, learning the combination with batch norm and a GRU is no better than gradient-boosted trees on the same operator outputs. AlphaNet's ICIR is higher (0.59 vs 0.45).
- **Seeds matter.** Single AlphaNet models reach IC 0.042–0.049, all below single LightGBM models (0.049–0.051); ensembling lifts AlphaNet more because its seeds disagree more.

## 5. Portfolios and Costs

Five overlapping books with a 5-day hold: each day one fifth of capital moves into the stocks ranked in the top fifth, entering at the next close. Excess returns are measured against the equal-weight universe. Single-name shorting is restricted in A-shares, so the long top-quintile book is the implementable one.

![Top-quintile excess NAV](/images/portfolio/alphanet/top_quintile_excess_nav.png)

| Signal | Q1 | Q2 | Q3 | Q4 | Q5 (top) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| AlphaNet ensemble | −17.24% | −3.95% | 2.00% | 7.62% | **11.71%** |
| LightGBM ensemble | −15.88% | −2.02% | 1.80% | 4.57% | 11.67% |
| 5-day reversal | −2.78% | 1.92% | 0.21% | 1.13% | −0.47% |

Annualised excess over the equal-weight universe, before costs. AlphaNet's quintiles are monotone; the simple factors are inverted-U shaped, earning their IC by identifying the worst names rather than the best.

| Top quintile, AlphaNet | Annualised excess | Sharpe | NW-t |
| :--- | ---: | ---: | ---: |
| 0 bp | 11.71% | 2.74 | 6.58 |
| 10 bp one-way | 5.94% | 1.39 | 3.34 |
| **15 bp one-way** | **3.06%** | 0.72 | **1.72** |

- One-way turnover is about 57% per rebalance, and the **break-even cost is about 20 bp** one-way.
- At 15 bp, a realistic A-share cost (commission, stamp duty and impact), the excess is no longer significant.

## 6. Limitations

- The universe has survivorship bias: no delisted names.
- No size control in the partial IC.
- One fixed configuration of a published architecture; no search was run, so the comparison is between two untuned models.
- The output-layer initialisation was chosen after inspecting one window's validation curves (Section 3).
- Hedging basis, capacity and limit-up / limit-down exits are not modelled; suspended days earn zero.

## 7. Interface

```
src/alphanet_legacy/          AlphaNet core (operators, AlphaNetV3, losses)
src/alphanet_eval/
├── panel.py      load_panel                      features, recomputed labels, tradability masks
├── splits.py     make_splits                     12 walk-forward windows with purge gaps
├── train.py      train_window, run               GPU-resident training and prediction
├── baselines.py  simple_factors, run_lgbm        simple factors and the same-feature LightGBM
└── metrics.py    daily_ic, partial_ic, nw_tstat, quantile_portfolios, portfolio_stats, psr
```

## References

- Huatai Securities (2020). AlphaNet: A Factor-Mining Neural Network (AI series No. 32), and Revisiting AlphaNet: Structure and Feature Optimisation (No. 34).
- Newey, W. K., & West, K. D. (1987). A Simple, Positive Semi-Definite, Heteroskedasticity and Autocorrelation Consistent Covariance Matrix. *Econometrica*, 55(3), 703–708.

*Code available on request. The underlying market data are not redistributed.*
