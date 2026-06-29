# Ola Ride Booking Analytics | SQL & Power BI

## Project Overview

This project explores Ola ride booking data using **SQL** and **Power BI** to understand booking patterns, customer behavior, cancellations, revenue, and overall ride performance.

The goal of this project is to transform raw booking data into meaningful insights through SQL analysis and interactive Power BI dashboards. It demonstrates how business data can be analyzed to identify trends, improve operations, and support better decision-making.

---

# Project Objectives

This analysis aims to answer questions such as:

* How many rides were successfully completed?
* What are the main reasons behind ride cancellations?
* Which vehicle types generate the highest revenue?
* Who are the most active customers?
* Which payment methods do customers prefer?
* How do customer and driver ratings compare across different vehicle categories?
* What are the common reasons for incomplete rides?
* Which vehicle type covers the highest average ride distance?

---

# Tech Stack

| Tool        | Purpose                        |
| ----------- | ------------------------------ |
| MySQL       | Data Analysis & SQL Queries    |
| Power BI    | Interactive Dashboard          |
| CSV Dataset | Data Source                    |
| Power Query | Data Cleaning & Transformation |
| DAX         | KPI and Measure Calculations   |

---

# Project Structure

```text
Ola-Data-Analytics/
│── Bookings.csv
│── Ola DA Project SQL.sql
│── Ola DA Project.pbix
│── Dashboard.png
│── Dashboard Demo.gif
│── README.md
```

---

# Dataset Information

The dataset contains detailed information about Ola ride bookings, including:

* Booking ID
* Booking Date & Time
* Customer ID
* Vehicle Type
* Booking Status
* Pickup & Drop Locations
* Ride Distance
* Booking Value
* Payment Method
* Driver Rating
* Customer Rating
* Customer Cancellation Reasons
* Driver Cancellation Reasons
* Incomplete Ride Reasons

---

# Dashboard KPIs

The dashboard highlights important business metrics such as:

* Total Bookings
* Successful Bookings
* Customer Cancellation Rate
* Driver Cancellation Rate
* Total Revenue
* Average Booking Value
* Average Ride Distance
* Average Driver Rating
* Average Customer Rating
* Payment Method Distribution

---

# Dashboard Features

## Executive Summary

* Total Bookings
* Total Revenue
* Booking Success Rate
* Average Booking Value
* Total Customers

## Booking Analysis

* Booking Status Distribution
* Successful vs. Cancelled Bookings
* Booking Trends Over Time

## Revenue Analysis

* Revenue by Vehicle Type
* Revenue Trend
* Average Booking Value

## Vehicle Performance

* Average Ride Distance
* Vehicle-wise Booking Distribution
* Revenue Contribution by Vehicle Type

## Customer Insights

* Top 5 Customers
* Customer Ratings
* Preferred Payment Methods

## Driver Insights

* Driver Ratings
* Driver Cancellation Reasons
* Incomplete Ride Analysis

---

# SQL Analysis

The SQL queries were written to answer business questions and create reusable views.

The analysis includes:

* Successful Bookings
* Customer and Driver Cancellations
* Top Customers
* Revenue Analysis
* Average Ride Distance by Vehicle Type
* Customer Ratings
* Driver Ratings
* Payment Method Analysis
* Incomplete Ride Analysis

---

# Key Insights

Some of the key findings from the analysis include:

* Prime Sedan generated the highest average booking value.
* UPI was the most commonly used payment method.
* Customer cancellations mainly occurred due to longer waiting times.
* Driver cancellations were mostly related to personal or vehicle issues.
* Mini and Auto accounted for a large share of total bookings.
* Higher-rated drivers generally received better customer feedback.
* Only a small percentage of rides remained incomplete.

---

# Recommendations

Based on the analysis, the following improvements can be considered:

* Reduce customer waiting time by improving driver allocation.
* Introduce incentives to reduce driver cancellations.
* Encourage digital payments through offers and rewards.
* Improve driver training to enhance customer satisfaction.
* Increase vehicle availability during peak hours.
* Monitor incomplete rides to identify operational issues.

---

# How to Run the Project

### Step 1

Import **Bookings.csv** into your MySQL database.

### Step 2

Run all queries from **Ola DA Project SQL.sql** to perform the analysis and create the required views.

### Step 3

Open **Ola DA Project.pbix** in Power BI Desktop.

### Step 4

Refresh the data source.

### Step 5

Use the filters and slicers to explore the dashboard and analyze different business metrics.

---

# Project Deliverables

* SQL Analysis
* Interactive Power BI Dashboard
* KPI Dashboard
* Revenue Analysis
* Customer Insights
* Driver Performance Analysis
* Business Recommendations

---

# Skills Demonstrated

* SQL
* MySQL
* Power BI
* DAX
* Power Query
* Data Cleaning
* Data Analysis
* Data Visualization
* Dashboard Design
* KPI Reporting
* Business Intelligence

---

# Project Outcome

This project demonstrates how SQL and Power BI can be used together to analyze ride booking data and convert it into actionable business insights. The dashboard provides a clear view of booking performance, customer behavior, revenue trends, cancellation patterns, and operational efficiency.

It showcases practical data analysis, dashboard development, and business intelligence skills that are relevant for entry-level Data Analyst and Business Intelligence roles.
