# Iteration Report: submission.csv

Дата: 2026-05-16

## Executive Summary

Текущая submission технически валидна, но бизнес-поведение pricing layer слишком агрессивное:

- В test portfolio 184,783 policy.
- `outputs/submission.csv` содержит все 184,783 policy, пропусков нет.
- Старый premium_wo_term: 1,787,182,624.
- Новый premium: 5,316,063,196.
- Среднее изменение цены: 2.96x.
- Медианное изменение цены: 3.00x.
- 98.05% policy получили повышение.
- 95.22% policy уперлись в максимум 3x.
- Только 1.95% policy остались unchanged/decreased.

Это противоречит бизнес-цели case: повышать цену только там, где риск действительно это оправдывает, и сохранить как можно больше клиентов в Group 1.

## 20/80 Priorities

### 1. Добавить SCORE_* агрегаты

`DATASET.md` прямо говорит, что `SCORE_*` колонки являются важными driver-level predictors и их нельзя просто игнорировать.

Сейчас в notebook `SCORE_` вообще не используется:

- В train найдено 128 `SCORE_*` колонок.
- В модели сейчас только 53 features.
- Notebook не содержит упоминаний `SCORE_`.

Что сделать:

- Динамически найти все колонки `SCORE_*`.
- На policy-level агрегировать минимум `mean` и `max`.
- Если успевает по времени, добавить `min` и `std`.
- После этого заново обучить frequency и severity.

Ожидаемый эффект: это самый вероятный источник быстрого прироста AUC/GINI и более точного risk ranking.

### 2. Откалибровать expected_loss

Сейчас сумма predicted_loss на test выглядит завышенной:

- Total predicted_loss: 16,383,388,985.
- Expected LR before pricing по модели: 916.7%.
- Expected LR after pricing по модели: 308.2%.

При этом train actual loss ratio before pricing:

- Total claim: 2,371,706,450.
- Total premium_wo_term: 1,922,863,290.
- Actual LR: 123.3%.

То есть модельный expected_loss в submission на порядок агрессивнее, чем историческая реальность. Из-за этого pricing почти всем ставит 3x.

Что сделать:

- На validation считать `sum(predicted_loss) / sum(actual_claim_amount)`.
- Ввести calibration factor:

```text
loss_calibration = validation_actual_claim_sum / validation_predicted_loss_sum
predicted_loss_calibrated = predicted_loss * loss_calibration
```

- Использовать calibrated loss для `risk_ratio` и pricing.

Ожидаемый эффект: цены перестанут массово уходить в 3x cap.

### 3. Оптимизировать pricing strategy, а не руками ставить thresholds

Текущие параметры:

```text
alpha=0.5
low_threshold=0.75
high_threshold=1.15
discount_factor=0.95
max_increase=3.0
```

С текущими predictions они дают почти полный портфель Group 2.

Что сделать:

- Подобрать через Optuna:

```text
alpha
low_threshold
high_threshold
discount_factor
```

- Objective должен штрафовать:

```text
abs(loss_ratio_after - 0.70)
large Group 2 share
too many 3x capped policies
too high average increase
```

- Отдельно контролировать Group 1 и Group 2 loss ratio.

Ожидаемый эффект: pricing станет похож на бизнес-решение, а не на blanket price increase.

### 4. Использовать time-based validation

Сейчас split случайный stratified. Для страхования это слабее, чем validation на будущих policy.

Что сделать:

- После policy aggregation отсортировать по `operation_date`.
- Train = ранние policy.
- Validation = последние 20%.
- Entity target-history для validation считать только по прошлым policy.

Ожидаемый эффект: validation станет ближе к реальному test scenario и лучше покажет, работает ли pricing во времени.

### 5. Улучшить severity model

Severity сейчас слабая часть:

- Validation severity RMSE: 747,913.
- R2: -0.072.

Проблема типичная: claims редкие, severity heavy-tail, claim_amount сильно шумный.

Что сделать:

- Добавить `SCORE_*` агрегаты.
- Попробовать winsorization / clipping target на 99.5 percentile для training severity.
- Потом вернуть scale через conservative calibration.
- Проверять не только R2, а portfolio-level error:

```text
sum(predicted_loss) vs sum(actual_claim_amount)
MAE/RMSE on original scale
```

## Current Portfolio Diagnostics

### Groups

| Group | Policies | Share | Avg change | Median change | Expected LR after |
|---|---:|---:|---:|---:|---:|
| Increased | 181,186 | 98.05% | 2.97x | 3.00x | 307.96% |
| Same/decreased | 3,597 | 1.95% | 0.98x | 1.00x | 569.97% |

### Distribution

| Metric | Median | 95% | 99% |
|---|---:|---:|---:|
| claim_probability | 0.178 | 0.595 | 0.731 |
| predicted_loss | 70,038 | 238,584 | 306,072 |
| old premium | 8,834 | 22,076 | 35,298 |
| new premium | 26,205 | 66,084 | 102,573 |
| price_change | 3.00x | 3.00x | 3.00x |

## Recommended Next Implementation Order

1. Add `SCORE_*` policy aggregates.
2. Switch validation to time-based split.
3. Add validation loss calibration for `predicted_loss`.
4. Add Optuna pricing optimizer with Group 1 retention penalty.
5. Rebuild submission and compare:

```text
share_group_1
share_group_2
share_at_3x_cap
expected_lr_before
expected_lr_after
avg_price_change
validation actual LR after
```

## Success Criteria For Next Iteration

Aim for:

- `share_group_1` materially above current 1.95%.
- `share_at_3x_cap` far below current 95.22%.
- validation `loss_ratio_after` near 70%.
- Group 2 contains concentrated high-risk policy, not almost everyone.
- Frequency AUC/GINI improves after `SCORE_*` aggregation.

The main next iteration is not more model complexity. It is using the missing predictors, calibrating expected loss, and making pricing respect the business objective.
