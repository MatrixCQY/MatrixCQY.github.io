---
title: "High-Frequency Mid-Price Forecasting on an 8-Level Limit Order Book"
excerpt: "23.5 million order-book snapshots of a single instrument; the label is y = mid(t+55) − mid(t), the mid-price change over the next 55 book events. Six models are trained on a purged 64/16/20 split, with combination weights fitted on validation only. Test IC is 0.166–0.217 (combination 0.224) and R² is 2.4–4.8%. Hand-crafted microstructure features clearly beat the raw book."
collection: portfolio
order: 2
---

The data are snapshots of an 8-level limit order book (LOB) for one instrument: 23.5 million events, with row order as the only clock. The task is to forecast the mid-price change 55 events ahead with sequence models (GRU, MLP-Mixer) and tabular models (XGBoost, Lasso), then combine them. It is a pure **time-series** problem: one instrument, event time, no cross-section, so IC here is the time-series correlation between forecast and realised change, not a cross-sectional rank correlation. I built the full pipeline: features, models, a memory- and GPU-efficient full-scale run, and the evaluation below.

## 1. Data and Label

- **23,532,026 snapshots × 48 columns**: for each of 8 levels, the ask and bid price, size and order count. No timestamps; row order is time. Tick size is 0.5. The spread widens over the sample: its median is 1.5 (three ticks) on the training segment, 2.0 on validation and 4.0 (eight ticks) on the test segment.
- **Label: y<sub>t</sub> = mid<sub>t+55</sub> − mid<sub>t</sub>**, with mid = (best ask + best bid) / 2. It is the change in mid-price over the next 55 book events, in price units (1 tick = 0.5); positive means the mid-price rises. The dataset's undocumented target column matches this 55-event mid-price change exactly (maximum absolute difference 0).
- **Clipping.** Every model is trained and scored on this one label, clipped to the training segment's 0.5% / 99.5% bounds (±3.0). The clip binds on 0.8% of training labels but on 13.5% of test labels, so the test IC and R² below describe the clipped label and would be lower on the raw one.

## 2. Features and Models

**16 hand-crafted features**, all causal (they use data up to t only):

| Family | Features |
| :--- | :--- |
| Mid-price momentum | change over 30 / 60 / 120 events |
| Spread | best ask − best bid |
| Order-book imbalance | level-1 size, level-1 order count, all-level size, price-weighted all-level size (bid-positive) |
| Order-flow imbalance | level-1 and all-level OFI (Cont, Kukanov & Stoikov, 2014), plus their 60-event rolling sums |
| Aggressive flow | volume taken at the best ask on up-ticks and at the best bid on down-ticks (60-event sums), and their imbalance |
| Cancellation proxy | deep (levels 5–8) vs. near (1–4) depth ratio, bid minus ask |

**Models.** Six in total:

- GRU (window 60, 2 layers, hidden 64) and a simplified MLP-Mixer (window 10, 4 layers, hidden 64; after Tolstikhin et al., 2021), each trained twice: once on the 48 raw book columns and once on the 16 features.
- XGBoost (60 trees, depth 6) and Lasso (α = 10⁻⁵) on the features.

The networks use MSE loss, AdamW and batch 512, with learning rates that were not tuned (5 × 10⁻⁵ on the raw book, 10⁻⁵ on the features), and early stopping on validation loss (patience 5, at most 30 epochs). The **combination** is an OLS regression of y on the six model scores, fitted on the validation segment and evaluated on the test segment.

Features are computed in float32 in 2-million-row chunks, with output bit-identical to the one-pass version, and a loader that keeps the whole table in GPU memory raised throughput from 45,000 to **130,000 samples per second**. The full run takes about two hours on a laptop GPU.

## 3. Protocol

| | Setting |
| :--- | :--- |
| Split | By row: 64% train / 16% validation / 20% test |
| Purge | The last 55 rows of the train and validation segments are dropped, because adjacent labels overlap by up to 54 events. |
| Preprocessing | Clipping bounds (0.5% / 99.5%) and the robust scaler are fitted on the training segment only. |
| Model selection | Early stopping and combination weights use the validation segment only. |
| Significance | Slope t-statistic in y = a + b·score, Newey–West HAC standard errors at 55 lags; the six single-model p-values are Holm-corrected. |

Leakage assertions in the test suite check, among other things, that labels start after the window, that segments do not overlap after the purge, that features use only rows up to t, and that clipping and scaling are fitted on train only.

## 4. Results

Test segment: 4.7 million samples. Signal and volatility persist far longer than 55 events, so the HAC t-statistics are upper bounds: longer lags or block-based estimates give much smaller values, though still far above any significance threshold.

| Model | Best epoch | Test IC | Test R² | HAC t |
| :--- | ---: | ---: | ---: | ---: |
| GRU · raw book | 1 | 0.166 | 2.44% | 89 |
| MLP-Mixer · raw book | 4 | 0.172 | 2.59% | 98 |
| Lasso · features | — | 0.171 | 2.36% | 95 |
| XGBoost · features | — | 0.181 | 3.17% | 97 |
| GRU · features | 16 | **0.217** | **4.51%** | 111 |
| MLP-Mixer · features | 26 | 0.216 | 4.38% | 115 |
| Equal-weight combination | — | 0.219 | 3.80% | 119 |
| **Validation-fit combination** | — | **0.224** | **4.84%** | 118 |

![Test IC and R² by model](/images/portfolio/lob/lob_test_ic_r2.png)

- **Features beat the raw book.** The same networks gain about 0.05 IC and nearly double their R² when fed the 16 features instead of the 48 raw columns. Each network was trained once, with no tuning on either input.
- **The combination adds R², not IC.** Its IC is only 0.007 above the best single model, but R² rises from 4.51% to 4.84%. The equal-weight average has a similar IC but only 3.80% R².

## 5. Limitations

- **No trading costs.** The metrics are forecast accuracy (IC, R²); no spread crossing, commission or slippage is deducted. The median spread on the test segment is eight ticks, so this is a forecasting result, not a trading result.
- **One regime, one seed.** Before clipping, the test segment's E[y²] is almost five times the training segment's, and one split cannot say whether the R² holds in other regimes. Each network was trained with one seed.

## 6. Code Structure

```
qlab/ml/lob_midprice_forecast/
├── features.py   generate_features_vectorized, generate_features_chunked, future_mid_diff, QuantileClipper
├── dataset.py    load_lob_csv, split_book, purged_split, prepare_segments, SlidingDataset, GpuWindowLoader
├── models.py     GRUModel, MLPMixer
├── train.py      LobNNConfig, main_train, model_train_xgb, model_train_lasso
├── predict.py    predict_nn, predict_tree, score_ic_r2
└── combine.py    align_results, fit_combination, apply_combination, evaluate_combination
```

## References

- Cont, R., Kukanov, A., & Stoikov, S. (2014). The Price Impact of Order Book Events. *Journal of Financial Econometrics*, 12(1), 47–88.
- Tolstikhin, I., et al. (2021). MLP-Mixer: An all-MLP Architecture for Vision. *Advances in Neural Information Processing Systems*, 34.

*Code available on request. The order-book data are not redistributed.*
