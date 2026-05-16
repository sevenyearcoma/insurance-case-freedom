# AGENTS.md

## Project Context

This project is a hackathon solution for an MTPL / ОГПО insurance pricing case.

The business goal is not just to predict accidents. The goal is to build a policy-level insurance pricing engine that:

1. Estimates claim probability for each insurance policy.
2. Estimates expected claim severity.
3. Computes expected loss.
4. Detects where the current policy price is unfair relative to expected risk.
5. Produces a new premium under business constraints.
6. Reduces portfolio loss ratio toward the target level of ~70%.
7. Keeps as many clients as possible in the unchanged/decreased price group.

MTPL / ОГПО means mandatory third-party motor liability insurance.

The dataset is provided as CSV files:

- `train.csv`
- `test_final.csv`

The final output should be a CSV submission with:

- `Contract_number`
- `claim_probability`
- `predicted_loss`
- `new_premium`

---

## Critical Dataset Rule

The raw dataset is at driver-row level, but premium and claim values belong to the whole policy.

Multiple rows can share the same `contract_number`.

Important columns that belong to the policy, not to each driver row:

- `premium`
- `premium_wo_term`
- `claim_amount`
- `claim_cnt`
- `is_claim`

These values must be counted **once per policy**, not once per driver row.

Therefore, the main ML dataset must be aggregated to:

```text
1 row = 1 contract_number
```

Do not train final models directly on raw driver-level rows as independent policies.

---

## Main Modeling Approach

Use a frequency-severity insurance approach.

### Frequency model

Predict whether a policy will have a claim.

```text
target = is_claim
model = CatBoostClassifier
output = P(claim)
```

Important metrics:

- ROC-AUC
- GINI = 2 * AUC - 1
- F1-score
- PR-AUC if possible
- Lift@TopK / Recall@TopK if possible

### Severity model

Predict the expected claim amount for policies with claims.

```text
target = log1p(claim_amount)
train only on claim_amount > 0
model = CatBoostRegressor
output = E(claim_amount | claim)
```

Important metrics:

- MAE
- RMSE
- R²
- validation error on original claim scale after `expm1`

### Expected loss

```text
expected_loss = P(claim) * predicted_severity
```

### Fair premium

```text
fair_premium = expected_loss / 0.70
```

The target loss ratio is 70%.

---

## Preferred Tech Stack

Use:

- Polars for CSV reading, cleaning, joins, and feature engineering.
- CatBoost for ML models.
- Optuna for tuning pricing strategy and optionally model hyperparameters.
- SHAP for model explainability.
- WoE / IV for scorecard-style feature analysis.
- Pandas only when needed for CatBoost / sklearn compatibility.
- Scikit-learn for validation metrics.

Avoid unnecessary deep learning or reinforcement learning.

This is a tabular insurance pricing problem. Gradient boosting is the preferred practical solution.

---

## Business Logic

The key business framing:

> We are not simply identifying bad drivers. We are identifying policies where the current price is unfair relative to expected risk.

For each policy:

```text
risk_ratio = expected_loss / (premium_wo_term * 0.70)
```

Interpretation:

```text
risk_ratio < 1.0  -> current price covers risk
risk_ratio ~= 1.0 -> current price is fair
risk_ratio > 1.0  -> current price is too low for this risk
```

The pricing engine should change prices gradually and under constraints.

---

## Pricing Strategy

Do not simply set:

```text
new_premium = fair_premium
```

This can create unstable price changes.

Prefer a constrained pricing layer:

```text
raw_fair_premium = expected_loss / 0.70

blended_premium =
    old_premium * (1 - alpha) + raw_fair_premium * alpha
```

Then apply business rules:

```text
if risk_ratio < low_threshold:
    new_premium = old_premium * discount_factor

elif low_threshold <= risk_ratio <= high_threshold:
    new_premium = old_premium

else:
    new_premium = blended_premium
```

Finally apply constraints:

```text
new_premium = clip(new_premium, 0, old_premium * 3)
```

Constraints:

- Premium decrease can be up to 100%.
- Premium increase cannot exceed 3x current premium.
- Maximize the share of policies with unchanged or decreased premium.
- Target loss ratio should be close to 70%.

---

## Validation Metrics for Business

Always report both model metrics and business metrics.

### Before pricing

```text
loss_ratio_before = sum(claim_amount) / sum(premium_wo_term)
```

### After pricing

```text
loss_ratio_after = sum(claim_amount) / sum(new_premium)
```

Also report:

```text
group_1 = policies where new_premium <= premium_wo_term
group_2 = policies where new_premium > premium_wo_term
```

For each group:

```text
loss_ratio_group = sum(claim_amount) / sum(new_premium)
```

Report:

- overall loss ratio before
- overall loss ratio after
- group 1 loss ratio
- group 2 loss ratio
- share of group 1
- share of group 2
- average price change
- average increase among increased policies
- total premium before
- total premium after
- total claim amount

The hackathon solution should emphasize business impact, not only ML accuracy.

---

## Feature Engineering Priorities

Create policy-level aggregate features.

### Policy structure

From raw driver rows:

```text
row_count_in_policy
n_unique_drivers
n_unique_cars
n_unique_insurers
drivers_per_car
cars_per_driver
```

### Driver features

Aggregate:

```text
min_experience_year
max_experience_year
avg_experience_year
std_experience_year
experience_range

min_bonus_malus
max_bonus_malus
avg_bonus_malus

has_low_experience_driver
many_drivers_policy
```

### Vehicle features

Aggregate:

```text
min_car_age
max_car_age
avg_car_age
car_age_range

max_engine_volume
avg_engine_volume
max_engine_power
avg_engine_power

high_power_vehicle
old_vehicle
premium_per_power
```

### Premium / termination features

```text
termination_amount = premium - premium_wo_term
termination_ratio = termination_amount / premium
premium_per_driver = premium_wo_term / n_unique_drivers
```

### Date features

From `operation_date`:

```text
operation_year
operation_month
operation_quarter
```

### Categorical features

Useful categorical columns:

```text
region_id
region_name
vehicle_type_id
vehicle_type_name
age_experience_id
age_experience_name
is_individual_person
is_individual_person_name
is_residence
is_residence_name
ownerkato_short
mark
model
```

CatBoost can handle categorical features directly.

---

## Entity History Features

Use entity IDs carefully:

```text
driver_iin
insurer_iin
car_number
```

Do not blindly use these raw IDs as categorical model inputs unless explicitly testing.

Preferred usage is historical aggregates:

```text
driver_policy_count
driver_car_count
driver_claim_rate
driver_avg_claim_amount
driver_sum_claim_amount
driver_claim_cnt_sum

car_policy_count
car_driver_count
car_claim_rate
car_avg_claim_amount
car_sum_claim_amount

insurer_policy_count
insurer_claim_rate
insurer_avg_claim_amount
insurer_sum_claim_amount
```

Important leakage warning:

Historical aggregates should ideally be calculated in a time-aware or out-of-fold way.

If implementing quickly for hackathon, simple train-based aggregates may be acceptable, but clearly mark them as a simplified version and avoid using target values from validation rows when possible.

Best approach:

- split by `operation_date`
- for validation policies, use only earlier historical data
- for test policies, use train history only

---

## Leakage Rules

Avoid target leakage.

Do not use these as features:

```text
claim_amount
claim_cnt
is_claim
```

Do not use direct future information.

Be careful with target encodings and historical aggregates. If they use target values, they must be computed only from training folds or past data.

For final test predictions, it is acceptable to compute historical aggregates from the full train dataset and join them to test.

---

## Train / Validation Split

Prefer time-based validation if `operation_date` is reliable.

Example:

```text
train = earlier policies
validation = later policies
```

If time-based split is hard, use stratified random split on `is_claim`, but document that time-based validation is preferred for production.

Do not split raw rows before policy aggregation. First aggregate to policy level, then split.

---

## Recommended File Structure

Use this structure if creating files:

```text
.
├── AGENTS.md
├── requirements.txt
├── train.csv
├── test_final.csv
├── main.py
├── src/
│   ├── config.py
│   ├── data.py
│   ├── features.py
│   ├── models.py
│   ├── pricing.py
│   ├── metrics.py
│   └── explainability.py
├── models/
│   ├── freq_model.cbm
│   └── sev_model.cbm
├── outputs/
│   ├── submission.csv
│   ├── validation_report.csv
│   └── feature_importance.csv
└── notebooks/
```

For hackathon speed, a single `main.py` is acceptable, but keep functions clean.

---

## Required Output

Final submission should contain one row per policy in `test_final.csv`.

Required columns:

```text
Contract_number
claim_probability
predicted_loss
new_premium
```

Use exact casing if required by organizers.

Map:

```text
contract_number -> Contract_number
p_claim -> claim_probability
predicted_loss -> predicted_loss
new_premium -> new_premium
```

---

## Model Saving

Save models to:

```text
models/freq_model.cbm
models/sev_model.cbm
```

Use CatBoost native format.

---

## Explainability

Generate:

- CatBoost feature importance
- SHAP summary if feasible
- WoE / IV table for important features

For WoE / IV, focus on interpretable variables:

```text
bonus_malus
experience_year aggregates
region
vehicle_type
car_age
engine_power
n_unique_drivers
termination_ratio
```

The report should connect important features to business meaning.

Example:

```text
Policies with low driving experience, high engine power, bad bonus-malus, and many drivers per vehicle tend to have higher predicted expected loss.
```

---

## What Not To Do

Do not prioritize deep learning unless all baseline models are complete.

Do not implement reinforcement learning as the main solution.

Do not optimize only ROC-AUC.

Do not ignore severity.

Do not sum premium or claim amount across driver rows.

Do not submit driver-level predictions if the required output is policy-level.

Do not use `claim_amount`, `claim_cnt`, or `is_claim` as model features.

Do not make uncontrolled price changes without clipping to business constraints.

---

## Hackathon Priority Order

If time is limited, follow this order:

1. Read CSV with Polars.
2. Aggregate to policy level.
3. Create basic derived features.
4. Train CatBoostClassifier for `is_claim`.
5. Train CatBoostRegressor for `log1p(claim_amount)` on positive claims.
6. Compute `expected_loss`.
7. Build pricing strategy.
8. Validate loss ratio before/after.
9. Save submission.
10. Add feature importance / SHAP / WoE-IV.
11. Add Optuna pricing optimization.
12. Improve historical features with time-aware leakage control.

---

## Final Positioning for Report

The solution should be described as:

> A CatBoost-based frequency-severity insurance pricing engine that estimates policy-level expected loss and converts it into a constrained fair premium. The system targets a 70% portfolio loss ratio while minimizing unnecessary price increases and preserving customers whose current price is already fair.

Emphasize:

- policy-level aggregation
- frequency-severity modeling
- expected loss
- price fairness
- constrained premium optimization
- explainability
- business impact
