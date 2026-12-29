# FinSight Bank — Credit Risk & NPA Prediction (EDA & Feature Engineering)

End-to-end **Data Analyst** project on FinSight Bank's **2,000,000-record** relational loan dataset (9 tables, 2010–2024) covering data acquisition, Parquet optimization, data quality cleaning, 12 exploratory visualizations, 12 engineered credit-risk features, hypothesis testing, and business recommendations.

---

## Project Structure

```text
FinSight_EDA/
├── EDA.ipynb                                # Main Data Analyst notebook (Q1, Q2, Q3, Q5)
├── FinSight_Exam_Paper.docx                 # Exam problem statement & marking scheme
├── FinSight_Capstone_v2.docx                # Full project brief, rubric & business context
├── FinSight_EDA_Data_Analyst_Report.docx    # Technical report (What was done & Why)
├── datasets/                                # 9 raw CSV tables (ignored in Git)
├── parquet/                                 # Downcasted & cleaned Parquet files (ignored in Git)
├── dashboards/                              # 12 saved EDA charts (chart1..chart12 .png)
└── .gitignore                               # Ignores all files except EDA.ipynb
```

---

## What Is Implemented in [EDA.ipynb](EDA.ipynb)

- **Q1 — Data Acquisition, Joining & Cleaning:**
  - **Q1(a):** Downcasts `int64/float64` → `int32/float32` and saves all 9 tables to `parquet/` (skips CSV loading automatically if Parquet files already exist).
  - **Q1(b):** Loads only the **37 required columns** (out of 182 total, ~80% RAM reduction), converts low-cardinality strings to `category`, and joins all 9 tables on `loan_id` using index-aligned assignment (`2,000,000` rows, `0` orphan records).
  - **Q1(c) & Q1(d):** Flags dirty records (`dirty_flag`), treats negative `int_rate_pct`, zero `annual_inc_inr`, `dti_pct > 100`, negative `revol_util_pct`, and classifies/imputes `mths_since_last_delinq` (MNAR → `999`), `mort_acc` (MAR → `0`), and `emp_length_years` (MAR → job-title median).
  - **Q1(e):** Winsorises skewed monetary columns at the 1st/99th percentiles with a before/after `Mean`, `Std`, `Max` summary table and saves `parquet/finsight_clean.parquet`.
- **Q2 — Exploratory Data Analysis (12 Charts → `dashboards/`):**
  - Default class imbalance, CIBIL KDE separation, 12-panel skew histograms, top-20 correlation heatmap, 6-panel boxplots, default rate by grade (`A–G`), loan purpose, top 10 states, 2010–2024 annual trend (COVID-19 spike), RBI repo rate lag, LGD distribution, and CIBIL vs. LGD scatter plot.
  - Includes a cell to organize all 12 saved `.png` charts into `dashboards/`.
- **Q3 — Feature Engineering & Hypothesis Testing:**
  - **Q3(a)–(c):** Constructs all required repayment-burden, bureau-behaviour, and income/collateral features with `.describe()` and Pearson correlations against `lgd_pct`.
  - **Q3(d):** Applies `np.log1p()` to `annual_inc_inr` and `loan_amnt_inr` and reports before/after skewness.
  - **Q3(e):** Tests whether 2020 COVID-era defaults (`covid_issue_year_flag`) had significantly different `lgd_pct` using Welch's independent-samples t-test.
- **Q5 — Business Recommendations:**
  - 5 board-ready recommendations covering CIBIL `620–650` repricing, Grades `E–G` collateral/tenure rules, Small Business scorecard, `revol_util > 80%` early-warning alerts, and real-time EMI bounce monitoring.

---

## How to Run Locally

1. Ensure `pyarrow` is installed in your Python environment (`pip install pyarrow`).
2. Open [EDA.ipynb](EDA.ipynb) and select your Python kernel.
3. Run all cells from top to bottom (Parquet files in `parquet/` are reused automatically if already present).
