# Statistical Investigation of Manufacturing Productivity and Downtime Factors

**AnalystLab Africa · Experience Lab Internship Programme · Week 8 · Track 2: Data Science**
Project submitted by **Shammah Ndubuisi**

This project applies statistical methods to a soda bottling production line to answer three practical questions:

1. How efficiently does the line run against the minimum expected batch time?
2. Which downtime factors cause the most delay, and which are operator-related?
3. Do operators or products differ in production performance?

The data covers **38 batches, 4 operators, 6 products and 12 downtime factors**, recorded between 29 August and 3 September 2024.

---

## Headline results

| Measure | Result |
|---|---|
| Production efficiency (total standard time ÷ total actual time) | **64.0%** (2,470 standard minutes against 3,858 actual minutes) |
| Mean actual batch duration / median | 101.5 / 100.0 minutes |
| Mean excess production time per batch | 36.5 minutes |
| Total recorded downtime | 1,388 minutes (23.1 hours) |
| Top three downtime factors | Machine adjustment (23.9%), machine failure (18.3%), inventory shortage (16.2%): **58.4% combined** |
| Operator-related downtime | 776 minutes (**55.9%**); the remaining 612 minutes (44.1%) are not operator-related |
| Operator differences (excess time, efficiency, downtime) | Not significant (Kruskal-Wallis p = 0.719, 0.604 and 0.928) |
| Product differences (excess time, efficiency) | Not significant (Kruskal-Wallis p = 0.293 and 0.623) |

**How to read the statistical results.** None of the 12 hypothesis tests reached significance, and all Holm-adjusted p-values are 1.00. With only 38 batches, a one-way test across four operators reaches 80% power only for a very large effect (Cohen's *f* of about 0.57). A non-significant result is therefore **absence of evidence, not evidence of equal performance**, and nothing in this project should be used to rank or judge individual operators. "Operator-related" is a classification of downtime factors supplied in the data, not a finding of individual fault.

---

## Repository contents

```
.
├── README.md
├── Week8_DS_Manufacturing_Statistical_Analysis.ipynb   # Complete analysis (Tasks 1-6), executed with outputs
├── Manufacturing_Line_Productivity.xlsx                # Source workbook (four tables)
├── data_dictionary_mlp.csv                             # Data dictionary
├── cleaned_data/
│   ├── batch_level_clean.csv                           # One row per batch with all derived variables
│   ├── downtime_long_recorded.csv                      # One row per batch and downtime factor with recorded minutes (61 records)
│   ├── downtime_long_full_grid.csv                     # All 456 batch-by-factor combinations (blanks set to 0)
│   ├── products_clean.csv
│   ├── downtime_factors_clean.csv
│   ├── cleaned_manufacturing_data.xlsx                 # All cleaned tables in one workbook
│   └── hypothesis_test_results.csv                     # Every test, statistic, p-value, effect size and decision
└── reports/
    ├── Week8_Statistical_Report_Manufacturing_Productivity.docx   # Written statistical report
    └── Week8_Findings_and_Recommendations.pptx                    # Presentation of findings
```

The notebook reads the workbook and data dictionary from its own folder. If you move them into a subfolder, update the file paths in the first data-loading cells.

---

## What the notebook does

| Section | Task | Content |
|---|---|---|
| 1 | Data exploration and preparation | Import four tables; check types, missing values and duplicate batch IDs; reshape the wide Line downtime table to long format; join tables; calculate actual duration and excess time; create analytical variables; export cleaned datasets |
| 2 | Descriptive statistics | Mean, median, minimum, maximum and standard deviation of duration; excess time; efficiency; downtime totals and distribution; Pareto chart; notably long batches |
| 3 | Operator performance | Hypotheses, assumption checks, Kruskal-Wallis tests with an ANOVA cross-check, power analysis, operator-related downtime patterns |
| 4 | Downtime factor investigation | Contribution, frequency and operator-related split; factor-by-operator and factor-by-product patterns |
| 5 | Product performance | Size, flavour and minimum batch time; comparison relative to each product's own minimum |
| 6 | Interpretation and recommendations | Test summary with Holm adjustment, interpretation, limitations, recommendations |

### Key definitions

- **Actual batch duration** = elapsed minutes from Start Time to End Time. A batch that crosses midnight is handled with a modulo-24-hour calculation (one batch, 422148, does this).
- **Excess production time** = actual duration − minimum batch time.
- **Production efficiency (%)** = total standard production time ÷ total actual production time × 100, calculated on pooled totals. Batch-level efficiency (minimum ÷ actual) is used only as an input to statistical tests.
- **Downtime minutes are not added to actual duration**, because elapsed time already includes them.

### Data preparation decisions

- A **blank downtime cell is treated as zero** (no downtime recorded for that factor). This is supported by the data: recorded downtime equals excess time in all 38 batches, and the three batches with no recorded downtime ran exactly at their minimum time.
- Because downtime equals excess time exactly, recorded downtime cannot be validated independently of elapsed time.
- Emergency stop (factor 1) has no recorded downtime in any batch.

### Statistical methods

- **Kruskal-Wallis** (primary test for group comparisons; groups are small and unequal) with epsilon-squared effect size, and a **one-way ANOVA** as a cross-check.
- **Shapiro-Wilk** and **Levene** tests for assumptions.
- **Mann-Whitney U** with rank-biserial effect size for 600 ml versus 2 L.
- **Permutation chi-square tests** (10,000 shuffles, seed 42) where the contingency tables are too sparse for the asymptotic chi-square approximation.
- **Holm adjustment** across the family of group-comparison tests, and a **power analysis** with statsmodels.
- Significance level α = 0.05.

---

## How to run

Requires Python 3.10 or later.

```bash
git clone <repository-url>
cd <repository-folder>

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install pandas numpy scipy statsmodels plotly matplotlib seaborn openpyxl jupyterlab

jupyter lab Week8_DS_Manufacturing_Statistical_Analysis.ipynb
```

Run all cells from the top (**Kernel → Restart Kernel and Run All Cells**). The notebook recreates the `cleaned_data/` folder. Plotly charts are interactive when the notebook is run in Jupyter.

The analysis was developed with pandas, NumPy, SciPy, statsmodels and Plotly on Python 3.12.

---

## Limitations

- **Small, short sample:** 38 batches over five production dates; 8 to 11 batches per operator. Statistical power is low.
- **Confounding:** operators ran different product sets (for example, Mac ran no CO-600 and Dee ran no CO-2L), and day and shift are tied to operators.
- **Very small product groups:** one OR-600 batch and four DC-600 batches support no product-level conclusions.
- **Non-independent observations:** consecutive batches share equipment and conditions.
- **Exploratory results:** many tests were run on a small sample, so findings are descriptive evidence for this period, not conclusions about long-term performance.

---

## Recommendations (summary)

1. Reduce machine adjustment time (largest and most frequent factor) with a standard setup checklist and targeted training.
2. Strengthen preventive maintenance to reduce machine failures.
3. Prevent inventory shortages by staging materials before each batch.
4. Standardise batch changeovers and review the batches behind the batch-change minutes before drawing conclusions about any operator.
5. Add pre-run checks for batch coding and calibration.
6. Improve data capture (downtime start and end times, shift, cause notes) and collect several more weeks of balanced assignments before comparing individuals.

---

## Author

**Shammah Ndubuisi** · AnalystLab Africa Experience Lab Internship Programme, Week 8, Data Science track
