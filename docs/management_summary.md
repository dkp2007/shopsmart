# ShopSmart — Management Summary

## Result

The executed Logistic Regression model achieved **70.3% accuracy**, **72.5% precision**, **87.3% recall**, **79.2% F1**, and **0.731 ROC-AUC** on the held-out test set. The always-purchase baseline was **64.8% accuracy**, so the model adds useful but moderate ranking power.

## What the data says

- Cart activity is the strongest observed purchase signal; purchase rates increase sharply as cart items rise.
- Premium membership, email traffic, more products viewed, and more previous orders are associated with higher purchase rates.
- Gender and payment method show little practical difference in the supplied data.
- The model supports prioritisation; it does not establish causation, intent, or customer lifetime value.

## Marketing use

Use the probability score in bands: low-cost nudges for high-probability customers, stronger offers for mid-probability customers, and limited spend on low-probability customers. Use a lower threshold when broad reach is cheap and missed buyers are costly; use a higher threshold when incentives are expensive.

## Caveats and next steps

Cart values contain logical inconsistencies, and cart value/discount may be leakage-like because they describe the current session. There is no time dimension, so the model cannot learn recency trends. Add time-stamped behaviour, calibrate probabilities, compare additional models, monitor drift, and validate campaigns with controlled experiments.

The delivered notebook is restart-and-run-all validated and includes the EDA, leakage-safe preprocessing pipeline, threshold analysis, confusion matrix, ROC curve, coefficient/odds-ratio view, new-customer prediction function, and cart-fix sensitivity check.

