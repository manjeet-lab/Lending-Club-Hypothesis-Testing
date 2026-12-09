# Lending Club – Hypothesis Testing Using Python

## Project Overview

This project focuses on applying statistical hypothesis testing techniques to the Lending Club loan dataset to investigate business-related questions.

The objective is to identify statistically significant relationships and differences between loan characteristics, interest rates, and borrower credit profiles using Python.

Instead of relying only on descriptive statistics, this project uses statistical tests to evaluate business claims and convert the results into meaningful insights.

## Objectives

- Understand and explore the Lending Club dataset.
- Formulate null and alternative hypotheses for business questions.
- Select appropriate statistical tests based on variable types and business claims.
- Perform hypothesis testing using Python.
- Interpret test statistics and p-values.
- Draw data-driven conclusions from statistical results.

## Dataset Overview

The Lending Club dataset contains information about loan applications, borrower profiles, loan amounts, interest rates, and other loan-related attributes.

**Key columns used in the analysis:**

| Column | Description |
|---|---|
| `Amount.Requested` | Loan amount requested by the borrower |
| `Amount.Funded.By.Investors` | Amount funded by investors |
| `Interest.Rate` | Interest rate charged on the loan |
| `Loan.Length` | Duration of the loan |
| `Loan.Purpose` | Purpose of the loan |
| `FICO.Range` | Borrower's FICO credit score |
| `Home.Ownership` | Borrower's home ownership status |

**Dataset Information:**
- Original dataset: Lending Club loan data
- Cleaned dataset: 2,373 records
- Analysis tool: Python
- Environment: Jupyter Notebook

*Note: The original dataset source and download link should be added here.*

## Business Problems & Statistical Analysis

### 1. Loan Amount vs Interest Rate

**Business Question:**

Does the interest rate decrease for higher loan amounts?

**Hypotheses:**

- H₀: There is no negative linear relationship between loan amount and interest rate.
- H₁: Higher loan amounts are associated with lower interest rates.

**Statistical Test:** Pearson Correlation

**Results:**

| Metric | Result |
|---|---:|
| Pearson Correlation (r) | 0.3178 |
| P-value | 7.73 × 10⁻⁵⁷ |

**Insight:**

A weak positive linear relationship was observed between the requested loan amount and interest rate.

**Conclusion:**

The results do not support the business claim that higher loan amounts are associated with lower interest rates. Instead, the observed relationship is positive.

---

### 2. Loan Length vs Interest Rate

**Business Question:**

Does loan length affect the average interest rate?

**Hypotheses:**

- H₀: The average interest rates for 36-month and 60-month loans are equal.
- H₁: The average interest rates for 36-month and 60-month loans are different.

**Statistical Test:** Independent Two-Sample Welch's T-Test

**Results:**

| Loan Length | Average Interest Rate | Sample Size |
|---|---:|---:|
| 36 Months | 12.20% | 1,882 |
| 60 Months | 16.34% | 491 |

**Insight:**

60-month loans have a higher average interest rate than 36-month loans, with a difference of approximately 4.15 percentage points.

**Conclusion:**

There is sufficient statistical evidence that average interest rates differ between 36-month and 60-month loans.

---

### 3. Loan Purpose vs Interest Rate

**Business Question:**

Does the average interest rate vary across different loan purposes?

**Hypotheses:**

- H₀: All loan purposes have equal average interest rates.
- H₁: At least one loan purpose has a different average interest rate.

**Statistical Test:** One-Way ANOVA

**Results:**

Average interest rates across loan purposes:

| Loan Purpose | Average Interest Rate |
|---|---:|
| Renewable Energy | 9.88% |
| Major Purchase | 10.75% |
| Educational | 11.19% |
| Car | 11.58% |
| Medical | 11.71% |
| Home Improvement | 11.74% |
| Wedding | 12.07% |
| Moving | 12.83% |
| Vacation | 12.89% |
| Credit Card | 12.99% |
| Small Business | 13.26% |
| Other | 13.32% |
| House | 13.46% |
| Debt Consolidation | 13.49% |

**Insight:**

Average interest rates differ across loan purposes, ranging from 9.88% for Renewable Energy to 13.49% for Debt Consolidation.

**Conclusion:**

There is sufficient statistical evidence that average interest rates differ across loan purposes.

*Note: The Renewable Energy category contains only four observations, so its average should be interpreted cautiously.*

---

### 4. FICO Score vs Home Ownership

**Business Question:**

Do people who own a home have higher average FICO scores than people who rent?

**Data Grouping:**

- Homeowners: Own + Mortgage
- Renters: Rent
- Other: Excluded from this comparison

**Hypotheses:**

- H₀: Homeowners do not have a higher average FICO score than renters.
- H₁: Homeowners have a higher average FICO score than renters.

**Statistical Test:** Independent Two-Sample Welch's T-Test (One-Tailed)

**Results:**

| Group | Average FICO Score | Sample Size |
|---|---:|---:|
| Homeowners | 709.87 | 1,258 |
| Renters | 700.93 | 1,110 |

**Insight:**

Homeowners have a higher average FICO score than renters, with a difference of approximately 8.94 points.

**Conclusion:**

There is sufficient statistical evidence that homeowners have higher average FICO scores than renters.

---

## Statistical Tests Used

The following statistical methods were applied during the analysis:

| Statistical Test | Purpose |
|---|---|
| Pearson Correlation | Measures the direction and strength of a linear relationship between numerical variables. |
| Independent Two-Sample T-Test | Compares the average values of two independent groups. |
| Welch's T-Test | Compares two independent group means without assuming equal population variances. |
| One-Way ANOVA | Compares average values across three or more independent groups. |
| One-Tailed T-Test | Tests a directional hypothesis when the claim specifies greater or lower. |

## Tools & Technologies

- **Python** – Statistical analysis and data manipulation.
- **Pandas** – Data loading, cleaning, and grouping.
- **NumPy** – Numerical calculations.
- **SciPy** – Statistical hypothesis testing.
- **Matplotlib** – Data visualisation.
- **Seaborn** – Statistical visualisation.
- **Jupyter Notebook** – Interactive analysis environment.

## Hypothesis Testing Approach

Each business problem follows a structured statistical workflow:

1. Define the business question.
2. Formulate the null hypothesis (H₀) and alternative hypothesis (H₁).
3. Identify the variable types and select an appropriate statistical test.
4. Set the significance level (α = 0.05).
5. Calculate the test statistic and p-value.
6. Compare the p-value with the significance level.
7. Interpret the results and derive a business conclusion.

**Decision Rule:**

- If p-value < 0.05: Reject H₀.
- If p-value ≥ 0.05: Fail to Reject H₀.

## Key Findings

- Loan amount and interest rate show a weak positive linear relationship, rather than the negative relationship suggested by the business claim.
- 60-month loans have a higher average interest rate than 36-month loans.
- Average interest rates differ across loan purposes.
- Homeowners have a higher average FICO score than renters in the analysed sample.

## Limitations

- Statistical significance does not necessarily indicate practical significance.
- Correlation does not imply causation.
- One-Way ANOVA identifies whether at least one group mean differs, but does not identify every differing pair. Post-hoc testing is needed for that.
- Some loan-purpose categories have small sample sizes.
- Results depend on the dataset, its cleaning process, and the assumptions of the selected statistical tests.
- The analysis identifies associations and differences; it does not establish causal relationships.

## Repository Structure

```text
Lending-Club-Hypothesis-Testing/
│
├── notebooks/
│   └── Lending_Club_Data_Cleaning_and_Preprocessing.ipynb
│   └── Lending_Club_Hypothesis_Testing.ipynb
│
├── datasets/
│   └── LoansData_raw
│   └── data_cleaned   
│   └── df_cleaned
│
├── README.md
│
└── requirements.txt
```

## How to Run This Project

**1. Clone the repository**

```bash
git clone https://github.com/manjeet-lab/Lending-Club-Hypothesis-Testing.git
```

**2. Navigate to the project folder**

```bash
cd lending-club-hypothesis-testing
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Download the dataset**

Download the Lending Club dataset from the source mentioned in the dataset section and place the required CSV files in the appropriate data directory.

**5. Open Jupyter Notebook**

```bash
jupyter notebook
```

Open the notebook inside the `notebooks` folder and execute the cells in order.

## Conclusion

This project demonstrates how statistical hypothesis testing can be used to investigate business questions, evaluate claims, identify relationships between variables, and support data-driven decision-making.

It also highlights the importance of selecting the correct statistical test and interpreting results beyond simply looking at p-values.

---

**Author:** Manjeet Gupta

**Domain:** Data Analytics

**Project Type:** Statistical Analysis | Hypothesis Testing

**Tools:** Python | Pandas | NumPy | SciPy | Matplotlib | Seaborn
