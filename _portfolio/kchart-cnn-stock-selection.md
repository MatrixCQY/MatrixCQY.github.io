---
title: "Candlestick-Image CNN for A-Share Stock Selection"
excerpt: "A convolutional network reads 20-day price charts rendered as 60 × 60 images. Over a 312-day test period on 4,303 A-shares, a 5-seed ensemble reaches RankIC 0.078 (NW-t 10.1) and absorbs the 5-day reversal signal. After costs the margin is thin: break-even is about 22 bp one-way, and at 15 bp the long-only excess is no longer significant."
collection: portfolio
order: 1
---

The image-CNN approach of Jiang, Kelly & Xiu (2023) treats stock selection as image recognition. Each sample is a stock's last 20 trading days of open / high / low / close, drawn as a 60 × 60 image, and a small CNN reads the image and predicts the stock's cross-sectional rank over the next five days. The task is cross-sectional: the label is a within-day percentile, the metric is the daily cross-sectional Rank IC, and the only time-series element is that each stock's own 20-day history is the input. Jiang, Kelly & Xiu classify the sign of the future return with a cross-entropy loss; this network regresses the cross-sectional rank with MSE. I built the pipeline in PyTorch: a batched GPU renderer, training, a five-seed ensemble, and an evaluation against 5-day reversal with transaction costs.

## 1. Data

- **Universe**: **4,303 A-shares**, daily adjusted OHLC, 2017-01 to 2022-05 (4.5 million stock-days). The universe is the main boards plus ChiNext (no STAR Market or Beijing exchange); 253 names stop trading before the end of the sample, so delisted stocks are not filtered out.
- **Input**: the last 20 days of open / high / low / close for each stock, rendered as an image (Section 2).
- **Label**: the 5-day open-to-open return, buying at the open of day t+1 and selling at the open of day t+6: R<sub>t</sub> = O<sub>t+6</sub> / O<sub>t+1</sub> − 1. Each day the label is converted to its cross-sectional percentile minus 0.5.

## 2. Method

**Rendering.** Each day takes three pixel columns. The open–close body fills all three, and the high–low shadow sits in the middle column. Prices are scaled to the window's own high and low, so no information from other windows or other stocks enters the image. The fractional part of each scaled price sets the brightness of the edge pixel (anti-aliasing), so sub-row information is kept. Up days are drawn in the red channel, down days in the green channel and doji in both. The blue channel carries nothing extra and is dropped, so the network input is 2 × 60 × 60. Volume is not drawn in the training images.

![A 20-day window and the image the network sees](/images/portfolio/kchart-cnn/kchart_example.png)

Images are rendered on the fly by a batched PyTorch kernel that draws each batch directly in GPU memory, at about **278,000 images per second**; there is no disk cache. Windows are built on the full history before filtering by window end date.

**Network.** Four convolution blocks followed by a small regression head:

| Layer | Setting | Channels | Pooling |
| :--- | :--- | ---: | :--- |
| Block 1 | 5 × 5 convolution, batch norm, LeakyReLU 0.1 | 8 | 3 × 3 max pool, 60 → 20 |
| Block 2 | 5 × 5 convolution, batch norm, LeakyReLU 0.1 | 16 | 2 × 2 max pool, 20 → 10 |
| Block 3 | 5 × 5 convolution, batch norm, LeakyReLU 0.1 | 32 | 2 × 2 average pool, 10 → 5 |
| Block 4 | 5 × 5 convolution, batch norm, LeakyReLU 0.1 | 64 | 3 × 3 average pool (stride 2), 5 → 2 |
| Head | flatten (256), dropout 0.5, 256 → 16 with ReLU, dropout 0.5, 16 → 1 | | |

The network has 71,969 parameters in total.

**Training.** MSE loss, Adam with L2 weight decay 10⁻³, batch 256. Training batches are shuffled each epoch with a fixed seed. Early stopping uses patience 10, and the best validation epoch is restored. One full training run takes about 45 minutes on a laptop GPU.

## 3. Protocol

Samples are split by window end date, with a 6-day purge (the label span) and a 20-day gap (the image span) at each boundary:

| Segment | Window end dates | Windows | Trading days |
| :--- | :--- | ---: | ---: |
| Train | 2017-03-01 → 2019-12-23 | 2,205,282 | 689 |
| Validation | 2020-02-07 → 2020-12-23 | 760,760 | 217 |
| Test | 2021-02-01 → 2022-05-20 | 1,196,855 | 312 |

Five independent trainings use seeds 1, 2, 3, 4 and 42; the ensemble averages the five daily cross-sectional ranks. The benchmark signal is 5-day reversal. The test suite checks point-in-time correctness: perturbing data after a date leaves every label, image and prediction up to that date unchanged, and changing only the last day of a window changes only the rightmost three pixel columns.

## 4. Results

![RankIC by seed, ensemble and reversal](/images/portfolio/kchart-cnn/kchart_ic.png)

| Signal | Test RankIC (312 days) | NW-t (5 lags) |
| :--- | ---: | ---: |
| CNN, 5-seed ensemble | **0.078** | **10.1** |
| 5-day reversal | 0.022 | 2.0 |

Single-seed RankIC is 0.069–0.076 (mean 0.0725, standard deviation 0.0027), and every seed has NW-t above 9. The ensemble reaches RankIC **0.078**, NW-t **10.1**, positive on 85.9% of days.

- **Paired test against reversal.** On the same 312 days, the daily IC difference (ensemble minus reversal) averages **0.056** with NW-t **4.3**, and the CNN wins on 71% of days.
- **Partial rank IC** (each day, regress one signal's ranks on the other's, then correlate the residual with the label). Controlling for reversal, the CNN keeps **0.075** (NW-t **9.7**); controlling for the CNN, reversal falls to 0.013 (NW-t 1.2). Whatever is useful in reversal, the CNN already contains.

## 5. Portfolio and Costs

Five overlapping books with a 5-day hold: each day one fifth of capital enters at the next open. Names that are limit-locked or suspended the next day are excluded. The portfolio is **long top 10% minus the equal-weight market**, using the CNN ensemble. Daily turnover is 26.7% (buys plus sells; 13.4% each way), and cost is the one-way rate times this turnover. 15 bp is the baseline.

![NAV at 0 and 15 bp, and net Sharpe against cost](/images/portfolio/kchart-cnn/kchart_costs.png)

| One-way cost | Annualised excess | Volatility | Sharpe | NW-t | Max drawdown |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 0 bp | 14.7% | 4.6% | 3.23 | 3.53 | −2.2% |
| 10 bp | 8.0% | 4.6% | 1.76 | 1.92 | −3.0% |
| **15 bp** | **4.6%** | 4.6% | **1.02** | **1.11** | −4.3% |
| 20 bp | 1.3% | 4.6% | 0.28 | 0.31 | −5.5% |

**Break-even cost ≈ 22 bp one-way.** At the 15 bp baseline, the excess return is **not significant** (NW-t 1.1). The five seeds' net Sharpe at 15 bp ranges from 0.24 to 1.46; the Deflated Sharpe Ratio (Bailey & López de Prado, 2014), with the variance of these five Sharpes as the luck threshold, is **0.70**, below the 0.95 bar.

## 6. Limitations

- The test period is one 16-month window.
- Capacity and market impact are not assessed, and the equal-weight market is not a tradeable index; a CSI 1000 futures hedge would add tracking error.
- Exits are not checked for limit-down or suspension; such days are booked at a zero return. They are under 0.1% of the long book.

## 7. Code Structure

```
qlab/ml/kline_image_cnn/
├── data.py        forward_return, cross_section_rank, make_label, split_samples
├── plot.py        kchart_array              renderer (NumPy)
├── plot_torch.py  kchart_batch              batched renderer (PyTorch, CPU / GPU)
├── dataset.py     build_windows, KChartWindowDataset, KChartGpuBatches
├── model.py       DeepCNN
├── train.py       KChartConfig, train_kchart
├── predict.py     load_deepcnn, predict_kchart
└── evaluate.py    paired_ic_test, partial_rank_ic, tradable_mask, target_weights,
                   overlapping_portfolio, cost_table, dsr_from_trials
```

## References

- Jiang, J., Kelly, B., & Xiu, D. (2023). (Re-)Imag(in)ing Price Trends. *The Journal of Finance*, 78(6), 3193–3249.
- Bailey, D. H., & López de Prado, M. (2014). The Deflated Sharpe Ratio. *The Journal of Portfolio Management*, 40(5), 94–107.

*Code available on request. The underlying market data are not redistributed.*
