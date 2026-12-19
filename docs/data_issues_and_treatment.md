# Data Issues Found and Treatment

| Issue | Evidence | Treatment |
|---|---:|---|
| Missing values | 11 columns; 2,222 rows have at least one missing value | Median imputation for numeric fields; explicit Unknown category for categoricals, fitted on training data only |
| Skewed/high outliers | Session 325; Pages 45; Cart value 346; Discount 176; Days since visit 508 by IQR rule | Cap at training 1st/99th percentiles inside the pipeline; do not delete rows |
| Plausible age extremes | 58 by IQR rule; max age 74 | Retained because the values are plausible |
| Non-integer pages | 30 values | Cap first, then round Pages_Viewed to whole numbers |
| Cart inconsistency: no items but positive cart value | 2,105 rows | Add Cart_Value_Conflict_Flag and set Cart_Value_INR to 0 when Cart_Items is 0 |
| Cart inconsistency: items but missing cart value | 268 rows | Add conflict flag; leave value missing for pipeline imputation |
| Duplicate rows | 0 | Verified; no removal |
| Duplicate Customer_ID values | 0; all 10,000 IDs unique | Verified; keep ID only for traceability and exclude from model |
| Categorical predictors | 5 categorical columns | One-hot encode with drop-first and handle unknown categories |
| Numeric scale differences | Session, cart, discount, engagement, etc. use different units | StandardScaler fitted on training data only |

The model split is stratified 80/20 with random_state=42. The cleaned CSV is an inspection/export artifact; the model uses the train-fitted scikit-learn pipeline to avoid leakage.

