# Calibration layer backtest (results only)

Experiment `7288b7a408af` · test window 2023-07-01 → 2026-11-29 · n = 41,813 matches · layer for season S fitted only on OOS matches from 2022-07-01 to the start of S. Δ = calibrated − base ensemble (negative = better); 95% CIs by block bootstrap over refit weeks.

Adoption rule (fixed in advance): all three Δ < 0 and the CIs of ΔRPS and Δexact-score log score entirely < 0.

Base ensemble: RPS 0.20955 · 1X2 log loss 1.01824 · exact-score log score 2.91630

| Variant | RPS | ΔRPS [95% CI] | Δ1X2 log loss [95% CI] | Δexact log score [95% CI] | Eligible |
|---|---|---|---|---|---|
| global | 0.20956 | +0.00001 [-0.00003, +0.00006] | -0.00023 [-0.00044, -0.00003] | -0.00029 [-0.00065, +0.00008] | no |
| global+sharpen | 0.20943 | -0.00012 [-0.00019, -0.00006] | -0.00072 [-0.00099, -0.00048] | -0.00102 [-0.00151, -0.00054] | **yes** |
| div_goals+sharpen | 0.20961 | +0.00006 [-0.00003, +0.00015] | -0.00018 [-0.00055, +0.00016] | +0.00110 [+0.00029, +0.00194] | no |
| div_goals_draw+sharpen | 0.20962 | +0.00007 [-0.00003, +0.00016] | -0.00004 [-0.00050, +0.00039] | +0.00115 [+0.00031, +0.00201] | no |

**Adopted:** `global+sharpen`

## Reliability of goal-market probabilities (model vs results, test window)

| Market | Bin | n | base pred | base obs | calibrated pred | calibrated obs |
|---|---|---|---|---|---|---|
| under_2.5 | 0.0-0.3 | 398 | 0.260 | 0.251 | 0.259 | 0.259 |
| under_2.5 | 0.3-0.5 | 21113 | 0.436 | 0.417 | 0.430 | 0.424 |
| under_2.5 | 0.5-0.6 | 16630 | 0.544 | 0.527 | 0.543 | 0.532 |
| under_2.5 | 0.6-0.7 | 3530 | 0.632 | 0.614 | 0.633 | 0.620 |
| under_2.5 | 0.7-1.0 | 142 | 0.715 | 0.732 | 0.716 | 0.747 |
| under_3.5 | 0.3-0.5 | 318 | 0.452 | 0.459 | 0.451 | 0.476 |
| under_3.5 | 0.5-0.6 | 2689 | 0.567 | 0.531 | 0.566 | 0.559 |
| under_3.5 | 0.6-0.7 | 14422 | 0.659 | 0.650 | 0.657 | 0.658 |
| under_3.5 | 0.7-1.0 | 24378 | 0.759 | 0.753 | 0.759 | 0.756 |
| btts_no | 0.3-0.5 | 27513 | 0.445 | 0.432 | 0.435 | 0.439 |
| btts_no | 0.5-0.6 | 13582 | 0.533 | 0.506 | 0.532 | 0.515 |
| btts_no | 0.6-0.7 | 712 | 0.619 | 0.591 | 0.618 | 0.598 |
| home_under_1.5 | 0.0-0.3 | 995 | 0.244 | 0.208 | 0.241 | 0.229 |
| home_under_1.5 | 0.3-0.5 | 10058 | 0.431 | 0.407 | 0.429 | 0.425 |
| home_under_1.5 | 0.5-0.6 | 13563 | 0.553 | 0.550 | 0.552 | 0.558 |
| home_under_1.5 | 0.6-0.7 | 12794 | 0.645 | 0.644 | 0.645 | 0.650 |
| home_under_1.5 | 0.7-1.0 | 4403 | 0.741 | 0.735 | 0.742 | 0.740 |
| away_under_1.5 | 0.0-0.3 | 122 | 0.255 | 0.246 | 0.252 | 0.233 |
| away_under_1.5 | 0.3-0.5 | 2850 | 0.438 | 0.406 | 0.435 | 0.419 |
| away_under_1.5 | 0.5-0.6 | 6879 | 0.559 | 0.543 | 0.558 | 0.551 |
| away_under_1.5 | 0.6-0.7 | 15159 | 0.654 | 0.647 | 0.654 | 0.649 |
| away_under_1.5 | 0.7-1.0 | 16803 | 0.757 | 0.753 | 0.760 | 0.751 |
| draw | 0.0-0.3 | 40526 | 0.250 | 0.258 | 0.254 | 0.256 |
| draw | 0.3-0.5 | 1287 | 0.310 | 0.332 | 0.312 | 0.322 |
