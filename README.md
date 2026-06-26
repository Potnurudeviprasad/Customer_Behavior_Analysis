# Customer_Behavior_Analysis
Customer shopping behavior analysis using Python, MySQL, and Power BI with interactive visualizations and business insights.
# Customer Shopping Behavior Analysis

## Overview

This project is an end-to-end data analytics solution that analyzes customer shopping behavior to uncover meaningful business insights. The workflow includes data cleaning and exploratory data analysis (EDA) using Python, SQL-based analysis, interactive dashboard creation in Power BI, and documentation through a report and presentation.

The objective is to demonstrate the complete data analytics lifecycle, from raw data to actionable insights.

---

## Dataset

The project uses a customer shopping behavior dataset containing information such as:

* Customer demographics
* Product categories
* Purchase amount
* Review ratings
* Previous purchases
* Discount usage
* Subscription status
* Payment methods
* Purchase frequency
* Seasonal trends

---

## Tools & Technologies

* **Python**

  * Pandas
  * NumPy
  * Matplotlib
* **Jupyter Notebook**
* **MySQL** (or PostgreSQL / SQL Server)
* **Power BI**
* **Gamma** (Presentation)
* **Git & GitHub**

---

## Project Workflow

### 1. Data Loading

* Imported the dataset into Python using Pandas.
* Inspected data structure and identified missing values.

### 2. Exploratory Data Analysis (EDA)

* Analyzed data distributions.
* Explored customer demographics and purchasing patterns.
* Identified relationships between key variables.

### 3. Data Cleaning & Feature Engineering

* Handled missing values.
* Removed unnecessary columns.
* Created new features such as:

  * Age Group
  * Purchase Frequency (Days)
* Corrected data types and prepared the dataset for analysis.

### 4. SQL Analysis

Imported the cleaned dataset into MySQL and answered business questions using SQL, including:

* Top-selling products
* Revenue by category
* Customer segmentation
* Average review ratings
* Discount analysis
* Subscription behavior
* Age group revenue contribution
* Purchase trends

### 5. Power BI Dashboard

Built an interactive dashboard featuring:

* Total Revenue
* Total Customers
* Average Purchase Amount
* Average Review Rating
* Revenue by Category
* Revenue by Age Group
* Gender-wise Analysis
* Top Products
* Subscription Analysis
* Interactive Filters (Slicers)

### 6. Business Report

Created a report summarizing key findings, insights, and recommendations.

### 7. Presentation

Prepared a professional presentation using Gamma to communicate the project's objectives, methodology, dashboard, and business insights.

---

## Dashboard Highlights

The dashboard provides an interactive view of customer shopping behavior through:

* KPI Cards
* Revenue Analysis
* Product Performance
* Customer Demographics
* Purchase Patterns
* Subscription Insights
* Dynamic Filtering

---

## Key Results

Some of the insights generated include:

* Identified the highest revenue-generating product categories.
* Analyzed customer purchasing behavior across different age groups.
* Evaluated the impact of discounts on purchasing patterns.
* Identified top-performing products based on sales and customer ratings.
* Segmented customers based on previous purchase history.
* Compared subscription behavior across different customer segments.

---

## Project Structure

```
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   ├── shopping_trends.csv
│   └── customer_data_cleaned.csv
│
├── notebooks/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── sql/
│   └── SQL_Queries.sql
│
├── dashboard/
│   ├── Customer_Shopping_Behavior.pbix
│   └── dashboard_screenshot.png
│
├── report/
│   └── Project_Report.pdf
│
├── presentation/
│   └── Project_Presentation.pdf
│
├── README.md
└── requirements.txt
```

---

## How to Run

1. Clone this repository.

```
git clone https://github.com/your-username/Customer-Shopping-Behavior-Analysis.git
```

2. Install the required Python libraries.

```
pip install -r requirements.txt
```

3. Open the Jupyter Notebook and execute all cells.

4. Load the cleaned dataset into MySQL.

5. Execute the SQL queries provided in the `sql` folder.

6. Open the Power BI (`.pbix`) file to explore the interactive dashboard.

---

## Future Improvements

* Add predictive analytics for customer purchase forecasting.
* Build a recommendation system.
* Publish the dashboard using Power BI Service.
* Automate the ETL pipeline using scheduled workflows.

---

## Author

**Potnuru Devi Prasad**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

Feel free to connect and provide feedback on this project.
