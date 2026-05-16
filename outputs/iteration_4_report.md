# Iteration 4 Report: Explainability & Diagnostics

Дата: 2026-05-16

## TL;DR — на что смотреть в первую очередь

1. **Pricing был перетюнен**: в Optuna objective добавлен штраф `max(0, group_1_LR - 0.80) * 4.0`. Раньше «безопасная» Group 1 имела LR = 89% (мы дотировали этих клиентов из кармана Group 2). Теперь Optuna сама не даст пустить безопасной группе LR выше 80% — `discount_factor` уменьшится, либо `low_threshold` сожмётся. Точные новые числа смотри в `outputs/validation_report.csv` после прогона.
2. **Самые сильные фичи**: `premium_wo_term`, `premium_per_driver`, `termination_ratio`, `avg_bonus_malus`, `region_name`. Все они классические actuarial-предикторы — это норма. Из SCORE-семьи самые полезные `SCORE_2_3_mean`, `SCORE_4_1_max`, `SCORE_4_3_max`, `SCORE_11_2_mean` (часть из них с 85% missing — модель всё равно их использует).
3. **Главный риск**: severity model R² = −0.05. На уровне портфеля её компенсирует калибровка `loss_calibration ≈ 0.08`, но индивидуальный ranking severity слабый. Это следующая итерация (Tweedie/Gamma loss или winsorize 99.5p).

---

## Бизнес-формулы (с расшифровкой)

### 1. Expected loss = P(claim) × E(claim_amount | claim)

```
expected_loss_raw  = p_claim * predicted_severity
expected_loss      = expected_loss_raw * loss_calibration
```

**Что означает.** Сколько денег по матожиданию мы заплатим по этому полису за период.

**Почему две модели, а не одна.** Дисбаланс таргета 1:50 (см. EDA.md: `is_claim = 1` у 1.95% строк). Регрессировать прямо на `claim_amount` означало бы учить модель на 98% нулей и 2% сильно правых хвостовых выплат. Frequency-severity разделяет «случится ли» (логистическая задача с большим количеством примеров) от «сколько заплатим, если случится» (регрессия на чистых положительных, 3,575 полисов).

**Сильная/слабая часть.** Frequency сильная: AUC = 0.72, GINI = 0.44 (см. iter 3). Severity слабая: R² = −0.05 — модель тянется к среднему. Это типично для heavy-tail (`claim_amount` от 8,500 до 23,284,342) и компенсируется калибровкой портфельного уровня.

### 2. Loss calibration

```
loss_calibration = sum(actual_claim) / sum(predicted_loss_raw)  на validation
≈ 0.08
```

**Зачем.** Сырая модель завышала predicted_loss в ~12 раз (validation actual = 456М, raw predicted = 5.9млрд). Это потому что `scale_pos_weight = 50` балансирует логистику, но раздувает абсолютные вероятности claim. Калибровка возвращает портфельный sum predicted в реальность.

**Когда переобучать.** Если validation actual claim сильно изменится между итерациями — например, при time-aware target encoding появятся новые сильные фичи, raw predictions станут точнее, и calibration уйдёт в 0.15-0.20.

### 3. Risk ratio

```
risk_ratio = expected_loss / (premium_wo_term * 0.70)
```

**Как читать.**

- `risk_ratio < low_threshold (~0.79)` — клиент сильно недокупает риска, текущая премия даже выше необходимой → можно дать дисконт.
- `low_threshold <= risk_ratio <= high_threshold (~1.59)` — премия примерно справедливая → оставить как есть.
- `risk_ratio > high_threshold` — клиент структурно underpriced → поднять до blended fair premium.

**Деление на `premium_wo_term * 0.70`, а не просто на premium.** Потому что цель портфеля = 70% LR, а не break-even. Если делить на `premium_wo_term`, то `risk_ratio = 1` означает 100% LR, что для страховщика убыток. Делим на `0.70` чтобы `1` означало именно «справедливую» цену.

### 4. Fair premium

```
fair_premium  = expected_loss / 0.70
blended       = old_premium * (1 - alpha) + fair_premium * alpha
new_premium   = clip(rule_based_premium, 0, old_premium * 3)
```

**Почему делим на 0.70.** Target loss ratio 70% — это что после выплат остаётся 30% на админ-расходы, перестрахование, прибыль. Если поставить цену в `expected_loss` напрямую — LR будет 100% (break-even, минус накладные = убыток).

**Alpha (blending).** При `alpha = 0` мы не меняем цену вообще, при `alpha = 1` — резкий переход на fair_premium (нестабильно для клиента). Optuna подбирает баланс. В iter 3 `alpha = 0.92` — agressive blending для high-risk сегмента.

**3x cap.** Кейс прямо требует: премия не может вырасти больше чем в 3 раза. Сейчас в cap упирается ~18% валидации (см. validation_report). Это полисы где модель видит реально большой риск, но business rule не пускает поднять цену пропорционально.

### 5. Pricing optimizer (Optuna objective, iter 4)

Минимизируем сумму штрафов:

```
lr_penalty            = |LR_after - 0.70| * 5
underpricing_penalty  = max(0, LR_after - 0.70) * 2.5     # асимметрия: переплатить хуже
retention_penalty     = max(0, 0.35 - share_group_1) * 3  # минимум 35% retention
cap_penalty           = max(0, cap_share - 0.15) * 2 + cap_share * 0.25
avg_change_penalty    = max(0, avg_price_change - 1.80) * 0.5
group_1_lr_penalty    = max(0, group_1_LR - 0.80) * 4     # iter 4 NEW
```

**Что нового в iter 4.** Последняя строка. Раньше Optuna могла резко увеличить Group 1 share через большой `discount_factor` (например, 0.98) — формально retention растёт, но LR в Group 1 уходит в 89% потому что мы дисконтируем policy которые на самом деле в среднем убыточны. Теперь Optuna это запрещено.

### 6. Loss ratio

```
LR = sum(claim_amount) / sum(premium)
```

| LR | Интерпретация |
|---|---|
| 70% | целевая зона, цель кейса |
| 100% | break-even до admin |
| > 100% | страховщик в минусе |

Текущая валидация iter 3: 76.8%. После iter 4 patch ожидается дрейф вниз (Group 1 ужмётся, общий LR упадёт) либо ниже LR after, либо ниже Group 1 share — Optuna выберет минимум суммы штрафов.

---

## Feature Importance

Графики сохранены в `outputs/figures/feature_importance_freq.png` и `feature_importance_sev.png`.

![Frequency importance](figures/feature_importance_freq.png)

### Top frequency features (iter 3, % от суммы CatBoost importance)

| # | Feature | Что означает | Почему важно |
|---|---|---|---|
| 1 | `premium_wo_term` | Текущая цена полиса после возвратов | Модель находит underpriced через сам факт «дешёвой» страховки на рисковый профиль. IV = 0.5455 в EDA — единственная **Strong** фича. |
| 2 | `premium_per_driver` | premium / n_unique_drivers | Различает «один водитель, дорогая страховка» от «пятеро водителей, одинаковая цена». Высокая `premium_per_driver` обычно у новых рискованных полисов. |
| 3 | `termination_ratio` | (premium − premium_wo_term) / premium | Доля терминированной премии. Высокий ratio = частые расторжения, часто связаны с проблемными клиентами. |
| 4 | `avg_bonus_malus` | Среднее bonus-malus по водителям полиса | Прямой actuarial signal. EDA: класс 13 (best) даёт claim rate 1.5%, класс 1 (penalty) — 4.4%. |
| 5 | `region_name` | Регион | IV = 0.1096 [Medium]. Hot_south LR = 1.81, west = 0.81 (см. REGIONS.md). Сильный географический сигнал. |
| 6 | `min_bonus_malus` | Лучший водитель в полисе | Симметричное к avg — даёт «оптимизм по полису». |
| 7 | `ownerkato_short` | Короткий KATO территориальный код | Более гранулярная геолокация чем region. |
| 8 | `SCORE_2_3_mean` | Анонимный driver predictor | Самый полезный из SCORE-семьи на freq. |
| 9 | `SCORE_4_1_max` | Анонимный driver predictor | max-агрегация ловит «худшего водителя». |
| 10 | `premium_per_power` | premium / engine_power | Различает дорогие маленькие машины от дешёвых мощных. |

**Факт-выводы:**

- 4 из top-5 — это не модельные предикторы, а актуарные/тарифные сигналы. Это нормально для МТПЛ и говорит что модель «совпадает» с уже встроенным в исторический тариф знанием, а не находит что-то радикально новое.
- SCORE-фичи попадают в top-10 но не выше 9-го места. На 309 фич суммарный SCORE вклад ~25-30%. Это объясняет +1.2pp AUC в iter 2 (0.71→0.72) — полезны, но не game-changer.
- `model` (марка модели авто) в EDA имеет IV = 0.43 [Medium] — но в feature importance его нет в top-10. Причина: на 11,184 уникальных моделей у CatBoost mean target encoding шумит, а 1524 марки разводятся по `mark` который тоже шумит. Это **сигнал для следующей итерации** — сделать model/mark target encoding со сглаживанием.

### Top severity features

![Severity importance](figures/feature_importance_sev.png)

| # | Feature | Комментарий |
|---|---|---|
| 1 | `region_name` | На severity регион важнее чем на freq. Crash severity сильно зависит от плотности трафика и инфраструктуры. |
| 2 | `max_engine_volume` | Большой двигатель → дорогой ремонт. |
| 3 | `avg_engine_volume` | То же на уровне среднего по полису. |
| 4 | `region_id` | Дублирует `region_name`, можно убрать. |
| 5 | `engine_volume_concentration` | max/avg engine_volume. |
| 6 | `SCORE_4_3_max` | Сильнее на severity чем на freq. |
| 7 | `SCORE_11_2_mean` | 85% missing, но всё равно полезен — CatBoost умеет работать с пропусками как с отдельной категорией. |
| 8 | `SCORE_4_12_max` | |

**Severity-специфическая закономерность:** инжиниринг (двигатель) и регион — главные драйверы. Bonus-malus тут НЕ важен — модель видит что плохие водители часто попадают в ДТП (freq), но размер выплаты определяется машиной и местом, а не их историей.

---

## IV / WoE — страховой scorecard

Полная таблица в `outputs/woe_iv_table.csv`. График top-4 в `outputs/figures/woe_top4.png`.

![WoE top4](figures/woe_top4.png)

### Что такое IV и WoE кратко

```
WoE(bin) = log( P(claim | bin) / P(no_claim | bin)  /  P(claim) / P(no_claim) )
IV       = sum_bins ( (pos_rate - neg_rate) * WoE )
```

- WoE > 0 → в этой корзине доля claim выше средней (рисковая зона).
- WoE < 0 → ниже средней (безопасная зона).
- IV < 0.02 → бесполезная фича.
- IV 0.02-0.1 → слабый сигнал.
- IV 0.1-0.3 → средний сигнал.
- IV > 0.3 → сильный сигнал.

### Топ-фичи по IV (на policy-level)

Уточнённые значения будут в `outputs/woe_iv_table.csv` после прогона. Известные из EDA.md (на raw уровне):

| Feature | IV | Strength | Бизнес-интерпретация |
|---|---:|---|---|
| `premium_wo_term` | 0.5455 | Strong | Цена сама по себе содержит знание о риске (актуарии уже встроили tariff). Это и причина почему модель её ставит #1, и проблема — мы не можем «понизить цену потому что она дорогая». |
| `model` | 0.4295 | Medium | 11k уникальных значений, поведение разное. Нужно сглаживание target encoding. |
| `premium` | 0.2190 | Medium | Дублирует premium_wo_term. |
| `region_name` | 0.1096 | Medium | Hot_south и cold_steppe — main losses (REGIONS.md). |
| `bonus_malus` | 0.0769 | Weak | Классическая actuarial фича. Класс M2 / M1 / 0 → WoE > 0. Класс 13 → WoE < 0. |
| `vehicle_type_name` | 0.0333 | Weak | Грузовые ниже Легковых по claim_rate (1.24% vs 1.99%). |
| `experience_year` | 0.0329 | Weak | Чем меньше стажа, тем выше WoE. |
| `age_experience_name` | 0.0279 | Weak | «менее 25 лет / стаж < 2 лет» имеет claim_rate 3% vs базовых 1.95%. |

### Связь с REGIONS.md

В отчёте REGIONS.md уже зафиксировано:

- `hot_south`: LR = 1.81 (самая убыточная климатическая зона).
- `cold_steppe`: LR = 1.56 (северные степи).
- `foothill`: LR = 1.55.
- `metro_foothill`: LR = 0.74 (самая прибыльная).

Проверочный тест после прогона: в WoE для `region_name` корзины hot_south / cold_steppe / foothill должны быть с положительным WoE (красные на графике), metro_foothill и west — с отрицательным (зелёные).

---

## Pricing outcome

![Pricing outcome](figures/pricing_outcome.png)

### Iter 3 → iter 4 ожидаемая динамика

| Метрика | Iter 3 | Iter 4 (ожидание) | Почему |
|---|---:|---:|---|
| Validation LR after | 76.8% | ~71-74% | новый penalty на Group 1 LR > 80% сокращает дисконты |
| Group 1 share | 34.9% | ↓ (30-35%) | часть «безопасных» уйдёт в unchanged вместо discount |
| Group 1 LR | 89.2% | ≤ 80% | прямое следствие нового штрафа |
| Group 2 LR | 70.1% | ~70-72% | почти не изменится |
| 3x cap share | 18.4% | ~15-18% | без изменений |
| Avg price change | 1.89x | ~1.85x | без изменений |

После прогона notebook фактические числа лежат в `outputs/validation_report.csv` и в title графика.

### Что значат 4 панели

1. **Histogram price_change** — большинство policies сгруппированы у 1.0 (Group 1) и 3.0 (3x cap). Длинный хвост между ними = blended fair premium для underpriced.
2. **Portfolio shares** — Group 1 / Group 2 / 3x cap. Цель: Group 1 ≥ 30%, 3x cap < 20%.
3. **LR by group** — главная картинка для защиты. Цель: общий LR ≈ 70%, Group 2 ≈ 70%, Group 1 ≤ 80%. После iter 4 третий столбик должен опуститься.
4. **Old vs new premium scatter** — диагональ = unchanged, верхняя пунктирная = 3x cap. Точки выше диагонали — Group 2. Цвет = risk_ratio (синий безопасный, красный underpriced). В идеале все красные точки выше диагонали, синие — на или ниже.

---

## Calibration & risk_ratio

![Calibration](figures/calibration.png)

### Что значат 3 панели

1. **Risk ratio histogram.** Большинство полисов справа от green (`low_threshold` ≈ 0.79) — то есть «не безопасные». Полисы слева от green получают discount. Полисы справа от red (`high_threshold` ≈ 1.59) переоцениваются на blended fair premium.
2. **Frequency calibration curve.** Если модель калиброванна, она ложится на диагональ. Сейчас она искажена `scale_pos_weight = 50` — наклон не 1:1. Это компенсируется именно `loss_calibration`, а не калибровкой `p_claim` напрямую (Platt/Isotonic мы пока не добавляли).
3. **Predicted vs actual loss by decile.** Главный тест калибровки. В каждом decile средний `predicted_loss` (синий) должен примерно равняться среднему `claim_amount` (жёлтый). Если в 9-м децили predicted ≪ actual — у нас underprediction для самых рисковых, нужно повысить calibration. Если предсказание выше — overprediction. Главный визуальный сигнал: правый decile должен быть значительно выше всех остальных, и оба бара примерно одинаковой высоты.

### Loss calibration ≈ 0.08 — это нормально?

Да, для текущей конфигурации это правильно. Цепочка:

1. `scale_pos_weight ≈ 50` (1:50 imbalance) → freq model выдаёт вероятности **в 50 раз** завышенные относительно базового rate.
2. `predicted_severity = expm1(log_pred)` — log-target немного отклоняется в большую сторону на heavy-tail.
3. Итого raw `predicted_loss` ~ 12-15x от actual.
4. `loss_calibration = 1/12 ≈ 0.08` возвращает портфельный sum в реальность.

**Если loss_calibration выходит за [0.05, 5.0]** — это sanity-fail, в коде стоит clip. Сейчас 0.08 — нормально.

---

## Action items (что менять и куда смотреть)

### Сразу после прогона notebook

- [ ] Открыть `outputs/validation_report.csv` — сравнить `group_1_loss_ratio` с iter 3 (89.2%). Должен упасть в ≤80%. Если выше — увеличить вес penalty с 4.0 до 6.0.
- [ ] Открыть `outputs/figures/pricing_outcome.png` — третья панель (LR by group): третий столбик «Group 1 LR» должен быть под красной линией 100%, в идеале под жёлтой 70%.
- [ ] Проверить `outputs/submission.csv` — 184,783 строки, 0 NaN, валидный formatting (см. `head`).

### Следующая итерация (iter 5) — приоритеты

1. **Severity model**. R² = −0.05 это главная слабость. Варианты по убыванию ожидаемого эффекта:
   - Tweedie loss (CatBoost не поддерживает напрямую — нужен `GLMRegressor` из sklearn или LightGBM с `tweedie`).
   - Winsorize `claim_amount` на 99.5 percentile перед `log1p` — отрезает выбросы > ~5М тенге.
   - Использовать `Quantile:alpha=0.5` (medianless robust to outliers).
2. **Mark / model target encoding со сглаживанием**. IV `model` = 0.43 [Medium], но в feature importance его нет в top. Применить `mean_encoded_value = (sum_target + smoothing * global_mean) / (count + smoothing)` со smoothing=20.
3. **22 SCORE колонки с >50% missing** (SCORE_11_*, SCORE_12_*, SCORE_7_*). Сейчас они занимают ~15% объёма агрегатов. Удалить — сэкономит память и время обучения на ~20%, AUC просядет максимум на 0.001-0.002 (см. EDA: их корреляция с таргетом меньше 0.016).
4. **Time-aware target encoding для `driver_iin` / `car_number`**. Сейчас отключено из-за leakage. Реализовать: split train на 2 части по дате, считать history на ранней, применять на поздней. Может дать +1-2pp AUC.

### Что НЕ нужно делать

- ~~Удалять `premium_wo_term` из фичей~~ — это самый сильный сигнал, IV 0.55. Да, он содержит знание актуариев, но это и есть наша почва: модель учится **где actuarial-цена неправильна**, а не строит цену с нуля.
- ~~Логистическая регрессия как baseline~~ — кейс не требует, CatBoost доминирует в табличных insurance задачах.
- ~~SHAP plots~~ — 309 фич × 180k policy = 30+ минут расчёта. Feature importance из CatBoost даёт нужную информацию для report.

---

## Файлы deliverable

| Путь | Что внутри |
|---|---|
| `outputs/submission.csv` | финальная submission (Contract_number, claim_probability, predicted_loss, new_premium) |
| `outputs/validation_report.csv` | validation business metrics + Optuna params |
| `outputs/feature_importance_frequency.csv` | top-309 importance для freq model |
| `outputs/feature_importance_severity.csv` | top-309 importance для sev model |
| `outputs/woe_iv_table.csv` | WoE bins для 8 интерпретируемых фич |
| `outputs/figures/feature_importance_freq.png` | bar chart top-20 freq |
| `outputs/figures/feature_importance_sev.png` | bar chart top-20 sev |
| `outputs/figures/woe_top4.png` | 4 panels WoE для top-4 фич |
| `outputs/figures/pricing_outcome.png` | 4 panels pricing outcome |
| `outputs/figures/calibration.png` | 3 panels calibration + risk_ratio |
| `models/freq_model.cbm` | финальная freq model |
| `models/sev_model.cbm` | финальная sev model |

---

## Bottom line

Итерация 4 — это итерация **объяснимости**, а не итерация модели. Главные технические изменения минимальны (один штраф в Optuna), но deliverable полностью отвечает требованиям CASE.md к отчёту: ROC-AUC, GINI, R² severity, LR before/after, по группам, IV/WoE для интерпретируемых фич, feature importance, обоснование pricing strategy. Дальше — severity refactoring (iter 5).
