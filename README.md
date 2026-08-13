# Customer-Behaviour-Analysis
End-to-end Customer Behaviour Data Analysis project using Python, Pandas, MySQL, SQL, and Power BI to clean, analyse, and visualize customer purchasing behaviour

Today 7:28 PM
refresh now and schecduled refresh

If you mean Power BI, there are two different options:

Refresh now → manually refresh the dataset/report immediately to get the latest data.

Scheduled refresh → Power BI automatically refreshes the dataset at set times, such as daily or multiple times per day.

In Power BI Service
Go to Workspace → find your Semantic model/Dataset.

Click Refresh now for an immediate refresh.

For automatic refresh, go to Settings → Refresh → Scheduled refresh.

Turn on Configure a refresh schedule.

Select:

Time zone

Frequency

Refresh times

Click Apply.

Important: If your data is in MySQL on your local computer, scheduled refresh usually requires an On-premises Data Gateway so Power BI Service can access the database.

If you're asking specifically about the difference between Refresh Now and Scheduled Refresh in Power BI, I can explain it with an interview-style example.


Today 8:33 PM
5b2292ac-3477-4737-b2b4-cedba69f0395.png
can you generate readme file for my project i got data in excel cleaned it using python pandas and all... and stored in mysql server using mysql workbench and imported into powerbi and created measures and created dashboard
a complete flow of data analysis project details mentioned

Absolutely. I created a complete README.md for your Customer Behaviour Analysis project, covering the full flow:

Excel → Python/Pandas → Data Cleaning → MySQL → SQL Analysis → Power BI → DAX Measures → Dashboard → Business Insights

It also includes your dashboard visualizations, technology stack, project architecture, suggested GitHub folder structure, skills demonstrated, and project outcome.

 



simple description while creating repository

For your GitHub repository description, keep it short and professional:

Recommended:

End-to-end Customer Behaviour Data Analysis project using Python, Pandas, MySQL, SQL, and Power BI to clean, analyze, and visualize customer purchasing behaviour.

Shorter options:
Customer Behaviour Analysis using Python, MySQL, SQL, and Power BI.

End-to-end data analytics project covering data cleaning, SQL analysis, and Power BI dashboarding.

Customer Behaviour Analysis | Python | Pandas | MySQL | SQL | Power BI

Analyzing customer purchasing behaviour using Python, MySQL, and Power BI.

👉 I recommend option 1 if you want a clean GitHub repository description.


Library
/
Customer_Behaviour_Analysis_README.md


Customer Behaviour Data Analysis & Power BI Dashboard
📊 Project Overview
This project is an end-to-end Customer Behaviour Data Analysis project that demonstrates the complete data analytics workflow — from raw Excel data to a business-ready Power BI dashboard.

The project covers:

Excel → Python/Pandas → Data Cleaning & Transformation → MySQL → Power BI → DAX Measures → Interactive Dashboard → Business Insights

The objective is to analyze customer purchasing behaviour, subscription patterns, product categories, payment methods, discounts, purchase frequency, seasons, and customer age groups.

🎯 Business Objective
The main objective of this project is to understand customer behaviour and identify useful business insights from customer transaction data.

Key business questions addressed include:

How many customers are present in the dataset?

What is the average purchase amount?

What is the average customer review rating?

What percentage of customers have a subscription?

Which product categories have the highest average purchase amount?

How does average purchase frequency vary by season?

How does purchase amount vary by payment method and gender?

Is there a relationship between discount application and purchase amount?

How are customers distributed across different age groups?

How can the analysis be presented through an interactive dashboard?

🔄 End-to-End Data Analysis Workflow
1. Data Collection
The initial customer behaviour dataset was available in Excel format.

The raw Excel file was loaded into Python using the Pandas library for analysis and preprocessing.

Tools Used
Microsoft Excel

Python

Pandas

NumPy

2. Data Loading Using Python
The Excel dataset was imported into a Pandas DataFrame.

Example:

import pandas as pd

df = pd.read_excel("customer_behavior.xlsx")

print(df.head())
print(df.info())
print(df.shape)
Initial checks were performed to understand:

Number of rows and columns

Column names

Data types

Missing values

Duplicate records

Unique values

Basic statistics

3. Exploratory Data Analysis
Before cleaning the data, the dataset was explored to understand its structure and identify potential data-quality issues.

Important checks included:

df.info()
df.describe()
df.isnull().sum()
df.duplicated().sum()
Additional analysis was performed using:

df.nunique()
df['column_name'].value_counts()
This helped identify:

Missing values

Duplicate records

Incorrect data types

Inconsistent categorical values

Potential outliers

Distribution of important variables

🧹 4. Data Cleaning Using Python & Pandas
The raw dataset was cleaned and prepared for database storage and reporting.

Data cleaning activities included:
Handling missing values

Removing duplicate records

Correcting data types

Standardizing categorical values

Cleaning column names

Checking invalid or inconsistent values

Validating numerical columns

Preparing the dataset for MySQL

Example operations:

df.drop_duplicates(inplace=True)

df.isnull().sum()

df.columns = df.columns.str.strip()

df['purchase_amount'] = pd.to_numeric(
    df['purchase_amount'],
    errors='coerce'
)
The cleaned DataFrame was then validated before loading it into the database.

🗄️ 5. Loading Cleaned Data into MySQL
After the cleaning process, the final DataFrame was loaded into a MySQL database.

Database Tool
MySQL Workbench

The cleaned customer data was stored in a MySQL table for structured querying and further analysis.

Python was connected to MySQL using SQLAlchemy.

Example:

from sqlalchemy import create_engine

engine = create_engine(
    "mysql+pymysql://username:password@localhost:3306/customer_behavior"
)

df.to_sql(
    name="customer",
    con=engine,
    if_exists="replace",
    index=False
)
Database Validation
After loading the data, SQL queries were used to validate the imported data.

Examples:

SELECT COUNT(*)
FROM customer;
SELECT *
FROM customer
LIMIT 10;
SELECT COUNT(DISTINCT customer_id)
FROM customer;
These checks ensured that the cleaned dataset was successfully transferred from Python to MySQL.

🔎 6. SQL Data Analysis
MySQL was also used to perform analytical queries before visualization.

Examples of analysis included:

Average Purchase Amount
SELECT ROUND(AVG(purchase_amount), 2) AS avg_purchase_amount
FROM customer;
Average Review Rating
SELECT ROUND(AVG(review_rating), 2) AS avg_review_rating
FROM customer;
Top Product Categories by Average Purchase Amount
SELECT
    category,
    ROUND(AVG(purchase_amount), 2) AS avg_purchase_amount
FROM customer
GROUP BY category
ORDER BY avg_purchase_amount DESC;
SQL helped validate the data and generate business-focused metrics.

📈 7. Connecting MySQL to Power BI
The cleaned and validated data stored in MySQL was imported into Power BI Desktop.

Power BI workflow
Open Power BI Desktop

Select Get Data

Select MySQL database

Enter MySQL server and database details

Select the required table

Load the data into Power BI

Verify columns and data types

Create measures using DAX

Build visualizations

Design the final dashboard

🧮 8. DAX Measures
DAX measures were created in Power BI to calculate important business KPIs dynamically.

Examples:

Number of Customers
Number of Customers =
DISTINCTCOUNT(customer[customer_id])
Average Purchase Amount
Average Purchase Amount =
AVERAGE(customer[purchase_amount])
Average Review Rating
Average Review Rating =
AVERAGE(customer[review_rating])
Customer Count
Customer Count =
COUNT(customer[customer_id])
Additional measures can be created based on the reporting requirements.

Using measures instead of static calculated values allows the dashboard to respond dynamically to slicers and filters.

📊 9. Power BI Dashboard
The final Power BI dashboard was designed as an interactive Customer Behaviour Dashboard.

The dashboard contains KPI cards, slicers, and multiple charts.

KPI Cards
The dashboard displays:

Number of Customers

Average Purchase Amount

Average Review Rating

These KPIs provide a quick overview of customer behaviour.

🎛️ Interactive Filters / Slicers
The dashboard includes filters for:

Subscription Status

Gender

Category

Shipping Type

These slicers allow users to interactively analyze different customer segments.

📉 10. Dashboard Visualizations
1. % of Customers by Subscription Status
A donut chart is used to show the percentage of customers based on subscription status.

This helps understand the proportion of subscribed and non-subscribed customers.

2. Average Purchase Amount by Category
A column/bar chart compares the average purchase amount across product categories.

This helps identify categories with relatively higher customer spending.

3. Average Purchase Frequency by Season
A line chart shows the average purchase frequency across different seasons.

This helps identify seasonal changes in purchasing behaviour.

4. Average Purchase Amount by Payment Method & Gender
A bar chart compares average purchase amounts across payment methods and gender.

This provides a segmented view of purchasing behaviour.

5. Average Purchase Amount by Discount Applied
A scatter chart is used to examine the relationship between discount application and average purchase amount.

This can help explore whether discount-related customer groups show differences in spending behaviour.

6. Customer Count by Age Group
A pie/donut chart shows the distribution of customers across different age groups.

The dashboard categorizes customers into groups such as:

Young Adult

Middle

Adult

Senior

This helps understand the demographic composition of the customer base.

🎨 11. Dashboard Design
The dashboard was designed with a clear business-oriented layout.

Design principles used:
KPI cards at the top for quick summary

Slicers positioned prominently for filtering

Related charts grouped together

Consistent formatting

Clear chart titles

Easy-to-understand visual hierarchy

Interactive filtering across visuals

The dashboard allows users to move from high-level KPIs to detailed customer behaviour analysis.

💡 12. Key Business Insights
The dashboard can be used to identify insights such as:

The majority of customers are currently non-subscribers.

Average customer purchase value can be compared across product categories.

Customer purchasing frequency varies across seasons.

Payment behaviour can be analyzed by gender.

Discount usage can be compared against purchase amounts.

Customer demographics can be evaluated using age groups.

Category and subscription filters allow deeper customer segmentation.

These insights can support decisions related to:

Customer retention

Subscription strategies

Marketing campaigns

Discount strategies

Product category planning

Customer segmentation

🛠️ Technology Stack
Technology	Purpose
Microsoft Excel	Raw data source
Python	Data processing and analysis
Pandas	Data cleaning and transformation
NumPy	Numerical/data processing
MySQL	Database storage and SQL analysis
MySQL Workbench	Database management and SQL execution
SQLAlchemy	Python–MySQL connectivity
PyMySQL	MySQL database connection
Power BI Desktop	Data visualization and dashboarding
DAX	KPI and analytical measures
🏗️ Project Architecture
                    RAW DATA
                       │
                       ▼
                Microsoft Excel
                       │
                       ▼
              Python + Pandas
                       │
             ┌─────────┴─────────┐
             │                   │
       Data Cleaning       Data Validation
             │                   │
             └─────────┬─────────┘
                       │
                       ▼
                    MySQL
                       │
                MySQL Workbench
                       │
                 SQL Analysis
                       │
                       ▼
                 Power BI Desktop
                       │
                ┌──────┴──────┐
                │             │
              DAX         Visualizations
                │             │
                └──────┬──────┘
                       │
                       ▼
             Interactive Dashboard

Data ingestion

Data cleaning

Data preprocessing

Exploratory Data Analysis

Python Pandas

SQL

MySQL

Database management

Python-to-MySQL integration

Data validation

Power BI

DAX

KPI creation

Data visualization

Interactive dashboards

Customer segmentation

Business analysis

End-to-end analytics workflow

📌 Project Outcome
The project transformed raw customer data into a structured, cleaned, and analyzed dataset and finally into an interactive Power BI dashboard.

The complete workflow demonstrates how a Data Analyst can work with data across multiple technologies:

Excel → Python/Pandas → MySQL → SQL → Power BI → DAX → Dashboard → Business Insights

This project provides practical experience in the complete data analytics lifecycle, from raw data preparation to business intelligence reporting.

👩‍💻 Author
Pooja Sawant

Data Analyst | SQL | Python | Power BI | MySQL



