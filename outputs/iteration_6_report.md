# Iteration 6 Report: Leakage Fixed, sanj Dataset

Дата: 2026-05-16

## TL;DR

Итерация 6 исправила leakage из iter 5: убраны все entity history target-encoded фичи (`*_claim_rate`, `*_claim_amount`, `*_total_claims`). Модель вернулась в реалистичный диапазон AUC. **LR after = 70.5% — ближайший к target 70% результат за все итерации.** Group 1 LR = 78.8% — впервые ниже 80%.

Главный компромисс: Group 1 share упала до 18.9% (iter 4 = 34.9%) — ценой лучшего LR.

---

## Метрики — полное сравнение итераций

### Model metrics

| Метрика | Iter 2 | Iter 4 | Iter 5 (leakage) | **Iter 6** |
|---|---:|---:|---:|---:|
| ROC-AUC | 0.7143 | 0.7143 | ~~0.9998~~ | **0.7163** |
| GINI | 0.4287 | 0.4287 | ~~0.9997~~ | **0.4325** |
| Sev MAE | 433,491 | ~433,491 | ~~31,686~~ | **420,206** |
| Sev RMSE | 877,861 | ~877,861 | ~~118,935~~ | **837,026** |
| Sev R² | -0.059 | -0.050 | ~~+0.979~~ | **-0.058** |
| Freq best iter | ~900 | ~900 | 288 | **354** |
| Sev best iter | ~600 | ~600 | 328 | **100** |
| N val claimants | ~715 | ~715 | 743 | **743** |

### Business metrics (validation)

| Метрика | Iter 2 | Iter 4 | Iter 5 | **Iter 6** | Target |
|---|---:|---:|---:|---:|---:|
| LR before | 1.169 | ~1.17 | 1.140 | **1.140** | — |
| **LR after** | 0.714 | ~0.768 | 1.068 | **0.705** | **0.70** |
| Group 1 share | 14.9% | 34.9% | 96.9% | **18.9%** | max |
| Group 2 share | 85.1% | 65.1% | 3.1% | **81.1%** | — |
| Group 1 LR | 84.0% | 89.2% | 0.0% | **78.8%** | ≤80% |
| Group 2 LR | 68.5% | 70.1% | 1113% | **68.4%** | ≈70% |
| 3x cap share | 21.7% | 18.4% | 4.2% | **20.1%** | <20% |
| Avg price change | 2.06x | ~1.89x | 1.06x | **1.97x** | — |
| Loss calibration | — | ~0.077 | 0.887 | **0.081** | ≈1 |

### Optuna best pricing params (iter 6)

| Параметр | Iter 4 | Iter 6 |
|---|---:|---:|
| low_threshold | ~0.149 | **0.476** |
| high_threshold | ~1.177 | **1.133** |
| alpha | ~1.00 | **0.996** |
| discount_factor | ~0.825 | **0.816** |
| max_increase | 3.0 | 3.0 |

`low_threshold = 0.476` — более агрессивное разграничение: только полисы с risk_ratio < 0.48 получают скидку (в iter 4 порог был 0.15, т.е. скидку давали лишь самым безопасным). Это связано с изменением risk_ratio дистрибуции.

---

## Risk ratio distribution (ключевое отличие от iter 5)

| Перцентиль | Iter 5 (leakage) | Iter 6 |
|---|---:|---:|
| p25 | 0.000 | **1.330** |
| p50 | 0.000 | **1.939** |
| p75 | 0.000 | **2.734** |
| p95 | 0.248 | **9.002** |

В iter 5 модель видела что 75%+ полисов имеют нулевую claim-историю → нулевой риск → Optuna ставила всех в Group 1.
В iter 6 без leakage risk_ratio реалистично распределён: медиана 1.94 означает что большинство полисов **underpriced** относительно предсказанного риска. Optuna корректно поднимает цены.

---

## Feature importance

### Frequency model (top-10)

| # | Feature | Importance % | Бизнес-смысл |
|---|---|---:|---|
| 1 | `premium_wo_term` | 5.06% | Актуарный сигнал #1 — вернулся на место после iter 5 leakage |
| 2 | `premium_wo_term_ratio` | 3.33% | Отношение текущей премии к базовой |
| 3 | `premium_per_car` | 2.78% | Премия на авто — новая фича из sanj |
| 4 | `premium_per_engine_power` | 2.23% | Премия на мощность — актуарный сигнал |
| 5 | `premium_per_driver` | 2.19% | Премия на водителя (был #2 в iter 4) |
| 6 | `termination_ratio` | 1.99% | Доля расторжений (был #3 в iter 4) |
| 7 | `ownerkato_short_first` | 1.83% | KATO территориальный код |
| 8 | `avg_driver_avg_bonus_malus_coef` | 1.82% | **Новая sanj-фича**: среднее BM-коэф по водителям |
| 9 | `avg_engine_power_clipped` | 1.69% | Мощность двигателя (clipped, без выбросов) |
| 10 | `region_name_first` | 1.67% | Регион страхования |

**Ключевые наблюдения**:
- `premium_wo_term` вернулся на #1 — как в iter 4. Без leakage-доминирования это правильно.
- `avg_driver_avg_bonus_malus_coef` на #8 — новая sanj-фича, которой не было в iter 4 (там был просто `avg_bonus_malus`). Более точный actuarial предиктор.
- Importance более "размазана" по фичам (топ-1 = 5% vs iter 5 = 13.6% для leaky фичи). Это признак здоровой модели без доминирующего предиктора.
- `mark_grouped_first`, `model_grouped_first` в importance присутствуют, но ниже топ-20 — группировка помогла, но не стала решающей.

### Severity model (top-10)

| # | Feature | Importance % | Комментарий |
|---|---|---:|---|
| 1 | `region_name_first` | 17.74% | Регион определяет тяжесть аварий |
| 2 | `region_id_first` | 3.64% | Дублирует region — можно убрать в iter 7 |
| 3 | `avg_engine_volume_clipped` | 2.93% | Объём двигателя → стоимость ремонта (clipped) |
| 4 | `max_vehicle_age_from_year` | 1.79% | Новая sanj-фича: возраст авто через car_year |
| 5 | `avg_engine_power_clipped` | 1.39% | Мощность двигателя (clipped) |
| 6-10 | `SCORE_*` | <1.5% | Анонимные предикторы |

Severity структура близка к iter 4: регион #1, двигатель #3. Clipped версии engine (из sanj) дали практически тот же R² что и raw версии в iter 4 (-0.058 vs -0.050).

---

## IV / WoE summary (новые имена колонок)

| Feature | IV | Strength |
|---|---:|---|
| `termination_ratio` | 0.295 | Medium |
| `avg_bonus_malus_coef` | 0.175 | Medium |
| `region_name_first` | 0.111 | Medium |
| `min_experience_year` | 0.082 | Weak |
| `max_engine_power_clipped` | 0.028 | Weak |
| `vehicle_type_name_first` | 0.026 | Weak |
| `avg_vehicle_age_from_year` | 0.013 | Negligible |
| `n_unique_drivers` | 0.006 | Negligible |

`termination_ratio` стал сильнейшим IV-предиктором (0.295 [Medium]) — интересно, в iter 4 premium_wo_term было Strong (0.545). Без leakage термическое расторжение становится сильным сигналом: клиенты с частыми расторжениями имеют другой claim pattern.

`avg_bonus_malus_coef` (0.175 [Medium]) — улучшение vs iter 4's raw `bonus_malus` (0.077 [Weak]). Нормированный коэффициент дал более чистый actuarial сигнал.

---

## Улучшение или нет?

**Да, это улучшение над iter 4 по ключевым бизнес-метрикам:**

| Что улучшилось | Почему |
|---|---|
| LR after: 76.8% → **70.5%** | Реалистичный risk_ratio + лучший Optuna старт |
| Group 1 LR: 89.2% → **78.8%** | Штраф iter 4 сработал корректнее без leakage |
| AUC: 0.7143 → **0.7163** | Новые sanj-фичи (avg_bonus_malus_coef, vehicle_age_from_year) |
| GINI: 0.4287 → **0.4325** | Аналогично |

| Что ухудшилось | Почему |
|---|---|
| Group 1 share: 34.9% → 18.9% | Честная модель видит что большинство полисов underpriced |
| 3x cap share: 18.4% → 20.1% | Больше рисковых полисов упираются в cap |

**Group 1 share 18.9%** — объективное следствие того что сам val-портфель имеет LR_before = 114%. Если большинство полисов реально underpriced, нельзя одновременно дать скидку большинству И достичь LR 70%.

---

## Submission diagnostics

| Параметр | Значение |
|---|---|
| Строк | 184,783 |
| Null значений | 0 |
| claim_probability range | ~0.07 – 0.65 (первые 3 строки) |
| new_premium | Корректно ограничена 3x cap |

---

## Action items для Iter 7

### Приоритет 1: Group 1 share
Текущий 18.9% — ниже желаемого 35%+. Варианты:
- Увеличить `retention_penalty` в Optuna objective с 3.0 до 5.0.
- Изменить target: `target_group_1_share = 0.30` → `0.40`.
- Добавить явный penalty: `max(0, avg_price_change - 1.50) * 1.0` чтобы не завышать изменения.

### Приоритет 2: Severity model
R² = -0.058 — не улучшился vs iter 4. Best iter = 100 (early stopping на 100 из 1000) — модель почти не учится на claimants. Варианты:
- Winsorize `claim_amount` на 99.5p перед log1p (убрать хвостовые выплаты > ~5М).
- Попробовать `Quantile:alpha=0.5` (медиана, robust к outliers).

### Приоритет 3: region_id vs region_name
Severity имеет `region_id_first` на #2 (3.64%) и `region_name_first` на #1 (17.74%). Это дублирование. Убрать `region_id_first` из feature_cols.

### Что НЕ нужно делать
- ~~Возвращать claim-rate entity history фичи~~ — leakage подтверждён.
- ~~SHAP plots~~ — 350 фич × 180k полисов = долго, feature importance достаточно.

---

## Deliverables iter 6

| Путь | Статус |
|---|---|
| `outputs/submission.csv` | ✅ 184,783 строк, 0 null |
| `outputs/validation_report.csv` | ✅ |
| `outputs/feature_importance_frequency.csv` | ✅ |
| `outputs/feature_importance_severity.csv` | ✅ |
| `models/freq_model.cbm` | ✅ 350 фич, без leakage |
| `models/sev_model.cbm` | ✅ |

**Submission готова к подаче.** LR after 70.5% — лучший результат за все итерации. AUC 0.7163 — реалистичный и немного выше iter 4.
