# VirtualWorks Internship – Task 3: A/B Testing Analysis

## 📌 Project Overview

This project focuses on performing an **A/B Testing Analysis** to evaluate the performance of two landing page versions and determine whether the new design improves user conversion rates.

The analysis uses statistical methods and Python to compare the control and treatment groups and provide data-driven business recommendations.

## 🎯 Objectives

- Analyze control and treatment groups.
- Calculate conversion rates for both groups.
- Measure the improvement in conversion rate.
- Perform hypothesis testing to determine statistical significance.
- Interpret results and provide business recommendations.

## 🛠️ Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statistical Hypothesis Testing

## 📊 Dataset Analysis

The original dataset contains **120,995 records**.

After data cleaning and preprocessing, 118,636 records were retained for the final analysis.

## 📈 Key Results

| Metric | Result |
|---|---:|
| Control Conversion Rate | 11.9676% |
| Treatment Conversion Rate | 12.5575% |
| Conversion Rate Improvement | 0.5899 percentage points |
| P-value | 0.001954 |
| 95% Confidence Interval | 0.2166 to 0.9632 pp |

## 🔬 Statistical Analysis

The following statistical procedures were performed:

1. Data cleaning and preprocessing.
2. Exploratory Data Analysis (EDA).
3. Conversion rate calculation.
4. Null and alternative hypothesis formulation.
5. Statistical significance testing.
6. Confidence interval estimation.
7. Business impact interpretation.

## 💡 Key Insights

- The treatment group achieved a higher conversion rate than the control group.
- The p-value indicates a statistically significant difference.
- The new landing page improved conversions by approximately 0.59 percentage points.
- However, the improvement did not reach the business target of 1 percentage point.

## ✅ Business Recommendation

Although the new landing page demonstrated a statistically significant improvement, it did not meet the minimum business requirement of a 1-percentage-point increase.

Therefore, a full rollout is not recommended under the current business criteria. Further optimization and testing are suggested.

## 📂 Project Structure

```text
VirtualWorks-Task-3/
│
├── ab_test_completed.ipynb
├── manager_results_report.md
├── dataset/
│   └── original_dataset.csv
│
└── README.md
```

*Note: Adjust the dataset filename and folder structure to match your actual repository.*

## 🚀 How to Run

1. Clone this repository:

```bash
git clone <your-repository-url>
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `ab_test_completed.ipynb` and execute the cells.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- A/B testing and experimental analysis.
- Statistical hypothesis testing.
- Data cleaning and exploratory analysis.
- Conversion rate optimization.
- Interpreting statistical results for business decisions.

---

**Project:** VirtualWorks Internship – Task 3

**Domain:** Data Science

**Focus:** A/B Testing and Statistical Analysis

*Thank you for visiting this project!*
