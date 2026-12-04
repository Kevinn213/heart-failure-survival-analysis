# Heart Failure Survival Analysis

Survival analysis of 299 heart failure patients: Kaplan-Meier curves, log-rank tests, a Cox proportional hazards model and a Random Survival Forest, with a focus on data quality, leakage and model assumptions.

**Research question:** Chicco & Jurman (2020) suggested that serum creatinine and ejection fraction alone are enough to predict survival. Does this still hold when time and censoring are handled properly?

## Dataset
[Heart Failure Clinical Records](https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records) (UCI): 299 patients, 12 clinical features, follow-up time and death event (96 deaths). Original study: Ahmad et al., PLOS ONE (2017).

## What I did
| Part | Content |
|---|---|
| 1 | Data checks: hidden mean imputation, skewed lab values (log transform), censoring |
| 2 | EDA, and why `time` must not be used as a feature (leakage: AUC 0.769 → 0.885) |
| 3 | Kaplan-Meier survival curves and log-rank tests |
| 4 | Cox proportional hazards model, hazard ratios, proportional-hazards check, stratified Cox |
| 5 | Cox vs Random Survival Forest with repeated 5-fold CV; permutation importance |
| 6 | Conclusion, limitations, future work |

## Key results
- Survival: 88% at 30 days, 58% at 250 days (Kaplan-Meier).
- Strongest predictors: **age, serum creatinine and ejection fraction** (consistent across log-rank tests, Cox and RSF).
- Cross-validated C-index (mean of 25 folds):

| Features | Cox | Random Survival Forest |
|---|---|---|
| All 11 | 0.700 | 0.733 |
| EF + creatinine | 0.680 | 0.730 |
| EF + creatinine + age | 0.712 | **0.756** |

- Answer to the research question: partly yes. Two features keep almost all of the predictive power, but adding age helps further.
- The proportional-hazards assumption was violated for ejection fraction, which may explain why RSF did better than Cox.

## Limitations
Small single-centre dataset, short follow-up, no external validation, and some values mean-imputed by the original authors. Educational project, not a clinical tool.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook heart_failure_survival.ipynb
```
Place `heart_failure.csv` in the same folder as the notebook.

## Tools
Python, pandas, lifelines, scikit-survival, scikit-learn, matplotlib, seaborn
