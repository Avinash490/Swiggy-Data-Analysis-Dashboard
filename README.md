# Swiggy-Data-Analysis-Dashboard

# 🍔 Swiggy Sales & Business Performance Analysis

### Interactive Data Analytics Dashboard Using Microsoft Excel

\<p align="center">   \<img src="images/Swiggy_Dashboard.png" alt="Swiggy Sales Analysis Dashboard" width="100%"> \</p>

\<p align="center">   \<b>Data Analytics | Microsoft Excel | Business Intelligence | Data Visualization\</b> \</p>

---

## 📌 1. Project Overview

This project focuses on analyzing Swiggy food delivery data to understand sales performance, restaurant distribution, customer ratings, food preferences, and geographical trends.

The primary objective is to transform raw food delivery data into meaningful business insights using Microsoft Excel.

An interactive dashboard was developed to monitor important business KPIs, analyze sales trends, compare food categories, and identify high-performing cities and states.

The dashboard allows users to explore the data through interactive filters such as Month, Restaurant Name, and Category.

**Project Type:** Exploratory Data Analysis (EDA) & Business Performance Analysis

**Domain:** Food Delivery / E-commerce

**Tool Used:** Microsoft Excel

**Dataset Size:** 197,430 Records

**Dataset Columns:** 14

**Analysis Period:** January 2025 – August 2025

---

## 🎯 2. Business Problem Statement

Food delivery businesses generate large amounts of operational and transactional data.

However, raw data alone cannot provide a clear understanding of business performance.

Business stakeholders need to understand:

- Which cities and states generate the highest sales?
- Which food category contributes more to overall revenue?
- How does sales performance change month by month?
- Which days of the week generate higher sales?
- What is the average customer rating?
- Which restaurants and categories contribute to business performance?
- How does performance vary across different reporting periods?

**Business Objective:**

Develop an interactive Excel dashboard that converts raw Swiggy data into actionable business insights and helps stakeholders monitor overall business performance.

---

## 📂 3. Dataset Description

The dataset contains 197,430 records and 14 columns.

It includes information about geographical locations, order dates, restaurant names, food categories, dish names, food types, prices, ratings, and rating counts.

### Dataset Information

| Attribute     | Details         |
| ------------- | --------------- |
| Total Records | 197,430         |
| Total Columns | 14              |
| Start Date    | 01 January 2025 |
| End Date      | 31 August 2025  |
| States        | 28              |
| Cities        | 28              |
| Restaurants   | 993             |
| Food Types    | Veg & Non-Veg   |
| Data Format   | Excel           |

### Data Dictionary

| Column Name     | Description                          |
| --------------- | ------------------------------------ |
| State           | State associated with the restaurant |
| City            | City associated with the restaurant  |
| Order Date      | Date of the order record             |
| Day             | Day of the week                      |
| Quarter         | Reporting quarter/category           |
| Week            | Week number                          |
| Restaurant Name | Name of the restaurant               |
| Location        | Restaurant location or area          |
| Category        | Food or menu category                |
| Dish Name       | Name of the food item                |
| Food Type       | Veg or Non-Veg                       |
| Price (INR)     | Price recorded in Indian Rupees      |
| Rating          | Restaurant/dish rating               |
| Rating Count    | Number of ratings recorded           |

---

## 🛠️ 4. Tools & Technologies Used

**Microsoft Excel**

- Data Inspection and Exploration
- Data Cleaning and Preparation
- Excel Formulas and Functions
- Pivot Tables
- Pivot Charts
- KPI Calculations
- Slicers and Interactive Filters
- Dashboard Design
- Data Visualization

---

## 🔍 5. Project Workflow

The project follows a structured data analytics workflow.

### Step 1: Business Understanding

Identified the business problem, objectives, and important questions that could be answered using the dataset.

### Step 2: Data Acquisition

Loaded the Swiggy dataset into Microsoft Excel for further exploration and analysis.

### Step 3: Data Understanding

Explored the dataset to understand:

- Number of records and columns
- Data types and formats
- Geographical information
- Date-related information
- Restaurant and food categories
- Price and rating distributions

### Step 4: Data Quality Assessment

Inspected the dataset for:

- Missing values
- Duplicate records
- Incorrect data types
- Inconsistent text values
- Invalid prices and ratings
- Formatting inconsistencies

### Step 5: Data Preparation

Prepared the dataset for analysis by checking the consistency of categorical fields, date values, numerical fields, and reporting dimensions.

### Step 6: Data Analysis

Used Pivot Tables, aggregations, and Excel calculations to analyze sales performance across different dimensions.

### Step 7: Dashboard Development

Designed an interactive dashboard containing KPIs, trend charts, category analysis, geographical analysis, and performance comparisons.

### Step 8: Business Insights

Interpreted the analytical results to identify important trends and potential business opportunities.

---

## 📊 6. Key Performance Indicators (KPIs)

The dashboard includes five major performance indicators.

| KPI                    |         Result |
| ---------------------- | -------------: |
| Total Sales            | ₹53.01 Million |
| Average Rating         |           4.34 |
| Average Order Value    |        ₹268.51 |
| Total Rating Count     |   5.59 Million |
| Total Records / Orders |        197.43K |

### KPI Calculations

**1. Total Sales**

Sum of all values in the Price (INR) column.

**2. Average Rating**

Average of all recorded ratings.

**3. Average Order Value (AOV)**

Total Sales ÷ Total Records

**4. Total Rating Count**

Sum of all values in the Rating Count column.

**5. Total Records / Orders**

Count of dish records represented in the dataset.

*Note: The workbook uses dish record count as its order-count KPI. The dataset does not contain a separate Order ID column to independently verify unique transactions.*

---

## 📈 7. Dashboard Analysis

The dashboard contains the following analytical sections.

### 7.1 Monthly Sales Trend

Analyzed monthly sales performance from January to August 2025.

Purpose:

- Understand monthly sales fluctuations.
- Identify high-performing months.
- Monitor changes in sales performance over time.

### 7.2 Daily Sales Trend

Compared sales performance across all seven days of the week.

Purpose:

- Identify high-performing weekdays.
- Understand weekly sales patterns.
- Support operational and promotional planning.

### 7.3 Food Type Analysis

Compared sales contributions from Vegetarian and Non-Vegetarian food categories.

| Food Type |          Sales |
| --------- | -------------: |
| Veg       | ₹35.17 Million |
| Non-Veg   | ₹17.84 Million |

Purpose:

- Understand food preferences based on sales contribution.
- Compare category-level performance.
- Support menu and promotional decisions.

### 7.4 State-wise Sales Analysis

Analyzed sales distribution across Indian states using a geographical map.

Purpose:

- Identify high-performing geographical markets.
- Understand regional sales distribution.
- Discover opportunities for regional expansion.

### 7.5 Top 5 Cities Analysis

Identified the five leading cities based on total sales.

| City      | Sales (Approx.) |
| --------- | --------------: |
| Bengaluru |   ₹5.46 Million |
| Lucknow   |   ₹3.12 Million |
| Hyderabad |   ₹3.02 Million |
| Mumbai    |   ₹3.02 Million |
| New Delhi |   ₹2.83 Million |

Purpose:

- Identify important sales-generating cities.
- Compare city-level business performance.
- Support location-based business decisions.

### 7.6 Quarter-wise Performance

Analyzed reporting-period performance using sales, average ratings, and record counts.

Purpose:

- Compare performance across reporting periods.
- Monitor sales and rating consistency.
- Understand variations in business performance.

### 7.7 Weekly Sales Trend

Analyzed sales performance across the available week numbers.

Purpose:

- Identify weekly sales fluctuations.
- Monitor changes in performance.
- Understand sales patterns over time.

---

## 💡 8. Key Business Insights

Based on the dataset and dashboard calculations:

**1. Strong Overall Sales Performance**

The dataset records approximately ₹53.01 million in total sales, providing a broad view of business performance during the analysis period.

**2. Vegetarian Food Leads Sales**

Vegetarian food contributes approximately 66.35% of total sales, while Non-Vegetarian food contributes approximately 33.65%.

**3. Bengaluru Is the Leading City**

Bengaluru generates approximately ₹5.46 million in sales, making it the highest-performing city in the analyzed dataset.

**4. Karnataka Leads State-wise Sales**

Karnataka contributes approximately ₹5.46 million in sales, making it the leading state in this dataset.

**5. Positive Average Rating**

The overall average rating is approximately 4.34, indicating a strong average rating across the recorded entries.

**6. Saturday Has the Highest Daily Sales**

Saturday records approximately ₹7.78 million in sales, the highest among the seven days.

---

## 🎯 9. Business Recommendations

Based on the observed trends, the following recommendations can be considered:

1. **Focus on High-Performing Markets:** Strengthen business operations and marketing strategies in Bengaluru and other high-performing cities.

2. **Optimize Vegetarian Food Offerings:** Since vegetarian products contribute a larger share of sales, businesses can evaluate opportunities to expand popular vegetarian menu options.

3. **Analyze Weekend Demand:** Investigate Saturday sales patterns to plan restaurant capacity, delivery operations, and promotional campaigns.

4. **Improve Regional Strategies:** Compare state-level performance to identify regions where additional marketing or restaurant partnerships may be beneficial.

5. **Monitor Customer Ratings:** Track rating trends and investigate restaurants or food categories with comparatively lower ratings.

6. **Use Regular Performance Monitoring:** Update the dashboard periodically to monitor changes in sales, ratings, and category performance.

---

## 📊 10. Interactive Dashboard Features

The Excel dashboard provides:

- KPI Cards for overall performance monitoring.
- Monthly Sales Trend.
- Daily Sales Trend.
- Food Type Distribution.
- State-wise Sales Map.
- Top 5 Cities Comparison.
- Quarter-wise Performance Table.
- Weekly Sales Trend.
- Month Filter.
- Restaurant Name Filter.
- Category Filter.

These features make the dashboard useful for exploring business performance from multiple perspectives.

---

## 📁 11. Project Structure

```text
Swiggy-Data-Analysis/
│
├── README.md
│
├── images/
│   └── Swiggy_Dashboard.png
│
├── data/
│   └── Swiggy_Raw_Data_Excel.xlsx
│
└── Dashboard/
    └── Swiggy_Analysis_Dashboard.xlsx
```

*Adjust the folder and file names according to your actual GitHub repository.*

---

## 🚀 12. How to Explore This Project

1. Clone or download this GitHub repository.
2. Open the Excel workbook.
3. Navigate to the Dashboard worksheet.
4. Explore the KPI cards and visualizations.
5. Use the available slicers to filter the analysis by month, restaurant, and category.
6. Review the supporting analysis worksheets for additional details.

**Recommended Software:** Microsoft Excel 2016 or later. Some dashboard features may depend on Excel version and compatibility.

---

## 📚 13. Skills Demonstrated

Through this project, I demonstrated practical knowledge of:

- Business Understanding
- Data Exploration
- Data Quality Assessment
- Data Preparation
- Exploratory Data Analysis (EDA)
- Excel Pivot Tables
- Data Aggregation
- KPI Development
- Data Visualization
- Interactive Dashboard Development
- Business Insights
- Analytical Thinking

---

## 👨‍💻 14. About the Author

**Avinash Pratap Singh**

Aspiring Data Analyst | Business Analyst

I am passionate about transforming raw data into meaningful business insights.

My technical learning journey includes:

- Microsoft Excel
- SQL / PostgreSQL
- Python
- Power BI
- Data Visualization
- Business Intelligence

I enjoy solving real-world business problems through data analysis, visualization, and structured problem-solving.

### Connect With Me

- LinkedIn:[LinkedIn](https://www.linkedin.com/in/avinash-pratap-singh-/)
- GitHub: [Avinash490](https://github.com/Avinash490)

---

## ⭐ Support

If you find this project useful or interesting, please consider giving this repository a ⭐ Star.

Your feedback and suggestions are always welcome!

**Thank you for visiting my project!**
