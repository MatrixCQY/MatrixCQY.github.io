---
title: "Machine-Learning Factor Combination & Multi-Strategy Portfolio (Commodity Futures)"
excerpt: "56 commodities × 59 cross-sectional features. A 15-seed regularised LightGBM reaches hold-out Sharpe 0.92 before costs (NW-t 1.56; daily IC 0.016, not significant); LSTM / GRU ensembles do not beat it; seven low-correlation strategies combine into a portfolio with hold-out Sharpe 1.31 before costs (NW-t 2.36, max drawdown −16.1%) and 0.93 after a 1 bp fee. All figures use the dominant contract's own holding returns."
collection: portfolio
order: 5
redirect_from:
  - /portfolio/gbdt-factor-mining/
  - /portfolio/lstm-gru-timeseries-forecasting/
---

A factor-combination pipeline for Chinese commodity futures in three parts: a regularised tree ensemble, recurrent sequence models benchmarked against it on the same split, and a portfolio of seven low-correlation strategies. Each result has to be robust to random seeds and has to show how much of its in-sample performance is overfitting.

## 1. Data and Features

- **56 commodities × 59 features** (93,040 rows): 52 TA-Lib / academic factors plus 7 basis anchors. Each feature is winsorised, sector-neutralised and cross-sectionally standardised.
- **Returns** are the dominant contract's own day-to-day price changes, with zero on roll days (the same convention as the [momentum & carry page](/portfolio/momentum-carry-factor-library/#5-return-convention)).
- **Label:** the cross-sectional rank of the 5-day forward return. Every model on this page is therefore a **cross-sectional** ranker, scored by daily cross-sectional IC and a market-neutral long–short book.
- **Split:** a single time cut at 2022-05-24. Training set 48,412 rows / 1,320 days; hold-out 44,628 rows / **952 days**.

## 2. LightGBM

Strongly regularised **shallow LightGBM trees**, trained with 15 random seeds and averaged. Each day the scores become a continuous z-weighted long–short book with a 10% volatility target; its 63-day warm-up is dropped before computing Sharpe. No costs are deducted unless a row says otherwise; a fee is a one-way commission on every change in position, and slippage is never deducted.

| Metric | Value |
| :--- | :--- |
| Information Coefficient | **0.016** (NW-t 1.42, not significant); IC > 0 on 53.8% of days |
| Long–short Sharpe, 15-seed ensemble | **0.92** (NW-t 1.56) |
| Blended with the carry prior | 0.76 |
| Single-seed Sharpe (no volatility target) | all 15 positive, mean 0.75, std 0.12, range [0.56, 0.93] |

Blending in the carry prior lowers the result, so the plain ensemble is the reported model.

**Overfitting and purge.**

| Model | In-sample Sharpe | Hold-out Sharpe |
| :--- | :--- | :--- |
| Unregularised deep tree | 21.5 | −0.35 |
| Regularised shallow ensemble | 10.3 | **0.92** |

Only the regularised model keeps a positive hold-out result. Purging the training labels that overlap the hold-out changes little:

| Training set | IC (NW-t) | Sharpe, no costs | Sharpe, 1 bp fee |
| :--- | :--- | :--- | :--- |
| Original split | 0.0160 (1.42) | 0.92 | 0.66 |
| Purge 5 days + 20-day embargo | 0.0156 (1.39) | 0.95 | 0.69 |

Costs matter more. The book turns over about half its gross exposure every day, so Sharpe falls to 0.66 at 1 bp and 0.40 at 2 bp, and break-even is about **3.6 bp** one-way. The top features by split count are `amihud`, `adx14`, `volofvol` and `ret252`, with `carry` in fifth place.

## 3. Sequence Models

**Inputs.** 20-day × 9-channel sequences of price, volatility, open-interest and basis information, with the same split date. After windowing, the hold-out signal covers **754 days × 54 commodities**.

**Models.** LSTM (15-seed ensemble) and GRU (5-seed ensemble) in PyTorch, with no costs deducted.

| Model | Hold-out Sharpe |
| :--- | :--- |
| LightGBM ensemble (952-day hold-out, with volatility target) | **0.92** |
| LSTM ensemble | **0.81** (NW-t 1.47) |
| GRU ensemble | 0.58 |

The LSTM and GRU figures are without the volatility target. The LSTM does **not** beat the tree model, and neither is significant at 5%. Single-seed LSTM Sharpe ranges from 0.37 to 1.25; over 754 days the standard error of an annualised Sharpe is about 0.58 (Lo, 2002), so seed-to-seed differences of a few tenths are indistinguishable. Extending the purge to the 20-day input window gives an LSTM Sharpe of 0.85 (NW-t 1.55).

## 4. Multi-Strategy Portfolio

Seven legs: LightGBM, carry, LSTM, negative skew, a cointegration basket, basis momentum and 5-day reversal. Six are cross-sectional long–short books; the cointegration basket is a time-series spread trade. Each leg is volatility-targeted on its own, and the seven are then equal-weighted. Six legs deduct no costs; the cointegration basket deducts a 2 bp commission per unit of position change. Slippage is not charged.

| Metric | Value |
| :--- | :--- |
| Hold-out Sharpe | **1.31** |
| Hold-out Sharpe, 1 bp / 2 bp fee on the six signal legs | 0.93 (NW-t 1.67) / 0.55 (NW-t 0.99) |
| Newey–West t | **2.36** |
| Deflated Sharpe Ratio | 0.65 (below 0.95) |
| Max drawdown | **−16.1%** |
| Annualised return | 13.6% over 988 trading days |
| Average pairwise correlation | 0.06 |
| Best single leg (negative skew) | 1.06 |

The portfolio clears NW-t 1.96 before costs but not the Deflated Sharpe Ratio, and not after a 1 bp fee.

- **Allocation and diversification.** Equal weight 1.31, inverse volatility 1.31, ERC risk parity 1.33, HRP 1.36 and minimum variance 1.29 (covariance estimated on the hold-out, so a relative comparison only). The spread is small because the legs are equal-volatility and nearly uncorrelated: with N = 7 and ρ̄ = 0.06, equal weighting scales Sharpe by √(N / (1 + (N−1)ρ̄)) ≈ **2.27**, which turns the mean single-leg Sharpe of 0.57 into ≈ 1.29, close to the measured 1.31.
- **Leave-one-out.** Dropping the cointegration basket costs the most (−0.30), then negative skew (−0.18). All seven legs are kept.
- **Cointegration.** Of 902 pair tests on the training period, 40 pass at 5% against 45.1 expected by chance, and none survives Bonferroni. The leg's hold-out Sharpe is 0.56; its value here is low correlation with the other legs.

## 5. Scope

- **Costs.** Only a one-way commission of 1–2 bp is modelled. Slippage, market impact and the leverage changes made by the volatility targets are not charged, so even the net figures are optimistic.
- **One hold-out.** A single time split is one out-of-sample observation.
- **Selection and survivorship.** The seven legs were chosen on the same data from a larger set of signals, so 1.31 is an upper bound. The 56 commodities are those listed today.

## References

- Lo, A. W. (2002). The Statistics of Sharpe Ratios. *Financial Analysts Journal*, 58(4), 36–52.
- Koijen, R. S. J., Moskowitz, T. J., Pedersen, L. H., & Vrugt, E. B. (2018). Carry. *Journal of Financial Economics*, 127(2), 197–225.
