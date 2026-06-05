# 📈 Salary Analysis (ANOVA) & College Admissions Dimensionality Reduction (PCA)
### Python · SciPy · Statsmodels · Scikit-learn · ANOVA · Principal Component Analysis
*PG Program in Data Science & Business Analytics — McCombs School of Business, UT Austin*

---

## 📌 Project Overview

This project applies two advanced statistical techniques to two independent business problems:

| Case Study | Business Problem | Technique |
|---|---|---|
| **Salary Analysis** | Does salary depend on education level and/or occupation type? | One-Way & Two-Way ANOVA |
| **College Admissions** | Can we reduce 18+ college features into a smaller set of meaningful components? | EDA + PCA |

---

## 📂 Datasets

| File | Description |
|---|---|
| `SalaryData.csv` | Salaries of 40 individuals across 3 education levels (High School, Bachelor, Doctorate) and 4 occupation types (Administrative, Sales, Professional, Executive) |
| `Education+-+Post+12th+Standard.csv` | Multi-feature dataset of US colleges — admissions rates, tuition, faculty ratios, graduation rates, and more |
| `Data Dictionary.xlsx` | Field definitions for the college admissions dataset |

---

## 🛠️ Tools & Techniques

- **Python** (Pandas, NumPy, SciPy, Statsmodels, Scikit-learn, Matplotlib, Seaborn)
- One-Way ANOVA: test whether group means differ significantly
- Two-Way ANOVA: test main effects and interaction effect of two categorical variables
- Exploratory Data Analysis: univariate and multivariate analysis, correlation matrix
- StandardScaler: feature scaling before PCA
- PCA: dimensionality reduction, scree plot, variance explained, feature loadings

---

## 🔍 Case Study 1 — Salary Analysis using ANOVA

**Business Question:** Is there a statistically significant difference in salary across education levels? Across occupation types? Is there an interaction effect between the two?

### Hypotheses

**One-Way ANOVA — Education**
- H₀: Mean salary is equal across all education levels (μ_HS = μ_Bach = μ_Doc)
- H₁: At least one education group has a significantly different mean salary

**One-Way ANOVA — Occupation**
- H₀: Mean salary is equal across all occupation types
- H₁: At least one occupation type has a significantly different mean salary

**Two-Way ANOVA — Education × Occupation**
- Tests both main effects and the interaction term simultaneously

### Key Findings

| Test | F-Statistic | p-value | Decision |
|---|---|---|---|
| One-Way ANOVA — Education | Update after running script | Update after running script | Update after running script |
| One-Way ANOVA — Occupation | Update after running script | Update after running script | Update after running script |
| Interaction Effect (Education × Occupation) | Update after running script | Update after running script | Update after running script |

> Run `python generate_charts_anova_pca.py` — it prints exact F-statistics and p-values to your terminal. Update this table with those numbers.

**Business Implication:** ANOVA allows organisations to make data-backed decisions about compensation structure — whether to differentiate pay by education, role type, or both. If the interaction effect is significant, it means the salary premium for education varies by occupation, which has direct implications for pay equity and HR policy.

### Visualisations

**Mean Salary by Education Level**
![Salary by Education](01_salary_by_education.png)

**Mean Salary by Occupation Type**
![Salary by Occupation](02_salary_by_occupation.png)

**Salary Distribution by Education (Box Plots)**
![Salary Boxplot](03_salary_boxplot_education.png)

**Salary Interaction: Education × Occupation (Heatmap)**
![Interaction Heatmap](04_salary_interaction_heatmap.png)

---

## 🔍 Case Study 2 — Principal Component Analysis on College Admissions Data

**Business Question:** With 18+ features describing US colleges, can we identify a smaller number of underlying dimensions that capture most of the variation? Which features drive each component?

### Analytical Steps

1. **EDA** — Univariate distributions + multivariate correlation matrix to understand feature relationships
2. **Scaling** — StandardScaler applied (PCA is sensitive to scale; features with larger ranges would otherwise dominate)
3. **Covariance vs Correlation matrix** — Comparison to justify scaling decision
4. **PCA** — Fit on scaled data; scree plot to identify optimal number of components
5. **Loadings analysis** — Identify which original features load most heavily on each principal component
6. **Interpretation** — Name and describe each retained component in business terms

### Key Findings

| Metric | Value |
|---|---|
| Total original features | Update after running script |
| Components to explain 80% variance | Update after running script |
| Variance explained by PC1 | Update after running script |
| Variance explained by PC2 | Update after running script |
| Cumulative variance (PC1 + PC2) | Update after running script |

> Run `python generate_charts_anova_pca.py` — it prints the full PCA summary to your terminal. Update this table with those numbers.

**Business Implication:** PCA allows admissions analysts, rankings bodies, and policy makers to work with a compressed, interpretable view of institutional quality — instead of tracking 18 metrics separately, a handful of components capture what actually differentiates colleges. This is the foundation for clustering, ranking, and benchmarking models.

### Visualisations

**Correlation Matrix — Pre-PCA Multivariate EDA**
![Correlation Heatmap](05_correlation_heatmap.png)

**Scree Plot — Variance Explained by Each Component**
![Scree Plot](06_pca_scree_plot.png)

**PC1 vs PC2 — College Scatter**
![PCA Scatter](07_pca_scatter.png)

**Feature Loadings — PC1 and PC2**
![PCA Loadings](08_pca_loadings.png)

---

## 📁 Repository Structure

```
📦 Salary-ANOVA-College-PCA/
 ┣ 📓 Advanced Stats - Mohammed Sultan.ipynb   — Full analysis notebook
 ┣ 📄 Advance Stats - Mohammed Sultan.pdf      — Written report with findings
 ┣ 📄 SalaryData.csv                           — Dataset 1 (ANOVA)
 ┣ 📄 Education+-+Post+12th+Standard.csv       — Dataset 2 (PCA)
 ┣ 📄 Data Dictionary.xlsx                     — Field definitions for Dataset 2
 ┣ 🐍 generate_charts_anova_pca.py             — Script to regenerate all charts
 ┣ 📁 images/                                  — Chart PNGs for this README
 ┗ 📄 README.md
```

---

## ▶️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/Mdsltn/Salary-Analysis-using-ANOVA-and-Principal-Component-Analysis-on-College-Admissions-Data.git
cd Salary-Analysis-using-ANOVA-and-Principal-Component-Analysis-on-College-Admissions-Data

# 2. Install dependencies
pip install pandas matplotlib seaborn numpy scipy scikit-learn statsmodels

# 3. Open the notebook
jupyter notebook "Advanced Stats - Mohammed Sultan.ipynb"

# 4. Or regenerate charts + print ANOVA and PCA results
python generate_charts_anova_pca.py
```

---

## 💡 Business Takeaways

- **For HR and compensation teams:** ANOVA provides a statistically rigorous framework for evaluating whether pay differences across education or role type are real or due to chance — directly applicable to pay equity audits and compensation benchmarking.
- **For admissions and institutional research:** PCA cuts through the noise of dozens of correlated college metrics to surface the 3-5 underlying dimensions (e.g., academic selectivity, financial resources, student outcomes) that actually explain institutional variation — a foundation for clustering and ranking models.
- **For analysts generally:** This project demonstrates the full journey from raw multi-dimensional data → EDA → dimensionality reduction → interpretation → business recommendation — the core loop of any real analytics engagement.

---

## 👤 Author

**Mohammed Sultan**
Data Analyst | 11+ years Enterprise SaaS | Bengaluru, India
[LinkedIn](https://linkedin.com/in/mdsltn) · [GitHub](https://github.com/Mdsltn)

*Part of a data analytics portfolio built during the PG Program in Data Science & Business Analytics (McCombs School of Business, UT Austin)*
