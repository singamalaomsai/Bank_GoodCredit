<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:09090b,35:111827,70:0f2942,100:065f46&height=220&section=header&text=PR-0015%3A%20Bank%20GoodCredit&fontSize=36&fontColor=f8fafc&fontAlignY=38&desc=Credit%20Default%20Risk%20Scorecard%20%7C%20MySQL%20%E2%80%A2%20Leak-Free%20ML%20%E2%80%A2%2010-Decile%20Policy&descAlignY=62&descSize=16&descColor=cbd5e1" width="100%" alt="Bank GoodCredit Banner" />
</p>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.x-09090b?style=for-the-badge&logo=python&logoColor=38bdf8" alt="Python" /></a>
  <a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-project__banking-111827?style=for-the-badge&logo=mysql&logoColor=f59e0b" alt="MySQL" /></a>
  <a href="https://scikit-learn.org/"><img src="https://img.shields.io/badge/Scikit--Learn-Pipeline-0f2942?style=for-the-badge&logo=scikitlearn&logoColor=34d399" alt="Scikit-Learn" /></a>
  <a href="https://xgboost.readthedocs.io/"><img src="https://img.shields.io/badge/XGBoost-Ensemble-064e3b?style=for-the-badge&logo=xgboost&logoColor=ffffff" alt="XGBoost" /></a>
  <a href="#-final-model-performance"><img src="https://img.shields.io/badge/Test%20Gini-38.3%25%20(vs%2037.9%25)-059669?style=for-the-badge" alt="Test Gini" /></a>
  <a href="#-final-model-performance"><img src="https://img.shields.io/badge/Test%20AUC-0.692-1d4ed8?style=for-the-badge" alt="Test AUC" /></a>
</p>

<p align="center">
  An end-to-end <strong>FinTech Credit Risk Scorecard</strong> built on <strong>23,896 banking customers</strong> (4.20% default rate) combining MySQL ingestion, deduplication, 3-character bureau DPD decoding, leak-free pipeline encoding, 7-model benchmarking, and a <strong>10-decile credit policy rank-ordering engine</strong>.
</p>

---

## 📌 Project Overview

Accurate default prediction helps lenders reduce credit losses while keeping approval rates strong for low-risk borrowers. This project audits, cleans, engineers, and benchmarks a reproducible credit-risk pipeline across three relational MySQL tables from `project_banking`:

| Table | Raw Rows | Columns | Exact Dupes Removed | Clean Rows | Join Coverage |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Cust_Demographics`** | `23,896` | `83` | `0` (`0.00%`) | `23,896` | Primary (`1:1`) |
| **`Cust_Account`** | `186,329` | `21` | `2,401` (`1.29%`) | `183,928` | `23,896 / 23,896` |
| **`Cust_Enquiry`** | `413,188` | `6` | `13,827` (`3.35%`) | `399,361` | `23,896 / 23,896` |

* **Target (`Bad_label`):** `22,892` Non-Default (`0` — `95.80%`) vs. `1,004` Default (`1` — `4.20%`).
* **Final Modeling Matrix (`df_model_ready.pkl`):** `23,896 × 98` after dropping 10 demographic columns with `>85%` missingness.

---

## 🧭 End-to-End Architecture Pipeline

<p align="center">
  <img src="https://img.shields.io/badge/1.%20Extract-MySQL%20%E2%86%92%20Local%20.pkl%20Cache%20(3%20Tables)-09090b?style=for-the-badge" alt="Extract" />
  <br /><br />
  <img src="https://img.shields.io/badge/2.%20Audit-Join%20Verification%20%26%20Duplicate%20Detection-111827?style=for-the-badge" alt="Audit" />
  <br /><br />
  <img src="https://img.shields.io/badge/3.%20Clean-Deduplicate%20%7C%20Blank%20%E2%86%92%20NaN%20%7C%20Token%20Scan-1e293b?style=for-the-badge" alt="Clean" />
  <br /><br />
  <img src="https://img.shields.io/badge/4.%20Engineer-DPD%20Decoding%20%7C%20Utilization%20%7C%2090d%20Enquiries-0f2942?style=for-the-badge" alt="Engineer" />
  <br /><br />
  <img src="https://img.shields.io/badge/5.%20Benchmark-7%20Models%20%7C%205--Fold%20Stratified%20CV%20%7C%20Gini%20%26%20KS-1d4ed8?style=for-the-badge" alt="Benchmark" />
  <br /><br />
  <img src="https://img.shields.io/badge/6.%20Diagnose-OOF%20Cutoff%20%7C%20PR%20Curve%20%7C%20Calibration%20%7C%20Gain-065f46?style=for-the-badge" alt="Diagnose" />
  <br /><br />
  <img src="https://img.shields.io/badge/7.%20Deliver-Ensemble%20(38.3%25%20Gini)%20%26%2010--Decile%20CSV-059669?style=for-the-badge" alt="Deliver" />
</p>

---

## ⚙️ Key Engineering & Modeling Decisions

1. **Duplicate Hygiene & True Missingness Discovery:**
   - Removed **`2,401` exact duplicates** in `Cust_Account` and **`13,827` exact duplicates** in `Cust_Enquiry` prior to customer-level aggregation so counts, balances, and recency features stayed accurate.
   - Standardized empty and whitespace-only MySQL `VARCHAR` strings to `NaN` before casting numerics, exposing structural nulls such as `amt_past_due` (`99.53%`), `rateofinterest` (`86.67%`), `cashlimit` (`81.06%`), and `creditlimit` (`73.78%`).
2. **Safe 3-Character Bureau Payment History Parsing:**
   - Stripped literal `"` wrappers and whitespace from `paymenthistory1` and `paymenthistory2` *separately* (preventing `str(NaN)` artifacts and window shifts) before concatenating and mapping tokens (`STD`, `SMA`, `SUB`, `DBT`, `LSS`, `XXX`, and numeric DPD values).
   - Engineered delinquency depth (`max_dpd_ever`, `total_dpd_30_plus`, `min_months_last_30_plus`), zero-safe utilization ratios (`fillna(0)`), and 90/365-day enquiry velocity features.
3. **Leak-Free Preprocessing & Honest Validation:**
   - Wrapped a custom `FrequencyEncoder` directly inside the scikit-learn `Pipeline` for high-cardinality categoricals (`>15` unique values) so CV folds never peek at validation frequencies.
   - Tuned decision thresholds strictly on **out-of-fold (`cross_val_predict`)** training probabilities and evaluated probability calibration with **Brier Score**.
4. **Calibrated Ensemble Blending:**
   - Benchmarked **7 classifiers**: `Logistic Regression`, `Decision Tree`, `Random Forest`, `Extra Trees`, `Gradient Boosting`, `HistGradientBoosting`, and `XGBoost`.
   - Removed `class_weight="balanced"` from the ensemble's Random Forest so the unweighted soft-voting blend (`RF + XGB + HGB`, weights `1.0 / 1.5 / 1.0`) combined probabilities on a consistent scale.

---

## 📊 Final Model Performance

| Metric | Result | Benchmark / Reference |
| :--- | :---: | :---: |
| **Final Ensemble Hold-Out ROC-AUC** | **`0.692`** | `0.500` Random Baseline |
| **Final Ensemble Hold-Out Gini** | **`38.3%`** | **`37.90%` Project Benchmark** |
| **Default Rate (Portfolio)** | **`4.20%`** | `1,004 / 23,896` Customers |

### 💳 Credit Policy Tiers (10-Decile Strategy)
* **Deciles 1–2 (Top 20% Risk) — Enhanced Verification / Auto-Decline:** Route applicants—especially those with `4+` enquiries in 90 days or prior `30+ DPD` history—to manual underwriting, income verification, or co-signers.
* **Deciles 3–5 (Moderate Risk) — Risk-Based Pricing:** Apply tighter credit limits, shorter tenures, and risk-adjusted pricing for elevated utilization or unsecured enquiry share (`perc_unsecured_others`).
* **Deciles 6–10 (Lowest-Risk 50%) — Fast-Track Approval:** Automate approvals to lower underwriting cost and improve conversion, monitoring quarterly PSI and rolling Gini/KS drift.

---

## 🗂️ Repository Contents & Outputs

```text
PR-0015-Bank-GoodCredit/
├── Bank_GoodCredit.ipynb                       # Complete audited end-to-end notebook
├── Model_Comparison_7Models.csv                # 7-model CV & hold-out benchmark table
├── Deliverable_2_Feature_Gain.csv              # Normalized XGBoost gain feature matrix
├── Deliverable_3_Rank_Ordering.csv             # 10-decile scorecard table (Lift, Capture %, KS)
├── Bank_GoodCredit_EDA_Charts.png              # 4-panel EDA risk drivers chart
├── Bank_GoodCredit_7Model_ROC.png              # 7-model ROC & Gini comparison
├── Bank_GoodCredit_Permutation_Importance.png  # Top 15 predictors by permutation importance
├── Bank_GoodCredit_Diagnostics.png             # Confusion Matrix, PR, Calibration & Gain
├── Bank_GoodCredit_Evaluation_Charts.png       # Final Ensemble ROC & Decile Capture chart
└── README.md
```

### Quick Setup & Reproduction
```python
import pandas as pd

# Inspect the exported deliverables directly
bench = pd.read_csv("Model_Comparison_7Models.csv")
rank  = pd.read_csv("Deliverable_3_Rank_Ordering.csv")

print(bench.head())
print(rank[["Decile", "Total_Customers", "Bad_Rate_%", "Cum_Bad_Capture_%", "KS_%", "Lift"]])
```

> **Security Note:** Live database credentials are read via environment variables (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`), and the notebook falls back gracefully to local `.pkl` cache files when present.

---

## ⚠️ Limitations & Next Steps

* **Rare-Event Variance:** With `4.20%` default rate (`~201` defaults across `4,780` hold-out test customers), individual 478-row deciles can exhibit minor rank fluctuations.
* **Future Work:** Add quarterly **Population Stability Index (PSI)** drift monitoring, evaluate WoE/IV-binned logistic scorecards for regulatory interpretability, and recalibrate probability cutoffs periodically as portfolio risk shifts.

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:065f46,35:0f2942,70:111827,100:09090b&height=110&section=footer" width="100%" alt="Footer Wave" />
  <br />
  Built by <strong>Singamala Om Sai</strong> • <a href="https://github.com/singamalaomsai">GitHub Profile</a>
</p>
