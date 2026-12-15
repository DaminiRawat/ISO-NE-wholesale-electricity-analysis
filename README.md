# ISO New England Wholesale Electricity Cost Analysis

## Project Overview
This project explores hourly wholesale electricity costs and Real-Time Load Obligation (RTLO) in the ISO New England market. Using Python, I cleaned and combined monthly datasets, performed exploratory data analysis, examined relationships between RTLO and total cost, and developed a simple linear regression model.

## Dataset
- Source: ISO New England
- Period: May–October 2026
- Observations: 4,416 hourly records
- Main variables: RTLO and Total Cost

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Linear Regression
- Jupyter Notebook

## Analysis Performed
- Combined and cleaned six monthly CSV files.
- Checked missing values, data types, and duplicate observations.
- Examined descriptive statistics and cost distributions.
- Explored the relationship between RTLO and Total Cost.
- Built and evaluated a simple linear regression model.
- Grouped observations by RTLO quartiles.
- Identified potential cost outliers using the IQR method.

## Key Findings
- RTLO and Total Cost had a moderate positive correlation of approximately 0.56.
- The regression model achieved an in-sample R-squared of approximately 0.31.
- The High RTLO group had the highest average Total Cost.
- The Low RTLO group had the highest potential outlier percentage at 11.68%.

## Limitations
This is an exploratory analysis covering six months of data. The regression model was evaluated on the same observations used to fit it, so its performance should not be interpreted as out-of-sample predictive accuracy. The analysis identifies associations, not causal relationships.

## Project Structure

energy-market-analysis/
├── Notebooks/
│   ├── 01_project_setup.ipynb
│   └── data/
│       └── raw/
└── README.md


## Data Source
ISO New England: https://www.iso-ne.com/isoexpress/web/reports/load-and-demand/-/tree/wholesale-load
