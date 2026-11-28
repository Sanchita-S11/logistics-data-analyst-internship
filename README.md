# Logistics Data Analyst Internship

This repository contains the work completed for a Logistics Data Analyst Internship focused on an e-commerce logistics company operating in Kolkata.

The project covers the complete data analytics workflow, including industry research, data collection, data cleaning, exploratory data analysis, visualisation, and predictive modelling.

## Project Objective

The main objective of this project is to analyse logistics delivery data and identify insights that can help improve delivery performance, reduce transportation costs, and minimise delivery delays.

The project focuses on:

- Delivery time
- Transportation cost
- Distance
- Shipment weight
- Vehicle type
- Pickup and delivery areas
- Delivery status
- Order demand by day
- Delay prediction

## Tools and Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Microsoft Word / Google Docs
- GitHub

## Project Tasks

### Task 1: Logistics Industry Overview

This task provides an overview of the logistics industry, its importance in e-commerce, major challenges, and the role of data analytics in improving logistics operations.

**File:** `Sanchita_Shivade_Week1_Logistics_Industry_Overview.docx`

### Task 2: Data Collection, Cleaning, and Preprocessing

This task explains the process of collecting, cleaning, and preparing logistics data for analysis. It includes handling missing values, duplicate records, outliers, date formatting, and normalisation.

**File:** `Sanchita_Shivade_Week2_Logistics_Data_Preprocessing.docx`

### Task 3: Advanced Data Analysis and Visualization

This task presents exploratory data analysis and visualisation of logistics delivery data. It includes analysis of delivery time, transportation cost, distance, vehicle type, and order demand by day.

**File:** `Sanchita_Shivade_Week3_Logistics_Data_Analysis_Visualization.docx`

### Task 4: Predictive Modeling for Logistics

This task uses machine-learning models to predict whether a delivery is likely to be delayed. Logistic Regression and Random Forest Classifier are used for classification.

**File:** `Sanchita_Shivade_Week4_Logistics_Predictive_Modeling.docx`

## Dataset

The dataset contains simulated e-commerce delivery records for Kolkata.

Main columns include:

- Order ID
- Order Date
- Pickup Area
- Delivery Area
- Distance in kilometres
- Shipment Weight in kilograms
- Vehicle Type
- Delivery Status
- Transportation Cost in INR
- Delivery Time in hours
- Delivery Day
- Delay Flag

**File:** `logistics_delivery_data.csv`

## Python Notebook

The Jupyter Notebook contains Python code for:

- Data loading
- Data cleaning
- Exploratory data analysis
- Data visualisation
- Feature preprocessing
- Train-test split
- Logistic Regression
- Random Forest Classifier
- Model evaluation
- Confusion matrix
- Feature importance

**File:** `logistics_analysis.ipynb`

## Key Insights

- Distance can influence both delivery time and transportation cost.
- Vehicle type may affect delivery performance.
- Some days may have higher order volume and require additional delivery capacity.
- Delayed deliveries should be monitored by area, vehicle type, and distance.
- Predictive modelling can help identify high-risk deliveries before they become delayed.

## Recommendations

- Use route optimisation to reduce travel distance and delivery time.
- Assign bikes for short-distance and lightweight deliveries.
- Use vans or mini trucks for heavier parcels and longer routes.
- Monitor delayed deliveries regularly.
- Increase delivery capacity on high-demand days.
- Use real-time GPS tracking to identify delays early.
- Retrain the predictive model regularly with new delivery data.

## Author

**Sanchita Shivade**  
Logistics Data Analyst Internship  
Kolkata, India
