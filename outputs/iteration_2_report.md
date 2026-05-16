# Iteration 2 Report

Дата: 2026-05-16

## Что было исправлено

В `test.ipynb` реализованы ключевые пункты из `outputs/iteration_report.md`:

- Добавлены policy-level агрегаты для `SCORE_*`.
- Используется минимум из `DATASET.md`: `mean` и `max` для каждого `SCORE_*`.
- Добавлен time-based validation split по `operation_date`.
- Добавлена calibration factor для `predicted_loss`.
- Добавлен Optuna pricing optimizer.
- Pricing теперь использует validation-tuned параметры.
- Создается `outputs/validation_report.csv`.
- Новая submission сохранена в `outputs/submission.csv`.

## Feature Set

Текущий policy-level train:

- 180,635 policy.
- 297 policy-level columns до pandas/model filtering.
- 309 model features.
- 256 `SCORE_*` aggregate features.
- 8 categorical features.

Почему только `mean` и `max`, без `min/std`:

- Полный набор `mean/max/min/std` дал 565 features и вызвал CatBoost memory error.
- `DATASET.md` говорит, что минимум `mean/max` приемлем.
- Текущая версия берет основной сигнал без memory blow-up.

## Validation Setup

Split теперь time-based:

- Train period: 2022-01-01 -> 2022-09-22.
- Validation period: 2022-09-22 -> 2022-12-31.
- Train claim rate: ~1.96%.
- Validation claim rate: ~2.07%.

Это честнее, чем random stratified split, потому что имитирует прогноз будущих policy.

## Model Metrics

Frequency model:

- ROC-AUC: 0.7143.
- GINI: 0.4287.

Severity model:

- MAE: 433,491.
- RMSE: 877,861.
- R2: -0.0585.

Severity всё ещё слабая часть. Это ожидаемо для rare/heavy-tail claims, но следующий прирост нужно искать именно там.

## Loss Calibration

До калибровки:

- Raw validation predicted loss sum: 5,941,720,962.
- Actual validation claim sum: 455,982,275.

Calibration:

```text
loss_calibration = 0.076742
```

Это убрало основную проблему прошлой submission: predicted loss больше не раздувает почти весь portfolio до 3x cap.

## Pricing Optimizer

Optuna подобрал:

```text
low_threshold = 0.1491
high_threshold = 1.1768
alpha = 0.9997
discount_factor = 0.8248
max_increase = 3.0
```

Validation business metrics:

- Loss ratio before: 1.1686.
- Loss ratio after: 0.7139.
- Group 1 share: 14.95%.
- Group 2 share: 85.05%.
- 3x cap share: 21.69%.
- Average price change: 2.06x.
- Group 1 loss ratio: 0.8400.
- Group 2 loss ratio: 0.6850.

Главный плюс: validation LR now close to 70%.

Главный минус: Group 1 всё ещё маловата, а Group 2 слишком большая.

## New Submission Diagnostics

Текущая `outputs/submission.csv`:

- Rows: 184,783.
- Required columns: ok.
- Missing values: 0.
- Unique Contract_number: 184,783.

Portfolio-level test diagnostics by model expected loss:

| Metric | Previous | Current |
|---|---:|---:|
| Expected LR before | 916.7% | 102.1% |
| Expected LR after | 308.2% | 68.9% |
| Group 1 share | 1.95% | 25.76% |
| Group 2 share | 98.05% | 74.24% |
| 3x cap share | 95.22% | 12.95% |
| Avg price change | 2.96x | 1.77x |
| Median price change | 3.00x | 1.66x |

This is a major improvement over the previous submission.

## Current Test Group Diagnostics

| Group | Policies | Share | Avg change | Median change | Expected LR after |
|---|---:|---:|---:|---:|---:|
| Same/decreased | 47,605 | 25.76% | 1.00x | 1.00x | 61.54% |
| Increased | 137,178 | 74.24% | 2.02x | 1.90x | 71.59% |

Interpretation:

- Group 2 is now near the 70% target.
- Group 1 is profitable by model expected loss.
- But Group 1 should still be larger if the business priority is retention.

## Feature Importance Signals

Top frequency features:

- `premium_wo_term`
- `premium_per_driver`
- `termination_ratio`
- `premium_per_power`
- `avg_bonus_malus`
- `region_name`
- `min_bonus_malus`
- `ownerkato_short`
- `SCORE_2_3_mean`
- `SCORE_4_1_max`

Top severity features:

- `region_name`
- `max_engine_volume`
- `avg_engine_volume`
- `region_id`
- `engine_volume_concentration`
- `SCORE_4_3_max`
- `SCORE_11_2_mean`
- `SCORE_4_12_max`

The `SCORE_*` features are now used by both models, especially severity.

## What To Focus On Next

### 1. Improve Group 1 retention

Current Group 1 is 25.76%. Better than 1.95%, but still not aligned with "keep as many clients as possible unchanged/decreased".

Next change:

- Increase retention penalty in Optuna objective.
- Add explicit target like:

```text
target_group_1_share >= 35% or 40%
```

Trade-off:

- Loss ratio may drift above 70%.
- Need find acceptable balance.

### 2. Improve severity model

Severity R2 is still negative. It is usable after portfolio calibration, but weak for individual pricing.

Next change:

- Clip severity target at 99.5 percentile for training.
- Compare:

```text
raw log1p target
clipped log1p target
Tweedie / Poisson-like alternatives if available
```

### 3. Add feature importance output

For report deliverables, save:

```text
outputs/feature_importance_frequency.csv
outputs/feature_importance_severity.csv
```

### 4. Add WOE/IV table for interpretable variables

Focus on:

- `avg_bonus_malus`
- `min_experience_year`
- `avg_car_age`
- `max_engine_power`
- `region_name`
- `vehicle_type_name`
- `n_unique_drivers`
- `termination_ratio`

### 5. Try controlled target-history features

Right now target-history features are excluded to avoid leakage.

Next stronger version:

- Time-aware history for validation.
- Full train history for test.
- Add only leakage-safe:

```text
driver_claim_rate_past
car_claim_rate_past
insurer_claim_rate_past
```

This could improve ranking without fake validation scores.

## Bottom Line

Iteration 2 fixed the biggest business failure from the previous submission.

The submission is now much closer to the case objective:

- Expected LR after is near 70%.
- 3x cap is no longer applied to almost everyone.
- Group 1 is much larger.
- `SCORE_*` predictors are included.
- Validation is time-based.

The next 20/80 priority is retention: push Group 1 from ~26% toward 35-40% while keeping validation loss ratio near 70%.
