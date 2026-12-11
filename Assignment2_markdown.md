# ICT605 Assignment1


## Overview

The Open Electricity Platform provides API access to Australian electricity market data, including the Western Australian Wholesale Electricity Market (WEM). The API requires authentication via API key and returns data in JSON format.

## Key Points

- Open Electricity Platform：https://platform.openelectricity.org.au/dashboard
- After login in, we can create API key for free, 500 requests per day
- Our group use Google colab to request this living data. https://colab.research.google.com/drive/1wcrI0qbPzjHcKoz-VJVrtggYtShiuOqd?usp=sharing#scrollTo=-8Fdf-F75cPn
- For security reasons, the API key is not included in the code; you will need to generate your own API key and replace. Alternatively, you can simply click the Google Colab link to run the code. Since the data is real-time, the output and results may vary slightly each time it is executed.

## Parameters
| Parameter | Value | Description |
|-----------|-------|-------------|
| `metrics` | price | Electricity price ($/MWh) |
| `metrics` | demand | Total electricity demand (MW) |
| `metrics` | generation_renewable | Renewable generation output (MW) |
| `metrics` | renewable_proportion | Renewable proportion of total generation (%) |
| `metrics` | curtailment | Renewable curtailment volume (MW) |
| `metrics` | flow_imports | Interconnector import flow (MW) |
| `metrics` | flow_exports | Interconnector export flow (MW) |
| `interval` | 5m | Data interval (5 minutes) |

## Models
Baseline: Dummy Classifier (predicts the majority class "No Spike").

LR: Logistic Regression.

RF: Random Forest.

SVM: Support Vector Machine.

## Evaluation & Validation
We used Precision, Recall, F1-score, and AUC-ROC. Accuracy was not used as the main metric because the 0.45% spike prevalence makes it highly misleading (a model predicting "No Spike" always gets 99.5% accuracy). McNemar's test was used to check if the differences between models are statistically significant.

Baseline: 0% Recall.

LR (Best Model): 76.0% Recall, 0.8359 AUC.


McNemar Test: All pairwise comparisons (LR vs RF, LR vs SVM, RF vs SVM) yielded p < 0.001, proving the performance differences are statistically significant.

## SHAP explanation
Applied LinearExplainer to the LR model to explain predictions.

Demand: High demand increases spike risk.

Renewables: High renewable generation decreases risk.

Calendar: Specific months and hours affect risk.

## Usability & Decision Support
Dashboard: Shows current prices, AI risk levels, and SHAP reasoning.

Human-in-the-loop: Users can adjust the alert threshold slider to balance false alarms vs. missed spikes.

## Minimum Acceptable Result
Target: Precision, Recall, F1 > 0.50.

Status: Not Achieved.

Reason: LR met Recall (76%), but Precision (1.28%) and F1 (2.5%) were too low due to limited features and extreme imbalance.
