# Honest Evaluation Report

Null model: fair drum (exact hypergeometric). One-sided p-values for 'better than chance'.

## 1. Freeze integrity
| Bucket | Evaluations | Counts as evidence |
| :-- | --: | :-- |
| PROSPECTIVE (stored on/before draw date, UTC) | 851 | Yes |
| POST_DRAW (created after draw date) | 394 | **No** |

> **Warning:** 394 'predictions' were stored after the draw date. They cannot be prospective evidence and are excluded below.

## 2. Clean prospective evidence (all models)

62 models, up to 28 draws each.

* Best z among 62 **pure-chance** models: mean +2.54, 95th percentile +3.34. Observed best: +3.34.
* z-scores across models: mean -0.21, sd 0.95 (chance predicts mean 0, sd 1).
* Models surviving FDR 5%: **0**.

**Verdict:** No model is distinguishable from chance.

| Model | n | Avg | Fair | Lift 95% CI | z | p (exact) | p Bonf | q FDR |
| :-- | --: | --: | --: | :-- | --: | --: | --: | --: |
| model_omniscient_universal_master_engine | 5 | 1.800 | 0.694 | +66% to +253% | +3.34 | 0.003 | 0.19 | 0.09 |
| model_stubborn_adaptive_perfection_engine | 5 | 1.800 | 0.694 | +66% to +253% | +3.34 | 0.003 | 0.19 | 0.09 |
| model_seismic_cold_rupture_concentrated | 7 | 1.000 | 0.709 | -37% to +119% | +1.03 | 0.211 | 1.00 | 1.00 |
| model_enhanced_pattern_v2 | 28 | 0.857 | 0.723 | -20% to +57% | +0.94 | 0.205 | 1.00 | 1.00 |
| model_modulo_residue_harmonic | 1 | 1.000 | 0.510 | -153% to +345% | +0.76 | 0.430 | 1.00 | 1.00 |
| model_rf_walkforward_ranker | 1 | 1.000 | 0.510 | -153% to +345% | +0.76 | 0.430 | 1.00 | 1.00 |
| model_xgboost_walkforward | 1 | 1.000 | 0.510 | -153% to +345% | +0.76 | 0.430 | 1.00 | 1.00 |
| model_seismic_elastic_rebound | 28 | 0.821 | 0.723 | -25% to +52% | +0.69 | 0.280 | 1.00 | 1.00 |

## 3. Locked holdout (targets after 2026-12-04)

_No observations._

## 4. What a real edge would take
Draws needed per game for a *true* lift to reach z = 3 (single model):

| True lift | max | 649 | ontario49 | grand |
| --: | --: | --: | --: | --: |
| 2% | 17,328 | 24,076 | 24,076 | 36,300 |
| 5% | 2,773 | 3,853 | 3,853 | 5,808 |
| 10% | 694 | 964 | 964 | 1,452 |
| 25% | 111 | 155 | 155 | 233 |

Hitting 90% of the numbers on a ticket (about 5.4 of 6) would be roughly 7x the fair-drum mean of ~0.75, a lift near +640%. A fair drum cannot be beaten by that margin from past draws.
