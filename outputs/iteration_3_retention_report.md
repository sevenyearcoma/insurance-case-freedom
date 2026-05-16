# Iteration 3 Report: Retention-Friendly Pricing

Дата: 2026-05-16

## What Changed

После git baseline `b184ce3` был изменён Optuna objective для pricing:

- Добавлена явная цель `target_group_1_share = 0.35`.
- Усилен штраф за маленькую Group 1.
- Усилен штраф за высокий 3x cap.
- Усилен штраф за средний рост цены выше ~1.8x.
- Pricing optimization теперь работает на slim dataframe, чтобы не копировать весь wide feature matrix на каждом Optuna trial.

Feature engineering и model setup остались такими же:

- 309 model features.
- 256 `SCORE_*` aggregate features.
- time-based validation split.
- calibrated expected loss.

## Validation Metrics

Frequency model:

- ROC-AUC: 0.7207.
- GINI: 0.4415.

Severity model:

- MAE: 434,839.
- RMSE: 875,743.
- R2: -0.0534.

Loss calibration:

```text
loss_calibration = 0.081922
```

Optuna pricing params:

```text
low_threshold = 0.7922
high_threshold = 1.5947
alpha = 0.9207
discount_factor = 0.9844
max_increase = 3.0
```

Validation business metrics:

| Metric | Value |
|---|---:|
| Loss ratio before | 116.9% |
| Loss ratio after | 76.8% |
| Group 1 share | 34.9% |
| Group 2 share | 65.1% |
| 3x cap share | 18.4% |
| Average price change | 1.89x |
| Group 1 loss ratio | 89.2% |
| Group 2 loss ratio | 70.1% |

Interpretation:

- Group 2 is almost exactly at the 70% target.
- Group 1 is intentionally larger, but its validation loss ratio is high at ~89%.
- Overall validation LR is 76.8%, which is worse than Iteration 2's 71.4%, but still much better than before pricing.

## Test Submission Diagnostics

Current `outputs/submission.csv`:

- Rows: 184,783.
- Missing values: 0.
- Unique contracts: 184,783.

Test diagnostics by model expected loss:

| Metric | Iteration 2 | Iteration 3 |
|---|---:|---:|
| Expected LR before | 102.1% | 96.7% |
| Expected LR after | 68.9% | 73.5% |
| Group 1 share | 25.8% | 55.9% |
| Group 2 share | 74.2% | 44.1% |
| 3x cap share | 12.9% | 11.7% |
| Avg price change | 1.77x | 1.56x |
| Median price change | 1.66x | 1.00x |

## Test Group Diagnostics

| Group | Policies | Share | Avg change | Median change | Expected LR after |
|---|---:|---:|---:|---:|---:|
| Same/decreased | 103,274 | 55.9% | 1.00x | 1.00x | 71.4% |
| Increased | 81,509 | 44.1% | 2.25x | 2.11x | 75.9% |

## Business Interpretation

Iteration 3 is more aligned with the retention objective:

- More than half of test policy are now unchanged/decreased.
- Median price change is exactly 1.0x.
- 3x cap is not excessive.

Trade-off:

- Validation LR moved from ~71% to ~77%.
- If organizers score heavily on hitting 70%, Iteration 2 may be safer.
- If organizers value customer retention / Group 1 share, Iteration 3 is stronger.

## Recommendation

Keep both versions conceptually:

- Iteration 2: stricter LR control.
- Iteration 3: better retention / business story.

For final hackathon positioning, Iteration 3 is easier to defend:

> The engine moves only 44% of customers into increased premium on test diagnostics while keeping expected portfolio LR close to target at ~73.5%.

Next possible refinement:

- Target validation LR around 73-74% instead of 70%.
- Aim for Group 1 between 45-50% instead of 56% if we want a middle-ground submission.
