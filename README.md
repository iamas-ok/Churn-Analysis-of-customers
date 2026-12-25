# Customer Churn Analysis 📊

Exploratory customer churn analysis using **Python, Pandas, NumPy, and Matplotlib**. This project examines subscription cancellations, customer characteristics, revenue exposure, and customer experience metrics to better understand churn patterns.

## 🎯 Project Objectives

- Measure overall customer churn and retention.
- Compare churn across subscription plans, states, and subscription types.
- Explore the relationship between customer complaints, escalations, and churn.
- Classify customers by churn-risk score.
- Visualize cancellation trends over time.
- Examine customer lifetime value (CLTV) and revenue exposure.

## 🛠️ Tools & Libraries

- **Python** for analysis
- **Pandas** for data cleaning, grouping, and aggregation
- **NumPy** for numerical operations and conditional classification
- **Matplotlib** for charts
- **Jupyter Notebook** for an interactive analysis workflow

## 📁 Project Files

- `ChurnAnalysis.ipynb` — main analysis notebook
- `README.md` — project documentation

> Dataset files may be stored separately. Check the notebook's data-loading cells for the expected input paths and file names.

## 🔎 Analysis Workflow

### 1. Data preparation
- Inspect column types and missing values.
- Standardize categorical labels such as gender.
- Work with subscription, renewal, and cancellation dates.
- Prepare a working DataFrame for analysis and visualization.

### 2. Churn and retention metrics
- **Churn rate:** percentage of customers marked as churned (`churn_flag == 1`).
- **Retention rate:** `100 - churn_rate` (when churn and retention cover the same customer population).
- **Churn by plan/state/subscription type:** group customer records and compare average churn flags.

### 3. Customer value and experience
- **Monthly revenue at risk:** sum of `monthly_charges` for churned customers, as a simple monthly exposure measure.
- **CLTV:** examine the dataset's customer lifetime value field; distinguish it from realized revenue.
- **Average complaints per user:** total complaint counts divided by unique customer count, if missing complaint counts represent zero.
- **Escalation rate:** percentage of records with an escalation.
- **Escalation vs. churn:** explore the correlation between escalation indicators and churn flags.

### 4. Churn-risk segmentation
Example score bands used in the notebook:

| Churn score | Risk label |
| --- | --- |
| 50 or below | Low |
| Above 50 through 70 | Medium |
| Above 70 | High |

These are analysis-defined categories, not validated predictive risk probabilities.

### 5. Visualizations
- Monthly cancellation counts, grouped by cancellation month
- Churn rates by subscription plan
- Other exploratory charts for customer segments and business metrics

## 📈 Selected Notebook Observations

Examples seen during the analysis include:

- Monthly cancellation counts: February 2024 (1), May 2024 (1), September 2024 (2), October 2024 (1), and November 2024 (1).
- September 2024 had the highest cancellation count among those displayed months.

**Note:** These are outputs from a working notebook snapshot. Re-run all notebook cells from the beginning before publishing final metrics, since changes to the DataFrame can affect results.

## ▶️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/iamas-ok/Churn-Analysis-of-customers.git
   cd Churn-Analysis-of-customers
   ```

2. Install the core dependencies:

   ```bash
   pip install notebook pandas numpy matplotlib
   ```

3. Place the dataset in the location expected by the notebook, updating file paths if necessary.
4. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `ChurnAnalysis.ipynb` and run the cells from top to bottom.

## 💡 Business Questions

- Which subscription plans show higher churn rates?
- How does churn vary across geographic regions?
- Are customer complaints or escalations associated with churn?
- In which months are cancellations most frequent?
- Which customer segments may deserve closer retention analysis?

## ⚠️ Notes & Limitations

- Churn counts and churn rates are different: a monthly cancellation count alone is not a monthly churn rate.
- Correlation does not establish causation.
- CLTV is not automatically equivalent to realized revenue.
- Missing values should be interpreted based on the source data, rather than automatically treated as zero.
- Avoid publishing personal customer information, credentials, or private datasets.

## 👤 Author

GitHub: [iamas-ok](https://github.com/iamas-ok)

---

*An exploratory data analysis project for practicing data cleaning, business metrics, aggregation, and visualization with Python.*
