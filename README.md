# Walmart Sales

# Walmart Data Analysis & Visualization
This task explores weekly retail sales trends and customer behavior using a dataset containing store information, sales numbers, economic indicators, and weather conditions.
The analysis helps understand patterns, seasonality, and factors that influence sales.

# | Column Name      | Description                            |
| ---------------- | -------------------------------------- |
| **store**        | Store ID number                        |
| **date**         | Weekly date                            |
| **weekly_sales** | Total weekly sales per store           |
| **holiday_flag** | 1 = Holiday week, 0 = Non-holiday week |
| **temperature**  | Temperature of the region              |
| **fuel_price**   | Fuel price in that area                |
| **cpi**          | Consumer Price Index                   |
| **unemployment** | Unemployment rate                      |

# Tools & Libraries Used

Python

Pandas → Data handling

Matplotlib → Charts

Seaborn → Advanced data visualization

Plotly Express → Interactive visualizations

# 1. Data Loading & Cleaning

Steps performed:

✔ Load dataset using pd.read_xlsx()
✔ Convert date column to datetime format
✔ Check data types, null values, and structure
✔ Rename columns if needed
✔ Prepare data for analysis

# Key Insights 

Stores with consistent higher weekly sales

Sales peak during holiday weeks

Temperature and fuel price show moderate correlation with sales

Unemployment negatively impacts weekly sales

# What I Learned

How to load, clean, and analyze retail sales data

How to use groupby() with aggregations (sum, mean)

How to create visualizations with Matplotlib, Seaborn, and Plotly

How to analyze trends, seasonality, and customer behavior

How to explore correlations between economic factors and sales

# Task Structure

├── data/
│   └── your_file.csv
├── visualizations/
│   ├── store_sales_bar.png
│   ├── trend_line.png
│   └── heatmap.png
└── analysis.ipynb
└── README.md
