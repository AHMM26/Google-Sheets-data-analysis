# Google-Sheets-data-analysis
# Interactive B2B Sales Performance & CRM Dashboard

## 🟢 Live Google Sheet Link
👉 [Click Here to View the Google Sheet](https://docs.google.com/spreadsheets/d/1Q40Uwt0HirxLzWCRTS40D6c6yEdoBqUoKHUXZct927I/edit?usp=sharing) 
*(Note: Please ensure your Google Sheet sharing settings are set to "Anyone with the link can view".)*

## 📊 Project Overview
An interactive Power BI dashboard built to track sales, revenue, and profits for a toy store chain with multiple locations. 

## 🎯 Business Problem
The management team needed a simple way to track sales performance, see which store locations make the most money, and identify which product categories sell the best.

## 📊 Data Model (Star Schema)
This project connects multiple tables together cleanly so the charts update instantly when filtered:
* **Sales Table**: Holds core data like costs, prices, quantities, revenues, and profits.
* **Lookup Tables**: Separate tables for Stores, Products, and a custom Calendar.
* **Calendar Table**: A dedicated date table that allows for accurate tracking of sales over weeks, months, and quarters.

## 📈 Key Insights
* **Overall Totals**: The store chain achieved **829K total orders**, **$14.44M in revenue**, and **$4.01M in total profit**.
* **Top Categories**: "Toys" and "Art & Crafts" are the most popular items, tying at **221K orders each**.
* **Best Store Location**: The **Downtown** store is the top performer, generating over **$2M in profit** (more than all other locations combined).
* **Sales Trends**: Sales peaked significantly in **April 2023 ($2.46M)** compared to a low point in July 2022 ($1.63M).

## 🛠️ Skills Used
* **Data Modeling**: Connected tables together using professional 1-to-many relationships.
* **DAX Formulas**: Wrote custom formulas to calculate dynamic revenue and profit totals.
* **Dashboard Design**: Built clean visuals using clear bar charts, line graphs, and interactive filters.
