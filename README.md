# AML Transaction Alert Prioritisation

A machine-learning alert-prioritisation study on the IBM synthetic anti-money-laundering
dataset (`HI-Small_Trans`), comparing a rules baseline, a logistic regression and XGBoost.
It also includes a simulated case-management MIS built from the model alerts.

> **Synthetic data only.** Labels come from IBM's data generator. Nothing here reflects real
> customers, real laundering or regulatory findings.

## Headline results (chronological test period, 8 to 18 Sep 2022)

| Model | Threshold | Precision | Recall | F1 | Avg. precision | Alerts | Alert rate | Lift |
|---|---|---|---|---|---|---|---|---|
| Rules | score >= 3 | 0.020 | 0.068 | 0.031 | 0.008 | 6,109 | 0.60% | 11x |
| Logit | 0.958 | 0.204 | 0.193 | 0.199 | 0.113 | 1,699 | 0.17% | 115x |
| **XGBoost** | 0.981 | **0.547** | **0.466** | **0.503** | **0.382** | 1,531 | 0.15% | 309x |

XGBoost: 837 true positives, 694 false positives, 960 missed (test prevalence 0.177%,
1,797 positives in 1,015,564 transactions).

![Model comparison](figures/Model_comparison.png)
![Precision-recall curves](figures/Precision_recall.png)

## Approach

1. **Data:** 5,078,345 transactions, split chronologically 60/20/20 into train, validation and test
   (no overlap; see `results/Split_audit.csv`).
2. **Features** (see `results/XGB_importance.csv`): payment-format and currency indicators
   (`fmt_*`, `ccy_*`), `log_count`, `amount_ratio`, `new_recipient`, `hour_utc`, `self_transfer`,
   `same_bank`, `cross_currency`, and others. `results/Feature_mapping.csv` maps the codes to labels
   (for example `fmt_1` = ACH).
3. **Training:** all 2,299 training positives plus up to 200,000 sampled negatives, positive class
   weight about 87, fixed XGBoost settings.
4. **Threshold selection:** chosen on the validation set by F1 (see `results/Selection.csv`),
   then applied unchanged to the test set.
5. **Baselines:** a rule-score system and a logistic regression.
6. **MIS:** alerts are grouped by sender and day into cases with simulated priority, due dates and
   referral routing.

![Feature importance](figures/Feature_importance.png)

## Daily alert volume

![Daily alerts](figures/Daily_alerts.png)

Alerts fall away after 10 Sep because **transaction volume** collapses, not because of model
drift: the test period has 654,467 transactions on 9 Sep, 208,325 on 10 Sep, and only a few hundred
or fewer per day from 11 Sep. The late-period rows are dominated by labelled laundering
(about 58 to 73% prevalence per day, versus about 0.1 to 0.2% in the first three days), a property of
the synthetic generator. Headline test metrics are therefore driven by the first three days.
See `results/Daily.csv`.

## MIS snapshot (simulated)

| Metric | Value |
|---|---|
| Test rows | 1,015,564 |
| Test positives | 1,797 |
| Selected-model alerts | 1,531 |
| Cases | 1,388 |
| Senior referrals | 1,236 |
| Overdue cases | 1,234 |

Cases are all "pending at snapshot" with simulated 2/7-day deadlines, so the overdue and
referral counts are artefacts of the simulation, not operational findings.
The Excel workbook `reports/AML_Final_MIS.xlsx` contains all tables and charts.

## Repository layout

```
.
├── README.md
├── data/                    # place HI-Small_Trans.csv here (not committed)
├── results/                 # exported tables (CSV)
│   ├── Model_comparison.csv  Selection.csv  Validation_grid.csv  PR_curves.csv
│   ├── XGB_importance.csv    Logit_coefficients.csv  Feature_mapping.csv
│   ├── Split_audit.csv       Training_audit.csv  Methodology.csv
│   └── Daily.csv  Alerts.csv  Cases.csv  MIS.csv
├── figures/                 # PNG charts
├── reports/AML_Final_MIS.xlsx
├── docs/
│   ├── LIMITATIONS.md
│   └── session_info.txt     # R 4.5.0, xgboost 3.2.1.1, data.table 1.18.2.1, ggplot2 4.0.3
└── scripts/verify_results.py
```

## Verify the exported results

```bash
pip install pandas
python scripts/verify_results.py
```

This reconciles the result tables with each other (alert totals, confusion matrix, case counts,
split chronology). All 11 checks pass on the current exports.

## Limitations (summary)

Full discussion in [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md).

- **Exploratory test:** the test period was previously inspected for the rules baseline, so it is not a
  fresh holdout. Test prevalence (0.177%) is also higher than validation (0.106%).
- **Logit baseline is poorly specified:** coefficients show perfect collinearity (all `fmt_*` dummies
  plus an intercept; intercept about -2.9e9), so the XGBoost-versus-logit gap is probably overstated.
- **Alert budget:** thresholds maximise validation F1 and give about 0.1% alert rate. The 1% budget
  in the methodology is illustrative only.
- **Scores are not calibrated probabilities.**
- Short simulated period, no KYC data, no external validation. Model priority is not a regulatory
  determination.
- **Feature dependence:** `fmt_1` (ACH) carries 53% of XGBoost gain. This may reflect the data
  generator rather than real-world signal.

## Reproducibility

Results were produced in R 4.5.0 (Windows 11) with `xgboost`, `data.table`, `lubridate`, `ggplot2`
and `openxlsx`. Exact versions are in `docs/session_info.txt`.
The modelling script is not included in this folder: add it as `scripts/` (for example
`scripts/aml_pipeline.R`) before publishing if you want the full pipeline to be re-runnable.

## Data source

IBM Transactions for Anti Money Laundering (AML), `HI-Small`: https://github.com/IBM/AML-Data
Please follow the dataset's licence and citation requirements.
