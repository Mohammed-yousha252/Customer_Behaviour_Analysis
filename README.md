*Customer Behavior Analysis – Target Retail Store (US)*
📌 Project Overview

In this project, I performed an end-to-end customer behavior analysis for a Target retail store in the United States using Python, PostgreSQL, and Power BI.

The primary goal of this project was to understand customer purchasing patterns, spending behavior, discount effectiveness, subscription impact, and product performance, and to translate raw data into actionable business insights.

⚠️ Important Note on Data Confidentiality
The dataset used in this GitHub repository is synthetic (made-up) data.
Real client data has been intentionally replaced to protect confidentiality while preserving the same structure, logic, and analytical complexity.

🧠 Business Problems Addressed

This project answers real-world retail questions such as:

Do subscribed customers spend more than non-subscribers?

Which products perform best in terms of reviews and revenue?

Are discounts actually driving higher spending?

How does customer behavior vary by gender and age group?

Which customers are new, returning, or loyal, and how many fall into each segment?

Does shipping type influence purchase amount?

🛠️ Tech Stack Used                                                  Layer	Tools

Data Cleaning & Feature Engineering	                            Python (Pandas, NumPy)
Database	                                                            PostgreSQL
Data Analysis                                          	SQL (CTEs, Window Functions, Aggregations)
Visualization & Reporting                                              	Power BI
Version Control	                                                        Git & GitHub
📂 Project Workflow



1️⃣ Data Preparation (Python)

> Loaded raw customer transaction data using Pandas

> Checked and handled missing values

> Standardized column names (snake_case)

> Feature engineering:

> Created age groups using quantiles

> Converted purchase frequency (Weekly, Monthly, etc.) into numeric days

> Validated discount logic

> Cleaned dataset was pushed into PostgreSQL using SQLAlchemy




2️⃣ Database Design & Loading (PostgreSQL)

> Created a structured customer table

> Loaded cleaned data directly from Python using to_sql()

> Ensured data consistency for analytical queries




3️⃣ SQL Analysis (Business Questions)

Below are some of the key analytical queries written in PostgreSQL:

🔹 Revenue by Gender
SELECT gender, SUM(purchase_amount) AS revenue
FROM customer
GROUP BY gender;

🔹 High-Spending Customers Who Used Discounts
SELECT customer_id, purchase_amount
FROM customer
WHERE discount_applied = 'Yes'
AND purchase_amount >= (SELECT AVG(purchase_amount) FROM customer);

🔹 Top 5 Products by Average Review Rating
SELECT item_purchased,
       ROUND(AVG(review_rating::numeric),2) AS average_product_rating
FROM customer
GROUP BY item_purchased
ORDER BY average_product_rating DESC
LIMIT 5;

🔹 Subscription Impact on Spending
SELECT subscription_status,
       COUNT(customer_id) AS total_customers,
       ROUND(AVG(purchase_amount),2) AS avg_spend,
       ROUND(SUM(purchase_amount),2) AS total_revenue
FROM customer
GROUP BY subscription_status;

🔹 Customer Segmentation (New, Returning, Loyal)
WITH customer_type AS (
  SELECT customer_id,
         CASE
           WHEN previous_purchases = 1 THEN 'New'
           WHEN previous_purchases BETWEEN 2 AND 10 THEN 'Returning'
           ELSE 'Loyal'
         END AS customer_segment
  FROM customer
)
SELECT customer_segment, COUNT(*)
FROM customer_type
GROUP BY customer_segment;




4️⃣ Power BI Dashboard

Using the analyzed data, I built an interactive Power BI dashboard that includes:

📊 Revenue breakdown by gender, age group, and subscription status

🛒 Top-performing products & categories

🎯 Discount impact analysis

🚚 Shipping type vs average purchase value

🔁 Customer segmentation insights

The dashboard is designed for non-technical stakeholders, with clean visuals and clear KPIs.





📈 Key Insights

Subscribed customers generate higher total revenue and have a higher average spend

Discounts are frequently used, but not always by high-value customers

Certain products consistently receive higher ratings, indicating quality perception

Loyal customers contribute disproportionately to revenue

Age group segmentation reveals clear differences in spending behavior




🚀 What This Project Demonstrates

✔ Real-world data cleaning & transformation
✔ Strong SQL analytical thinking
✔ Business-focused insight generation
✔ End-to-end Python → SQL → Power BI pipeline
✔ Ability to present data clearly to decision-makers

📎 Repository Structure
├── data/                 # Synthetic dataset
├── python/               # Data cleaning & ETL scripts
├── sql/                  # Business analysis SQL queries
├── powerbi/              # Dashboard file
├── README.md             # Project documentation


