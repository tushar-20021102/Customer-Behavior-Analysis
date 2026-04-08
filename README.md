# 🛒 Customer Shopping Behavior Analysis

## 📌 Project Overview

This project focuses on analyzing **customer shopping behavior** using transactional data from **3,900 purchases** across multiple product categories. The objective is to uncover actionable insights into **customer spending patterns, segmentation, product preferences, and subscription behavior** to support data-driven business decisions.

---

## 📊 Dataset Summary

* **Total Records:** 3,900
* **Total Features:** 18
* **Key Attributes:**

  * **Customer Demographics:** Age, Gender, Location, Subscription Status
  * **Purchase Details:** Item Purchased, Category, Purchase Amount, Season, Size, Color
  * **Behavioral Data:** Discount Applied, Promo Code Used, Previous Purchases, Purchase Frequency, Review Rating, Shipping Type
* **Missing Values:** 37 missing entries in the *Review Rating* column

---

## 🧹 Data Preprocessing & Feature Engineering (Python)

Performed data cleaning and transformation using **Python (Pandas)**:

* Loaded and explored data using `.info()` and `.describe()`
* Handled missing values by imputing **median ratings per category**
* Standardized column names into **snake_case format**
* Engineered new features:

  * `age_group` (customer segmentation)
  * `purchase_frequency_days` (behavior tracking)
* Removed redundant column: `promo_code_used`
* Integrated cleaned data into **PostgreSQL database** for further analysis

---

## 🧠 Data Analysis (SQL)

Conducted structured business analysis using SQL:

* 📈 **Revenue by Gender** – Compared spending patterns across genders
* 💰 **High-Spending Discount Users** – Identified customers who spend above average despite discounts
* ⭐ **Top 5 Products by Rating** – Based on average review scores
* 🚚 **Shipping Type Analysis** – Standard vs Express purchase comparison
* 🔁 **Subscribers vs Non-Subscribers** – Revenue and spending comparison
* 🏷️ **Discount Dependency** – Products heavily reliant on discounts
* 👥 **Customer Segmentation** – New, Returning, Loyal customers
* 🛍️ **Top Products per Category** – Best-performing items
* 🔄 **Repeat Buyers Analysis** – Subscription likelihood of frequent buyers
* 🎯 **Revenue by Age Group** – Key revenue-driving demographics

---

## 📊 Dashboard (Power BI)

Developed an **interactive Power BI dashboard** to visualize insights:

* Revenue trends and KPIs
* Customer segmentation visuals
* Product performance analysis
* Shipping and subscription comparisons
* Dynamic filters for deep exploration

---

## 💡 Key Insights & Business Recommendations

* 🚀 **Boost Subscriptions**
  Offer exclusive benefits to increase subscriber base

* 🎯 **Customer Loyalty Programs**
  Reward repeat customers to convert them into loyal users

* 💸 **Optimize Discount Strategy**
  Balance profitability with discount-driven sales

* 🛍️ **Product Positioning**
  Promote top-rated and high-selling products

* 📍 **Targeted Marketing**
  Focus on high-revenue customer segments and express shipping users

---

## 🛠️ Tech Stack

* **Python** – Data Cleaning & Feature Engineering
* **Pandas, NumPy** – Data Manipulation
* **PostgreSQL** – Data Storage & SQL Analysis
* **Power BI** – Data Visualization & Dashboarding

---

## 📈 Outcome

This project demonstrates the ability to:

* Perform **end-to-end data analysis**
* Derive **business insights from raw data**
* Build **interactive dashboards**
* Apply **data-driven decision-making techniques**

---

## 📎 How to Use

1. Clone the repository
2. Load dataset into Python environment
3. Run preprocessing scripts
4. Execute SQL queries in PostgreSQL
5. Open Power BI dashboard file for visualization

---

## 👤 Author

**Tushar Debnath**
Aspiring Data Analyst | Skilled in Python, SQL, and Power BI

---

⭐ *If you found this project useful, feel free to give it a star!*

