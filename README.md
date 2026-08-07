# Sales & Profitability Analysis — Superstore

End-to-end data analysis project: data cleaning and statistical analysis in Python, and an interactive dashboard built in Power BI.

## Objective

Analyze the sales performance of a retail store to answer: **which factors impact business profitability, and how effective is the discount strategy?**

## Data source

"Sample Superstore" dataset — sales data from a US retail store (2014-2017), obtained from [Kaggle](https://www.kaggle.com/datasets).
Includes order, product, customer, sales, profit, discount, and location information.

## Tools used

- **Python** (Google Colab): `pandas`, `seaborn`, `matplotlib` — data cleaning, transformation, and exploratory analysis
- **Power BI**: data modeling, DAX measures, interactive dashboard

## Process

1. **Data cleaning**: data type conversion, null and duplicate value checks, outlier review.
2. **Transformation / Feature Engineering**: creation of columns such as shipping days, profit margin, order year/month, and high-discount categorization.
3. **Exploratory analysis**: descriptive statistics by category and region, correlation analysis, identification of most and least profitable products.
4. **Power BI dashboard**: 4-page interactive report (Home, General Dashboard, Profitability Dashboard, Details) with custom DAX measures.

## Key insights

- **Total sales of $2.30M** with a **total profit of $286.4K**, resulting in an overall profit margin of **~12%**.
- There is a **negative correlation (-0.22) between discount and profit**: the higher the discount applied, the lower the profitability of the sale.
- Sales with **high discounts (≥20%) account for $1.13M** (nearly 50% of total sales), but generate a **net loss of -$45K** — meaning the aggressive discount strategy is **destroying value** rather than creating it.
- Specific products show consistent losses, identified in the Top 5 least profitable products, and should be reviewed in terms of their discount or pricing policy.

## Dashboard preview
![Home](Images/Home.png)
![General Dashboard](Images/General_Dashboard.png)
![Profitability Dashboard](Images/Profitability_Dashboard.png)
![Details](Images/Details.png)

## Repository structure

```
Superstore-Sales-Analysis/
├── README.md
├── Dashboard Superstore.pbix
├── Proyecto_Superstore.ipynb
├── Sample_ Superstore.xlsx
└── Images/
    └── (dashboard screenshots)
```

## How to reproduce it

1. Clone this repository
2. Open `Proyecto_Superstore.ipynb` in Google Colab
3. Upload the data file (`Sample_ Superstore.xlsx`) when the notebook prompts for it
4. Run all cells in order (Runtime → Run All)
5. Open `Dashboard Superstore.pbix` in Power BI Desktop to explore the interactive dashboard


## Author

[Diego Enrique Cortés Durón] — [www.linkedin.com/in/diego-enrique-cortés-durón-216605237]

