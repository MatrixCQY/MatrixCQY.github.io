---
title: "Commodity Futures Time-Series Momentum & Carry Factor Research"
excerpt: "A factor research and falsification pipeline on Chinese commodity futures, evaluated on dominant-contract holding returns (2016–2026). 26-contract time-series momentum reaches Sharpe 0.81 (NW-t 2.45) net of a 1 bp fee, two thirds of it cross-sectional; 252-day cross-sectional momentum reaches 0.71 (NW-t 2.09). A basis-carry composite is not significant (Sharpe 0.47, NW-t 1.40, before costs), with the plain carry level the strongest leg at 0.84 (NW-t 2.60), and none of 54 candidate factors survives Bonferroni. Spliced continuous contracts would move these results in both directions."
collection: portfolio
order: 4
---

A research pipeline for two classical factor families on Chinese commodity futures. It is built to **falsify** signals as much as to find them: every candidate goes through significance, multiple-testing and out-of-sample checks before a number is reported.

## 0. Time Series or Cross-Section?

The same signal s<sub>i,t</sub> (contract i, day t) can be used in two ways, and the two answer different questions.

| | Time-series use | Cross-sectional use |
| :--- | :--- | :--- |
| Position | w<sub>i,t</sub> = g(s<sub>i,t</sub>): the contract against its own history | w<sub>i,t</sub> = h(rank<sub>t</sub>(s<sub>·,t</sub>)) − mean: the contract against the others |
| Net exposure Σ<sub>i</sub> w<sub>i,t</sub> | varies over time | identically zero (market neutral) |
| Question answered | when to be long or short this contract | which contracts to be long and short |
| Evaluation | per-contract predictive regressions, comparison with always-long | daily cross-sectional IC / ICIR, quantile sorts, long–short books |

Every portfolio obeys an identity that splits its return into the two parts (w̄, r̄ are the day's cross-sectional means):

(1/N) Σ<sub>i</sub> w<sub>i</sub> r<sub>i</sub> = (1/N) Σ<sub>i</sub> (w<sub>i</sub> − w̄)(r<sub>i</sub> − r̄) + w̄ r̄ = **cross-sectional part** + **net-exposure (timing) part**.

**Time-series momentum** (TSMOM) is a time-series construction, but Section 4 measures how much of its return is cross-sectional. **Cross-sectional momentum** is market neutral by construction. **Carry** is ranked across the basis panel, a cross-sectional use (Koijen et al., 2018, find both uses work, the cross-sectional one more strongly). The 54-factor scan is cross-sectional.

## 1. Data

- **26 commodity futures**, daily, **2016-01 to 2026-06 (2,531 days)**, with the dominant contract chosen by open interest. Returns are the dominant contract's own holding returns (Section 5); momentum signals are computed on the same index.
- For carry, a separate **56-commodity basis panel** that records each day's dominant contract, its price and its basis rate. Carry returns are built the same way.
- The 54-factor scan (9 factor families × 6 windows) uses a roll-adjusted spliced series and has not been repeated on holding returns. Its roll rule catches only part of the rolls (Section 5), so that null result is provisional.

## 2. Signals

**Time-series momentum.** Direction is the average sign of 21 / 63 / 126 / 252-day returns. Position size is 15% divided by the 60-day realised volatility, lagged one day, capped at 2× leverage; the equal-weight portfolio is then scaled to a 10% volatility target, capped at 3×.

**Cross-sectional momentum.** Each day the 26 contracts are ranked on their 252-day return (ending at t − 1); the top tercile is held long and the bottom tercile short, one unit each side.

**Carry composite.** Three legs on the basis panel: the basis level, a 63-day price-reversal proxy for the term-structure slope, and the 20-day change in the basis. Each leg is z-scored and the three are equal-weighted, traded as a continuous-weight long–short book with a 10% portfolio volatility target.

## 3. Evaluation

IC / ICIR and quantile monotonicity for every factor; Newey–West t-statistics for strategy returns. On top of that: block bootstrap confidence intervals, split-sample stability with fixed parameters, Patton–Timmermann monotonicity tests, PBO, the Deflated Sharpe Ratio, and a Bonferroni threshold across the 54 candidate factors.

## 4. Results

No figure deducts slippage or market impact. "1 bp fee" means a 1 bp one-way commission on every change in position; "none" means no costs are deducted.

### 4.1 Time-series momentum (2016–2026)

| Test | Result | Costs deducted |
| :--- | :--- | :--- |
| 26-contract portfolio, two-level volatility scaling | Sharpe **0.81**, NW-t **2.45**, max drawdown −21.5% | 1 bp fee |
| 2×2 risk-management experiment | bare sign, equal notional **0.44** → time-series volatility targeting **0.67** → plus cross-sectional inverse-volatility weighting **0.73** | 1 bp fee |
| Volatility targeting, significance | per-contract paired t **3.12** (p = 0.0045, 18 of 26 improve) | 1 bp fee |
| Decomposition (equal-weight portfolio) | **cross-sectional part 0.79 (NW-t 2.41), 66% of the mean return**; timing part 0.27 (NW-t 0.86), not significant | none |

A signal built as a time-series rule earns two thirds of its money cross-sectionally on these 26 commodities. Goyal & Jegadeesh (2018) find the opposite split on US equities, so the split has to be measured, not assumed.

### 4.2 Cross-sectional momentum (2017-02 to 2026-06, 2,266 days)

| Test | Result | Costs deducted |
| :--- | :--- | :--- |
| 252-day momentum, tercile long–short | Sharpe **0.71**, NW-t **2.09**, max drawdown −22.9%; daily Rank IC **0.026** (NW-t **4.24**); break-even ≈ 22 bp one-way | 1 bp fee |
| Sub-samples | 2017–2020 **1.17** vs 2021–2026 **0.40** (the second half is not significant on its own) | 1 bp fee |
| Sector neutralisation | 0.71 → 0.48 | 1 bp fee |
| Multiple testing | 66 configurations, Bonferroni bar 3.37: the IC t-statistic clears it, the long–short t of 2.09 does not | — |

The daily correlation with TSMOM is 0.52: in a single asset class the two mostly overlap.

### 4.3 Carry and the factor scan

| Test | Result | Costs deducted |
| :--- | :--- | :--- |
| "Continuous-contract slope = carry" proxy | correlation with the true roll yield on JM **−0.10**; quintile long–short −0.10 (NW-t −0.34): rejected | 1 bp fee |
| **Basis-panel carry composite** | Sharpe **0.47**, NW-t **1.40** over 2,396 days, max drawdown −21.6%; net of fees, 1 bp: Sharpe 0.36, NW-t 1.08; break-even ≈ 4 bp one-way | **none** / 1 bp fee |
| Carry legs added one at a time (no volatility target) | Basis level alone **0.84** (NW-t **2.60**); adding the slope proxy 0.39; adding basis momentum 0.67 | none |
| 54 candidate factors | None has an unadjusted \|t\| above 1.96; none survives Bonferroni | 1 bp fee |

The composite is not significant even before costs. The basis level (the carry of Koijen et al., 2018) is the only leg significant at 5% on its own, but it does not clear the Bonferroni bar of 3.31, and picking it after seeing all three legs would be one more selection step, so the composite stays the headline number.

## 5. Return Convention

All returns are the dominant contract's own holding returns: the day-to-day price change of the contract actually held, with zero on the day the dominant contract changes, so no roll gap enters the series.

A spliced continuous series instead depends on a roll rule to remove the gap between the old and new contract. Of the 2,566 changes of dominant contract in the basis panel, only 5.5% are flagged by the open-interest or 15% rule on the day or the next day; each missed roll stays in the series as a one-day return. The gaps are also predictable: the spliced series often rolls one day after the basis panel, the basis rate jumps on the panel's roll day, so a basis signal moves a day before the gap appears, a return nobody could earn.

The convention changes results in both directions:

| Result | Spliced series | Dominant-contract holding returns |
| :--- | :--- | :--- |
| Basis-carry composite, Sharpe / NW-t | 1.09 / 3.34 | **0.47 / 1.40** |
| Slope-proxy (63-day reversal) quintile long–short | 0.79 / 2.63 | **−0.10 / −0.34** |
| 26-contract TSMOM, two-level scaling | 0.41 / 1.24 | **0.81 / 2.45** |
| 252-day cross-sectional momentum, tercile long–short | −0.27 / −0.77 | **0.71 / 2.09** |

For the carry composite, the two return series differ by more than 1% on only 1.54% of cells, yet keeping the signal unchanged and replacing those returns with holding returns already cuts it to 0.58; rebuilding the whole panel from dominant-contract prices gives the 0.47 above. The basis-momentum leg rides the gaps, while the basis level is stronger without them. For momentum the gaps are noise to a trend signal and cancel part of the roll yield that momentum winners earn. The dominant-contract prices were checked against single-contract data where available (94% and 99% exact daily agreement for RB and JM).

## 6. Caveats

- No figure deducts slippage; leverage changes from the volatility targets are not charged.
- The three carry legs were chosen **after** looking at the 54 candidates, and the basis uses same-day data, which is mildly optimistic.
- Both commodity universes are today's listed contracts, so the sample has survivorship bias; the paired t-test treats the 26 contracts as independent, so the true p-value is larger.

## References

- Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012). Time Series Momentum. *Journal of Financial Economics*, 104(2), 228–250.
- Koijen, R. S. J., Moskowitz, T. J., Pedersen, L. H., & Vrugt, E. B. (2018). Carry. *Journal of Financial Economics*, 127(2), 197–225.
- Goyal, A., & Jegadeesh, N. (2018). Cross-Sectional and Time-Series Tests of Return Predictability: What Is the Difference? *The Review of Financial Studies*, 31(5).
- Patton, A. J., & Timmermann, A. (2010). Monotonicity in Asset Returns: New Tests with Applications to the Term Structure, the CAPM, and Portfolio Sorts. *Journal of Financial Economics*, 98(3), 605–625.
