# CASE.md

## Case: MTPL / ОГПО Insurance Loss Scoring and Fair Pricing

This project is a hackathon solution for building a scoring model for loss-making MTPL / ОГПО insurance policies.

ОГПО is mandatory third-party motor liability insurance. It is a mass-market and socially important product, but it is often structurally loss-making for insurers because historical tariffs are averaged while real driver risks differ significantly.

The goal is to build a model and pricing pipeline that can estimate risk at the policy level and adjust premiums fairly.

---

## Problem Statement

Participants need to develop a policy scoring model that helps reduce MTPL portfolio loss ratio through fair pricing.

The solution should help the insurance company:

- reduce portfolio loss ratio;
- retain as many clients as possible;
- change policy price only where it is truly necessary;
- avoid punishing safe / low-risk drivers;
- identify policies where the current premium is too low relative to expected risk.

This is not just a classification task. It is a portfolio loss management and insurance pricing task.

---

## Key Insurance Concepts

### Premium

The amount paid by the client when purchasing the insurance policy.

At the moment of sale, the insurer knows the premium and client / driver / vehicle information, but does not know whether a claim will happen.

### Premium without termination

Some policies are terminated before the end of the insurance period. In that case, part of the premium can be returned to the client.

Therefore, actual insurer income is:

```text
premium_wo_term = premium minus refunded amounts due to terminated policies
```

This value is used for loss ratio calculations.

### Claims / Payments

Money paid by the insurer to injured parties after a road accident.

In the dataset this is represented by:

```text
claim_amount
claim_cnt
is_claim
```

### Loss Ratio

Main insurance business metric:

```text
loss_ratio = sum(claim_amount) / sum(premium_wo_term)
```

Interpretation:

```text
loss_ratio = 100%  -> insurer breaks even before admin expenses
loss_ratio > 100%  -> insurer is losing money
loss_ratio ≈ 70%   -> healthy target level
```

A ~70% loss ratio leaves room for administrative expenses, operations, and service improvements.

---

## Product Problems

MTPL / ОГПО is difficult because:

- tariffs are historically averaged;
- real driver risks differ strongly;
- careful drivers may overpay;
- risky drivers may underpay;
- multiple drivers can be connected to one vehicle;
- one driver can drive multiple vehicles;
- claim history is spread across drivers, cars, and policies;
- at policy sale time, future claims are unknown;
- claims are rare but can be very expensive.

This requires scoring, expected loss estimation, and price optimization.

---

## Business Objective

Develop a model that estimates the probability of a claim / accident for every insurance policy and uses it to calculate a new fair policy premium.

The new premium should target a loss ratio of approximately 70%:

1. across the entire portfolio;
2. separately for Group 1 and Group 2.

### Group 1

Policies where the premium stayed the same or decreased:

```text
new_premium <= old_premium
```

The larger this group is, the better.

### Group 2

Policies where the premium increased:

```text
new_premium > old_premium
```

Premium increases should be applied only to policies with risk that justifies the increase.

---

## Premium Adjustment Constraints

The pricing engine must respect these constraints:

```text
premium decrease: up to 100%
premium increase: no more than 3x current premium
```

In implementation:

```text
new_premium = clip(new_premium, 0, old_premium * 3)
```

Use `premium_wo_term` as the main current premium for loss ratio calculations.

---

## Dataset Overview

The dataset contains previously sold policies with:

- driver characteristics;
- vehicle characteristics;
- premium information;
- termination-adjusted premium information;
- claim information;
- raw and derived predictor columns.

The raw data is at driver-row level, but the business decision is at policy level.

The key policy identifier is:

```text
contract_number
```

---

## What the Model Should Predict

The model should estimate claim probability for every policy:

```text
P(claim)
```

Then the system should decide whether to:

- decrease the policy premium by X%;
- keep the premium unchanged;
- increase the premium by X%.

For business pricing, do not rely only on classification probability. Use an expected-loss approach:

```text
expected_loss = P(claim) * E(claim_amount | claim)
fair_premium = expected_loss / 0.70
```

---

## Recommended Modeling Approach

Use a frequency-severity approach.

### Frequency Model

Predict whether a policy has a claim:

```text
target = is_claim
model = CatBoostClassifier
output = claim_probability
```

### Severity Model

Predict claim amount conditional on a claim:

```text
target = log1p(claim_amount)
train subset = claim_amount > 0
model = CatBoostRegressor
output = predicted_severity
```

### Expected Loss

```text
expected_loss = claim_probability * predicted_severity
```

### Price Fairness

Use this to identify underpriced / overpriced policies:

```text
risk_ratio = expected_loss / (premium_wo_term * 0.70)
```

Interpretation:

```text
risk_ratio < 1.0  -> current price covers expected risk
risk_ratio ≈ 1.0  -> current price is fair
risk_ratio > 1.0  -> current price is too low relative to expected risk
```

---

## Required Deliverables

### Report

The report should include:

- exploratory data analysis;
- IV and WoE analysis;
- executable project code;
- full pipeline from preprocessing to model training;
- model quality metrics;
- GINI;
- ROC-AUC;
- F1-score;
- R² for severity model if applicable;
- portfolio loss ratio before pricing;
- portfolio loss ratio after pricing;
- justification of the chosen pricing strategy.

### Submission File

For every policy in the organizer's test file, output:

```text
Contract_number
claim_probability
predicted_loss
new_premium
```

The exact required file name can be `submission.csv` unless organizers specify otherwise.

### Model Files

Save ML models, for example:

```text
models/freq_model.cbm
models/sev_model.cbm
```

CatBoost native `.cbm` format is acceptable.

---

## Evaluation Focus

The solution should focus on both:

1. model quality;
2. business effect.

Important business metrics:

```text
loss_ratio_before = sum(claim_amount) / sum(premium_wo_term)
loss_ratio_after = sum(claim_amount) / sum(new_premium)
```

Also calculate separately:

```text
group_1_loss_ratio
group_2_loss_ratio
share_group_1
share_group_2
average_price_change
average_increase_for_increased_policies
```

---

## Critical Implementation Priorities

1. Aggregate raw data to policy level before modeling.
2. Do not duplicate premiums and claims across driver rows.
3. Use frequency-severity modeling, not only binary classification.
4. Create derived features from raw driver, vehicle, region, and policy data.
5. Use a constrained pricing optimizer after the ML model.
6. Optimize for target loss ratio and client retention.
7. Explain the model using feature importance, SHAP, WoE, and IV where practical.
8. Avoid target leakage.

---

## Recommended Tech Stack

Use:

```text
Polars       -> reading large CSV files and feature engineering
CatBoost     -> main ML models
Optuna       -> pricing strategy tuning and optional hyperparameter tuning
SHAP         -> explainability
WoE / IV     -> classical scoring analysis
Scikit-learn -> validation metrics
Pandas       -> compatibility layer for CatBoost / sklearn
```

Avoid RL and DL as main modeling methods for this hackathon. The data is tabular, time is limited, and the business needs explainability.

---

## Final Positioning

The final solution should be positioned as:

> A CatBoost-based frequency-severity insurance pricing engine that estimates policy-level expected loss and converts it into a constrained fair premium. The system targets a 70% portfolio loss ratio while minimizing unnecessary premium increases and preserving customers whose current price is already fair.

