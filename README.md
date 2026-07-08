# 📊 Jensen's SQL Data Analysis Project

## Overview

This project delivers an in-depth, SQL-driven analysis of Jensen's retail dataset, uncovering actionable insights across four core business dimensions: **customer behavior**, **staff performance**, **inventory management**, and **store operations**. Built entirely on **MySQL**, the project tackles a series of real-world business questions using advanced querying techniques — from window functions to correlated subqueries.

---

## 📁 Dataset

- **Source:** [Jensen SQL Dataset](#) *(GitHub)*
- **Structure:** A relational database comprising multiple interconnected tables — `customers`, `orders`, `order_items`, `categories`, `products`, `staff`, `brands`, `stocks`, and `stores` — reflecting a realistic retail business schema.

---

## 🧠 Business Questions Explored

This analysis was designed to answer the following key questions:

1. What is the total number of products sold by each store?
2. How does the cumulative quantity sold for each product over time?
3. Which product generates the highest revenue within each category?
4. Who is the customer with the highest total spend?
5. What is the highest-priced product in each category?
6. How many orders has each customer placed at each store?
7. Which staff members have recorded zero sales?
8. What are the top 3 most sold products by quantity?
9. What is the median value across the product price list?
10. Which products have never been ordered? *(solved using `EXISTS`)*
11. Which staff members are outperforming the average sales benchmark?
12. Which customers have ordered from every product category?

---

## 🛠️ Tools & Techniques

| Category | Details |
|---|---|
| **Database** | MySQL |
| **Core Techniques** | Joins, Aggregate Functions, Window Functions, Subqueries, `EXISTS`, CTEs, Date Functions |

---

## 📌 Key Insights

- 🏆 **Top performers:** Identified the stores and products driving the largest share of revenue.
- 👥 **Customer segmentation:** Pinpointed high-engagement, high-spend customer groups worth targeting for retention efforts.
- 📈 **Staff performance gaps:** Surfaced disparities in staff sales output to guide targeted training and incentive programs.
- 📦 **Inventory blind spots:** Flagged products that have never been ordered, revealing potential inventory or listing issues.

---

## ✅ Conclusion

This project showcases the practical application of advanced SQL techniques — joins, window functions, CTEs, and subqueries — to transform raw retail data into strategic, decision-ready insights. The findings offer a solid foundation for optimizing store operations, sales strategy, and inventory planning.

---

🔗 **GitHub:** *(add repository link here)*
