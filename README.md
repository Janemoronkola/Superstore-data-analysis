# Superstore-data-analysis
End-to-end data analysis and machine learning project analysing retail sales, profitability, and key business drivers using Python and Power BI.

#  Superstore Sales & Profit Analysis

## Project Overview

This project analyses retail transaction data to identify key drivers of sales and profitability. The goal is to provide actionable business insights and build predictive models to support decision-making.


## Objectives

* Analyse sales and profit trends across regions, categories, and customer segments
* Identify loss-making products and inefficiencies
* Evaluate the impact of discounting on profitability
* Build predictive models to understand key drivers of profit

## Dataset

* Superstore dataset (10,000+ transactions)
* Includes sales, profit, discount, region, category, and customer segment

## Data Preparation

* Cleaned dataset (handled missing values and formatting)
* Converted date fields and ensured correct data types
* Encoded categorical variables for modelling

## Exploratory Analysis

Key analyses performed:

* Sales and profit by region
* Category and sub-category performance
* Customer segment analysis
* Discount vs profit relationship

## Modelling Approach

### 1. Linear Regression

* Predicted profit using:

  * Sales
  * Quantity
  * Discount
  * Category & Region

* The initial model had low performance

* Improved by adding categorical variables

**Final R² Score:** ~0.30

### 2. Random Forest Model

* Used to identify feature importance
* Provided deeper insight into drivers of profitability

---

## 🔑 Key Insights

* Sales are the strongest driver of profit, but does not guarantee profitability
* Discounting significantly reduces profit** and is a key risk factor
* Product sub-category strongly impacts profitability
* Increasing quantity alone does not improve profit significantly

---

## Business Recommendations

* Reduce excessive discounting to improve margins
* Focus on high-performing product categories
* Review and optimise loss-making sub-categories
* Prioritise profitability over sales volume

---

## Visualisations


---

## 🛠 Tools & Technologies

* Python (Pandas, Scikit-learn, Matplotlib)
* Excel (data cleaning & pivot analysis)
* Power BI (dashboard visualisation)

---

## 🚀 How to Run

1. Clone the repository:

```
git clone https://github.com/yourusername/superstore-data-analysis.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the notebook or scripts:

```
jupyter notebook
```

---

## 📌 Conclusion

This project demonstrates how data analysis and machine learning can be used to uncover insights and improve business performance through data-driven decision-making.

---
