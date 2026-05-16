# DATASET.md

## Dataset Context

The dataset is provided as CSV files:

```text
train.csv
test_final.csv
```

Approximate file sizes:

```text
train.csv      ~550 MB
test_final.csv ~200 MB
```

Use Polars for memory-efficient CSV reading and feature engineering.

---

## Critical Dataset Rule

The dataset is presented at the level of drivers included in an insurance policy.

Policies are identified by:

```text
contract_number
```

For every driver inside the same policy, the following values are repeated:

```text
premium
premium_wo_term
claim_amount
claim_cnt
is_claim
```

These values refer to the whole policy, not to each individual driver.

Therefore, when calculating total profit, loss ratio, premiums, claims, or any other portfolio-level metrics:

```text
count premium and claim values once per contract_number
```

Do not sum them across all driver rows.

The ML dataset should be aggregated to:

```text
1 row = 1 contract_number
```

---

## Raw Columns

| Column | Description |
|---|---|
| `unique_id` | Unique row identifier |
| `contract_number` | Insurance policy number |
| `premium` | Original premium |
| `premium_wo_term` | Premium after policy termination/refund adjustment |
| `operation_date` | Policy issue date |
| `claim_amount` | Total claim payment amount |
| `claim_cnt` | Number of claim payments |
| `is_claim` | Claim indicator |
| `insurer_iin` | IIN of the policyholder |
| `driver_iin` | IIN of the driver |
| `is_individual_person` | Individual person flag code |
| `is_individual_person_name` | Individual person flag name |
| `is_residence` | Residence flag code |
| `is_residence_name` | Residence flag name |
| `region_id` | Region code |
| `region_name` | Region name |
| `bonus_malus` | Bonus-malus value |
| `age_experience_id` | Driving experience category code |
| `age_experience_name` | Driving experience category name |
| `experience_year` | Driving experience in years |
| `vehicle_type_id` | Vehicle type code |
| `vehicle_type_name` | Vehicle type name |
| `car_age` | Vehicle age |
| `ownerkato` | KATO code |
| `ownerkato_short` | Short KATO code |
| `model` | Vehicle model |
| `mark` | Vehicle brand / make |
| `car_number` | Vehicle registration number |
| `car_year` | Vehicle production year |
| `engine_volume` | Engine volume |
| `engine_power` | Engine power |

---

## Provided SCORE Columns

The dataset also contains many anonymized driver-level predictor columns.

They are named like:

```text
SCORE_1_1
SCORE_1_2
...
SCORE_12_10
```

These are described as driver predictors.

Treat them as raw numeric driver-level features.

When aggregating to policy level, create statistics for these columns:

```text
min
max
mean
std
```

At minimum:

```text
mean
max
```

Do not drop SCORE columns unless they are completely missing or unusable.

They may contain valuable signal.

---

## Known SCORE Columns

The dataset description includes these SCORE columns:

```text
SCORE_1_1
SCORE_1_2
SCORE_1_3
SCORE_1_4
SCORE_1_5
SCORE_1_6
SCORE_1_7
SCORE_1_8
SCORE_1_9
SCORE_1_10
SCORE_2_1
SCORE_2_2
SCORE_2_3
SCORE_3_1
SCORE_3_2
SCORE_3_3
SCORE_3_4
SCORE_3_5
SCORE_3_6
SCORE_3_7
SCORE_3_8
SCORE_3_9
SCORE_3_10
SCORE_4_1
SCORE_4_2
SCORE_4_3
SCORE_4_4
SCORE_4_5
SCORE_4_6
SCORE_4_7
SCORE_4_8
SCORE_4_9
SCORE_4_10
SCORE_4_11
SCORE_4_12
SCORE_4_13
SCORE_4_14
SCORE_4_15
SCORE_4_16
SCORE_4_17
SCORE_4_18
SCORE_4_19
SCORE_4_20
SCORE_4_21
SCORE_4_22
SCORE_4_23
SCORE_4_24
SCORE_4_25
SCORE_4_26
SCORE_4_27
SCORE_4_28
SCORE_4_29
SCORE_4_30
SCORE_5_1
SCORE_5_2
SCORE_5_3
SCORE_5_4
SCORE_5_5
SCORE_5_6
SCORE_5_7
SCORE_5_8
SCORE_5_9
SCORE_5_10
SCORE_5_11
SCORE_5_12
SCORE_6_1
SCORE_6_2
SCORE_6_3
SCORE_7_1
SCORE_7_2
SCORE_7_3
SCORE_8_1
SCORE_8_2
SCORE_8_3
SCORE_9_1
SCORE_9_2
SCORE_9_3
SCORE_9_4
SCORE_9_5
SCORE_9_6
SCORE_9_7
SCORE_9_8
SCORE_9_9
SCORE_9_10
SCORE_9_11
SCORE_9_12
SCORE_9_13
SCORE_9_14
SCORE_9_15
SCORE_9_16
SCORE_9_17
SCORE_9_18
SCORE_9_19
SCORE_9_20
SCORE_9_21
SCORE_9_22
SCORE_9_23
SCORE_9_24
SCORE_10_1
SCORE_10_2
SCORE_10_3
SCORE_10_4
SCORE_10_5
SCORE_10_6
SCORE_11_1
SCORE_11_2
SCORE_11_3
SCORE_11_4
SCORE_11_5
SCORE_11_6
SCORE_11_7
SCORE_11_8
SCORE_11_9
SCORE_11_10
SCORE_11_11
SCORE_11_12
SCORE_11_13
SCORE_11_14
SCORE_12_1
SCORE_12_2
SCORE_12_3
SCORE_12_4
SCORE_12_5
SCORE_12_6
SCORE_12_9_1
SCORE_12_8
SCORE_12_7
SCORE_12_10
```

Implementation should also dynamically detect columns starting with `SCORE_`, because the exact list may differ slightly between files.

---

## Target Columns

Use these only as targets / validation values, not as model input features:

```text
is_claim
claim_cnt
claim_amount
```

### Frequency Target

```text
is_claim
```

### Severity Target

```text
log1p(claim_amount)
```

Train severity model only on policies where:

```text
claim_amount > 0
```

---

## ID Columns

These are identifiers, not ordinary numeric features:

```text
unique_id
contract_number
insurer_iin
driver_iin
car_number
```

Use `contract_number` as the policy key.

Use `driver_iin`, `insurer_iin`, and `car_number` carefully. Prefer historical aggregate features rather than feeding raw IDs directly to the model.

---

## Recommended Policy-Level Aggregation

Group by:

```text
contract_number
```

### Policy-Level First Values

These values are policy-level and should be taken once per policy:

```text
premium.first()
premium_wo_term.first()
claim_amount.first()
claim_cnt.first()
is_claim.first()
operation_date.first()
region_id.first()
region_name.first()
vehicle_type_id.first()
vehicle_type_name.first()
```

For test data, target columns may be absent.

### Policy Structure Features

```text
row_count_in_policy
n_unique_drivers
n_unique_cars
n_unique_insurers
drivers_per_car
cars_per_driver
```

### Driver Aggregates

```text
min_experience_year
max_experience_year
avg_experience_year
std_experience_year
experience_range

min_bonus_malus
max_bonus_malus
avg_bonus_malus
std_bonus_malus
```

### Vehicle Aggregates

```text
min_car_age
max_car_age
avg_car_age
std_car_age
car_age_range

max_engine_volume
avg_engine_volume
std_engine_volume

max_engine_power
avg_engine_power
std_engine_power
```

### SCORE Aggregates

For all columns matching:

```text
SCORE_*
```

Create at least:

```text
mean
max
```

If compute budget allows:

```text
min
std
```

---

## Derived Features

Create useful derived features:

```text
termination_amount = premium - premium_wo_term
termination_ratio = termination_amount / (premium + 1)

experience_range = max_experience_year - min_experience_year
car_age_range = max_car_age - min_car_age

drivers_per_car = n_unique_drivers / (n_unique_cars + 1)
cars_per_driver = n_unique_cars / (n_unique_drivers + 1)

premium_per_driver = premium_wo_term / (n_unique_drivers + 1)
premium_per_power = premium_wo_term / (avg_engine_power + 1)

engine_power_concentration = max_engine_power / (avg_engine_power + 1)
engine_volume_concentration = max_engine_volume / (avg_engine_volume + 1)
```

Binary features:

```text
has_low_experience_driver = min_experience_year <= 2
many_drivers_policy = n_unique_drivers >= 3
high_power_vehicle = max_engine_power >= 200
old_vehicle = avg_car_age >= 15
```

Date features from `operation_date`:

```text
operation_year
operation_month
operation_quarter
```

---

## Categorical Features

CatBoost can consume categorical features directly.

Useful categorical columns after aggregation:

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
operation_month
operation_quarter
```

Cast categorical columns to string before passing to CatBoost.

---

## Entity History Features

Useful entities:

```text
driver_iin
insurer_iin
car_number
```

Generate historical aggregate features such as:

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
car_claim_cnt_sum

insurer_policy_count
insurer_claim_rate
insurer_avg_claim_amount
insurer_sum_claim_amount
insurer_claim_cnt_sum
```

### Leakage Warning

If these features use target values, they can leak information.

Preferred approach:

- use time-based split;
- compute validation history only from earlier training policies;
- for test, compute history from full train only.

For a fast hackathon baseline, simple train-based aggregates may be used, but mark them as simplified and avoid validation leakage if possible.

---

## Columns Not To Use As Features

Never include these in `feature_cols`:

```text
claim_amount
claim_cnt
is_claim
contract_number
unique_id
```

Also avoid raw leakage-like fields created directly from targets.

---

## Validation Split

Preferred:

```text
time-based split by operation_date
```

Example:

```text
train = earlier policies
validation = later policies
```

Fallback:

```text
stratified train_test_split by is_claim
```

Always split after aggregating to policy level.

---

## Required Output

Final submission must contain one row per policy from `test_final.csv`.

Recommended columns:

```text
Contract_number
claim_probability
predicted_loss
new_premium
```

Where:

```text
Contract_number = contract_number
claim_probability = frequency model probability
predicted_loss = claim_probability * predicted_severity
new_premium = constrained price from pricing optimizer
```

---

## Big Data / Performance Notes

Use Polars lazy or eager operations for large CSVs.

Prefer:

```python
pl.scan_csv(...)
```

for lazy pipelines when possible.

For simpler implementation:

```python
pl.read_csv(...)
```

is acceptable if memory allows.

Recommended performance practices:

- infer schema on enough rows;
- cast numeric columns explicitly;
- cast categorical columns to string;
- avoid converting the full raw dataset to pandas;
- convert only final policy-level dataset to pandas for CatBoost;
- cache intermediate policy-level dataset as Parquet if needed.

Recommended intermediate files:

```text
data/train_policy.parquet
data/test_policy.parquet
```

---

## Final Modeling Reminder

The dataset structure means the correct unit of prediction is the policy, not the driver row.

The intended solution should look like:

```text
raw driver-level CSV
-> policy-level aggregation by contract_number
-> derived policy features
-> CatBoost frequency model
-> CatBoost severity model
-> expected_loss
-> risk_ratio / current price unfairness
-> constrained pricing optimizer
-> submission.csv
```

