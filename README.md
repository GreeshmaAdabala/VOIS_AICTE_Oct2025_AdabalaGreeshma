# Airbnb Data Analysis

A data analysis project focused on exploring and extracting insights from the **Airbnb Open Data dataset** using Python and data visualization techniques.

## Overview

The project involved cleaning, preprocessing, analyzing, and visualizing Airbnb listing data to understand patterns related to property types, neighborhoods, pricing, reviews, host verification, and availability.

The dataset initially contained **102,599 records and 26 columns**.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly

## Data Preprocessing

The project included:

* Identifying duplicate records
* Handling missing values
* Removing unnecessary columns
* Cleaning price and service-fee values
* Converting columns to appropriate data types
* Correcting inconsistent neighborhood names
* Handling outliers
* Converting date fields into datetime format

After preprocessing, the dataset contained **83,877 records and 24 columns**.

## Exploratory Data Analysis

The analysis explored:

* Distribution of Airbnb property/room types
* Number of listings across neighborhoods
* Average listing price by neighborhood
* Relationship between construction year and price
* Top hosts by number of listings
* Relationship between host verification and review ratings
* Correlation between listing price and service fee
* Average review ratings across neighborhoods and room types
* Relationship between host listing count and availability

For example, the analysis identified **Entire home/apt** and **Private room** as the two most common room types in the cleaned dataset.

## Key Analysis

The project used visualizations such as:

* Bar charts
* Regression plots
* Distribution analysis
* Grouped comparisons
* Correlation analysis

The analysis found a very strong correlation between **price and service fee**, with a correlation coefficient of approximately **0.99999** in the processed dataset.

## Project Outcome

This project provided practical experience in:

* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Data visualization
* Statistical analysis
* Working with real-world datasets
* Extracting meaningful insights from structured data

## Repository Structure

```text
airbnb-data-analysis/
│
├── Airbnb_Open_Data.csv
├── Airbnb_Analysis.ipynb
├── README.md
└── visualizations/
```

B.Tech – Computer Science & Engineering
Swarnandhra College of Engineering & Technology
