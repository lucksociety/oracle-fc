# Context-feature backtest (lineups, players, rest, travel, weather, xG)

Experiment `1e726b9f1f85` · data cutoff 2026-11-29 · test window 2023-07-01 → 2026-11-29 · feature coefficients trained from 2022-07-01 with nested (season-ahead) refits.

Differences are **challenger − base** on the matches where the feature exists (negative = better). 95% CIs: block bootstrap over refit weeks.

Keep rule (pre-registered): ΔRPS < 0 **and** Δlog-loss < 0, with at least one 95% CI entirely < 0.

| Feature family | Matches | ΔRPS [95% CI] | Δ1X2 log loss [95% CI] | Δexact-score log score | Kept |
|---|---|---|---|---|---|
| xg_component_top5 | 5,849 | -0.00057 [-0.00084, -0.00029] | -0.00148 [-0.00237, -0.00061] | -0.00393 | **yes** |
| xg_component_all | 41,813 | -0.00037 [-0.00044, -0.00030] | -0.00104 [-0.00126, -0.00082] | -0.00240 | **yes** |
| rest | 41,712 | -0.00003 [-0.00006, +0.00001] | -0.00005 [-0.00016, +0.00005] | -0.00001 | no |
| travel | 38,457 | -0.00002 [-0.00009, +0.00004] | -0.00006 [-0.00025, +0.00012] | -0.00015 | no |
| weather | 39,568 | -0.00001 [-0.00002, +0.00000] | +0.00001 [-0.00006, +0.00007] | -0.00035 | no |
| lineup | 5,526 | -0.00028 [-0.00071, +0.00021] | -0.00062 [-0.00195, +0.00084] | -0.00138 | no |

## Production coefficients (log expected-goals multipliers per unit of feature)

| Family | Parameter | β | s.e. | Kept |
|---|---|---|---|---|
| rest | short_rest_own | +0.0498 | 0.1877 | no (not applied) |
| rest | short_rest_opp | -0.0211 | 0.1934 | no (not applied) |
| rest | congestion_own | -0.0867 | 0.6868 | no (not applied) |
| rest | congestion_opp | +0.0978 | 0.7484 | no (not applied) |
| travel | travel_home_boost | +0.0143 | 0.2044 | no (not applied) |
| travel | travel_away_penalty | +0.0048 | 0.1818 | no (not applied) |
| weather | rain | +0.2269 | 0.6983 | no (not applied) |
| weather | wind | -0.0503 | 0.2310 | no (not applied) |
| weather | heat | +0.0428 | 0.1172 | no (not applied) |
| weather | cold | -0.0464 | 0.5424 | no (not applied) |
| lineup | xi_attack_own | +0.2920 | 0.4397 | no (not applied) |
| lineup | xi_continuity_own | +0.0246 | 0.0857 | no (not applied) |
| lineup | xi_continuity_opp | -0.0164 | 0.1010 | no (not applied) |
| lineup | backup_gk_opp | +0.0369 | 0.0530 | no (not applied) |

## Feature definitions

* **rest**: short_rest = clip((5 − days since previous match)/3, 0, 1); congestion = clip((matches in previous 21 days − 4)/3, 0, 1). History contains league + UCL matches only (domestic cups/UEL/UECL missing → rest over-stated in cup weeks).
* **travel**: log(1 + km/100) between the two clubs' home stadiums (FotMob venue coordinates); acts on the home and away scoring rates separately.
* **weather**: NASA POWER (MERRA-2) hourly reanalysis at the stadium for the two kickoff hours (history); Open-Meteo forecast for live matches. rain = min(mm,10)/10, wind = clip((m/s − 8)/6, 0, 1.5), heat = clip((°C − 24)/8, 0, 1.5), cold = clip((2 − °C)/8, 0, 1.5); acts on both teams' scoring.
* **lineup** (Understat top-5 leagues): XI attack = log(Σ starters' shrunk xG+xA per 90 / mean of the team's previous 6 XIs); continuity = Σ starters' recent minutes share − previous-6 mean; backup GK = starting keeper is not the regular (regular ≥ 50% recent minutes). Confirmed starting XIs of the match itself are used (published ~60 min before kickoff).
* **xG component**: dynamic Dixon–Coles fitted to 0.5·goals + 0.5·Understat xG, added to the ensemble.

Unvalidated (no point-in-time history) — applied conservatively and flagged in every report:

* Projected (unconfirmed) lineups are simulated as 200 XI configurations: each projected starter starts with p=0.85 (doubtful players: FPL chance of playing, else 0.5), otherwise the slot is filled by an available same-position squad player drawn in proportion to recent minutes share. Before any XI is published, the XI is inferred from recent minutes share minus listed absences (p=0.70 per starter). Outside the Understat top-5 leagues no point-in-time player ratings exist, so lineups are shown but NOT applied.
* Injury/suspension lists (FotMob, FPL) are only used to build projected XIs; their effect flows through the validated lineup coefficients — there is no separate injury coefficient.
