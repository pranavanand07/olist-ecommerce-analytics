# Brazilian E-Commerce Analytics: SQL & Power BI Dashboard

## 📊 Project Overview
This project provides a comprehensive, 360-degree analysis of a large-scale Brazilian e-commerce marketplace (Olist). By processing over **99,000 orders** and **$16M in revenue**, I transformed raw, fragmented data into an interactive Business Intelligence suite that monitors sales performance, customer behavior, and logistics health.

## 🚀 Key Achievements
* **Scalable Data Pipeline:** Engineered a robust ETL process in **MySQL** to clean and normalize 100k+ records.
* **Revenue Strategy:** Identified key sales peaks (Monday/Tuesday cycles) and growth drivers across **27 Brazilian states**.
* **Logistics Optimization:** Monitored a **12.5-day average fulfillment cycle**, pinpointing regional bottlenecks in the delivery chain.
* **Advanced BI:** Developed a multi-page **Power BI** dashboard utilizing complex DAX measures and AI-driven visuals (Decomposition Trees).

## 🛠️ Tech Stack
* **Database:** MySQL (Data Cleaning, Joins, Staging Tables)
* **Visualization:** Power BI (DAX, Slicers, Interactive Reporting)
* **Data Source:** Olist Dataset (Kaggle)

## 📁 Repository Structure
* `/SQL_Queries`: Contains the scripts used for data cleaning, text-to-date transformation, and table joins.
* `/Dashboard`: The `.pbix` file (Power BI) and a PDF export of the final report.
* `/Images`: Screenshots of the dashboard for quick preview.

## 📈 Key Insights & Results
1. **Total Revenue:** Generated over **$16M** with significant growth identified in the "Health & Beauty" and "Watches" categories.
2. **Weekly Trends:** Discovered that order volume peaks on **Mondays and Tuesdays**, suggesting a high impact of weekend marketing campaigns.
3. **Logistics Health:** Fulfillment varies significantly by region; while major hubs average 8-10 days, northern states face 20+ day cycles.
4. **Customer Experience:** Integrated review score analysis to correlate delivery delays with a drop in customer satisfaction.

## ⚙️ How to Run
1. **Database Setup:** Import the Olist CSV files into MySQL Workbench and run the scripts in the `/SQL_Queries` folder to prepare the data.
2. **Dashboard:** Open the `.pbix` file in Power BI Desktop and update the data source settings to point to your local MySQL instance.

---
**Author:** [Your Name]  
**Contact:** [Your Email/LinkedIn]
