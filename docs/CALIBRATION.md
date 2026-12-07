# Calibration layer backtest (results only)

Experiment `0d324f54fc8b` · test window 2023-07-01 → 2026-12-04 · n = 41,964 matches · layer for season S fitted only on OOS matches from 2022-07-01 to the start of S. Δ = calibrated − base ensemble (negative = better); 95% CIs by block bootstrap over refit weeks.

Adoption rule (fixed in advance): all three Δ < 0 and the CIs of ΔRPS and Δexact-score log score entirely < 0.

Base ensemble: RPS 0.20953 · 1X2 log loss 1.01821 · exact-score log score 2.91596

| Variant | RPS | ΔRPS [95% CI] | Δ1X2 log loss [95% CI] | Δexact log score [95% CI] | Eligible |
|---|---|---|---|---|---|
| global | 0.20954 | +0.00001 [-0.00003, +0.00006] | -0.00023 [-0.00044, -0.00004] | -0.00029 [-0.00062, +0.00006] | no |
| global+sharpen | 0.20940 | -0.00012 [-0.00018, -0.00006] | -0.00073 [-0.00099, -0.00048] | -0.00103 [-0.00149, -0.00057] | **yes** |
| div_goals+sharpen | 0.20959 | +0.00006 [-0.00003, +0.00016] | -0.00019 [-0.00056, +0.00017] | +0.00110 [+0.00027, +0.00195] | no |
| div_goals_draw+sharpen | 0.20959 | +0.00007 [-0.00003, +0.00016] | -0.00004 [-0.00052, +0.00042] | +0.00114 [+0.00027, +0.00203] | no |

**Adopted:** `global+sharpen`

## Reliability of goal-market probabilities (model vs results, test window)

| Market | Bin | n | base pred | base obs | calibrated pred | calibrated obs |
|---|---|---|---|---|---|---|
| under_2.5 | 0.0-0.3 | 402 | 0.261 | 0.249 | 0.259 | 0.258 |
| under_2.5 | 0.3-0.5 | 21209 | 0.436 | 0.417 | 0.430 | 0.424 |
| under_2.5 | 0.5-0.6 | 16675 | 0.544 | 0.527 | 0.543 | 0.532 |
| under_2.5 | 0.6-0.7 | 3536 | 0.632 | 0.615 | 0.633 | 0.620 |
| under_2.5 | 0.7-1.0 | 142 | 0.715 | 0.732 | 0.716 | 0.747 |
| under_3.5 | 0.3-0.5 | 319 | 0.452 | 0.458 | 0.451 | 0.475 |
| under_3.5 | 0.5-0.6 | 2706 | 0.567 | 0.533 | 0.566 | 0.559 |
| under_3.5 | 0.6-0.7 | 14482 | 0.659 | 0.651 | 0.657 | 0.658 |
| under_3.5 | 0.7-1.0 | 24451 | 0.759 | 0.753 | 0.759 | 0.756 |
| btts_no | 0.3-0.5 | 27637 | 0.445 | 0.432 | 0.435 | 0.439 |
| btts_no | 0.5-0.6 | 13609 | 0.533 | 0.506 | 0.532 | 0.515 |
| btts_no | 0.6-0.7 | 712 | 0.619 | 0.591 | 0.618 | 0.599 |
| home_under_1.5 | 0.0-0.3 | 997 | 0.244 | 0.208 | 0.240 | 0.229 |
| home_under_1.5 | 0.3-0.5 | 10101 | 0.431 | 0.406 | 0.429 | 0.425 |
| home_under_1.5 | 0.5-0.6 | 13619 | 0.553 | 0.550 | 0.552 | 0.558 |
| home_under_1.5 | 0.6-0.7 | 12838 | 0.645 | 0.643 | 0.645 | 0.650 |
| home_under_1.5 | 0.7-1.0 | 4409 | 0.741 | 0.735 | 0.742 | 0.740 |
| away_under_1.5 | 0.0-0.3 | 123 | 0.255 | 0.244 | 0.252 | 0.232 |
| away_under_1.5 | 0.3-0.5 | 2864 | 0.438 | 0.405 | 0.436 | 0.419 |
| away_under_1.5 | 0.5-0.6 | 6913 | 0.559 | 0.544 | 0.558 | 0.552 |
| away_under_1.5 | 0.6-0.7 | 15202 | 0.654 | 0.648 | 0.654 | 0.649 |
| away_under_1.5 | 0.7-1.0 | 16862 | 0.757 | 0.753 | 0.760 | 0.752 |
| draw | 0.0-0.3 | 40674 | 0.250 | 0.258 | 0.254 | 0.256 |
| draw | 0.3-0.5 | 1290 | 0.310 | 0.332 | 0.312 | 0.322 |
