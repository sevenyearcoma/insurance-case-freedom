# BONUS_MALUS.md

## Bonus-Malus Context

`bonus_malus` is an insurance rating factor used in MTPL / ОГПО pricing.

It reflects the insured person's accident history and changes the premium coefficient depending on the current class and the number of insurance cases caused by the insured person.

In the dataset, the column:

```text
bonus_malus
```

should be treated as an important risk/pricing feature.

It can be used for:

- claim probability modeling;
- risk segmentation;
- WoE / IV analysis;
- SHAP interpretation;
- pricing fairness explanation;
- detecting whether the current policy price is fair relative to historical driving risk.

---

## Important Modeling Notes

Do not treat `bonus_malus` as a random numeric feature only.

It has business meaning:

```text
higher coefficient -> worse / riskier class -> higher premium multiplier
lower coefficient  -> better / safer class -> lower premium multiplier
```

For feature engineering, useful derived features may include:

```text
min_bonus_malus
max_bonus_malus
avg_bonus_malus
worst_bonus_malus
bonus_malus_range
has_bad_bonus_malus_class
has_good_bonus_malus_class
```

Because the dataset is driver-level but the final task is policy-level, aggregate `bonus_malus` from driver rows to policy level by `contract_number`.

Recommended policy-level aggregation:

```text
min_bonus_malus = minimum coefficient among drivers in policy
max_bonus_malus = maximum coefficient among drivers in policy
avg_bonus_malus = average coefficient among drivers in policy
worst_bonus_malus = maximum coefficient among drivers in policy
bonus_malus_range = max_bonus_malus - min_bonus_malus
```

`worst_bonus_malus` / `max_bonus_malus` is especially important because one risky driver can increase the risk of the whole policy.

---

## Bonus-Malus Transition Table

The table below describes how the bonus-malus class changes depending on the number of insurance cases caused by the policyholder / insured person.

| Current class | Coefficient | Next class if 0 claims | Next class if 1 claim | Next class if 2 claims | Next class if 3 claims | Next class if 4+ claims |
|---|---:|---|---|---|---|---|
| M2 | 3.50 | M1 | M2 | M2 | M2 | M2 |
| M1 | 3.00 | M | M2 | M2 | M2 | M2 |
| M | 2.45 | 0 | M2 | M2 | M2 | M2 |
| 0 | 2.30 | 1 | M2 | M2 | M2 | M2 |
| 1 | 1.55 | 2 | M | M1 | M2 | M2 |
| 2 | 1.40 | 3 | 1 | M | M1 | M2 |
| 3 | 1.00 | 4 | 1 | M | M1 | M2 |
| 4 | 0.95 | 5 | 2 | 0 | M1 | M2 |
| 5 | 0.90 | 6 | 3 | 0 | M | M2 |
| 6 | 0.85 | 7 | 4 | 1 | M | M2 |
| 7 | 0.80 | 8 | 4 | 1 | M | M2 |
| 8 | 0.75 | 9 | 5 | 2 | M | M2 |
| 9 | 0.70 | 10 | 5 | 2 | 0 | M2 |
| 10 | 0.65 | 11 | 6 | 3 | 0 | M2 |
| 11 | 0.60 | 12 | 6 | 3 | 0 | M2 |
| 12 | 0.55 | 13 | 6 | 3 | 0 | M2 |
| 13 | 0.50 | 13 | 7 | 3 | 0 | M2 |

---

## Class Meaning

Approximate interpretation:

| Class group | Meaning | Risk interpretation |
|---|---|---|
| M2, M1, M, 0 | Penalty / bad classes | High-risk history, high coefficient |
| 1-2 | Weak / below-normal class | Elevated risk |
| 3 | Base class | Neutral baseline coefficient = 1.00 |
| 4-13 | Bonus / good classes | Better history, lower coefficient |

Class 3 is the neutral base class with coefficient `1.00`.

Classes above 3 usually imply better historical behavior and lower premiums.

Classes below 3, including `M`, `M1`, and `M2`, imply worse historical behavior and higher premiums.

---

## Suggested Feature Engineering

If the raw dataset provides only numeric `bonus_malus`, create numeric features directly:

```python
min_bonus_malus
max_bonus_malus
avg_bonus_malus
bonus_malus_range
has_penalty_bonus_malus = max_bonus_malus > 1.0
has_strong_penalty_bonus_malus = max_bonus_malus >= 2.0
has_good_bonus_malus = min_bonus_malus <= 0.75
```

If a class column is available or can be mapped from coefficient, create class-based features:

```python
bonus_malus_class
worst_bonus_malus_class
best_bonus_malus_class
has_m_class
has_base_class_3
has_bonus_class_10_plus
```

---

## Coefficient to Class Mapping

If needed, the following mapping can be used:

| Coefficient | Class |
|---:|---|
| 3.50 | M2 |
| 3.00 | M1 |
| 2.45 | M |
| 2.30 | 0 |
| 1.55 | 1 |
| 1.40 | 2 |
| 1.00 | 3 |
| 0.95 | 4 |
| 0.90 | 5 |
| 0.85 | 6 |
| 0.80 | 7 |
| 0.75 | 8 |
| 0.70 | 9 |
| 0.65 | 10 |
| 0.60 | 11 |
| 0.55 | 12 |
| 0.50 | 13 |

---

## Python Mapping Example

```python
BONUS_MALUS_COEF_TO_CLASS = {
    3.50: "M2",
    3.00: "M1",
    2.45: "M",
    2.30: "0",
    1.55: "1",
    1.40: "2",
    1.00: "3",
    0.95: "4",
    0.90: "5",
    0.85: "6",
    0.80: "7",
    0.75: "8",
    0.70: "9",
    0.65: "10",
    0.60: "11",
    0.55: "12",
    0.50: "13",
}

BAD_BONUS_MALUS_CLASSES = {"M2", "M1", "M", "0", "1", "2"}
GOOD_BONUS_MALUS_CLASSES = {"8", "9", "10", "11", "12", "13"}
```

---

## How To Explain It In The Report

Recommended wording:

> Bonus-malus was treated as a core actuarial risk indicator. It reflects previous insurance history and directly affects the premium coefficient. Since the dataset is provided at driver level while the business decision is made at policy level, we aggregated bonus-malus values across drivers inside each policy. The maximum bonus-malus coefficient was interpreted as the worst-risk driver in the policy, while the average coefficient represented the overall driver composition. These features were used both in the frequency model and in explainability analysis through SHAP and WoE/IV.

---

## Codex Implementation Requirements

When implementing this project:

1. Use `bonus_malus` as a key feature.
2. Aggregate it to policy level before final modeling.
3. Do not use claim targets when creating bonus-malus features.
4. Include bonus-malus in WoE / IV analysis if possible.
5. Include bonus-malus in SHAP / feature importance reporting.
6. Prefer interpretable names such as `max_bonus_malus`, `avg_bonus_malus`, `bonus_malus_range`.
7. Treat high coefficients as higher risk and low coefficients as lower risk.
