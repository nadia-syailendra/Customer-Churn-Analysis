# Final Group Project - Customer Churn Analysis

Group 2

Avif Assaday - Data Engineer \
Chandra Adhiyasa - Data Engineer \
Kurnia Surya - Data Analyst\
Nadia Syailendra - Data Analyst\

## Links
[Datasource](https://www.kaggle.com/datasets/abbas829/telco-customer-churn-dataset)\
[Customer Churn Dashboard](https://datastudio.google.com/reporting/44c5e43f-e293-45c1-b856-3f7032f33406)

## Overview

In the past year, Telco has experienced an increase in customer churn. Therefore, it is necessary to develop a data pipeline and conduct data analysis to gain a comprehensive understanding of the customer churn situation over the past month.

## Problem Statement

Decrease churn rate by 1% in 2 months to retain active customers

## Key Questions

1. What is the percentage of customers who churned in the past month?
2. What is the churn percentage based on customer characteristics (Gender, Senior Citizen status, Having a Partner, Having Dependents, contract type, and payment method)?
3. What is the churn percentage based on product services (Phone Service, Multiple Lines, Streaming TV, and Streaming Movies)?
4. What is the churn percentage based on additional security products (Security Add-On) such as Online Security, Online Backup, Device Protection, and Tech Support?
5. How is the distribution of Total Charges between churned and non-churned customers?
6. How is the distribution of customer data based on tenure?

## Tools

Programming Language: Python, SQL

Library: Pandas, PySpark

Workflow Orchestration: Apache Airflow

Visualization: Looker/Data Studio

Presentation Slides: Google Slides


## Conclusion

1. The churn rate for Telco customers is 26.54%, while 73.46% of customers did not churn.
2. Customers with a high churn rate include seniors (senior citizens), those who do not use Streaming Movies, do not have Online Security, and use the electronic check payment method.
3. Additionally, customers with a total bill of 
$0-$83, monthly charges between $94.25-$102.6, and a tenure of 0-2 months also show a high churn rate.
4. The customer segment with the highest improvement rate of 0.8% is those with the combination of Payment Method ‘Electronic Check’, no Online Backup, and no Device Protection.
5. By offering a promotional coupon worth 
3.64, we predict to save cost up to 3,640 per month.

