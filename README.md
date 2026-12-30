# E-commerce Customer Purchase Data Analysis

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of an e-commerce customer purchase dataset using Python and Pandas. The dataset contains 30,000 synthetic customer records with personal information, purchasing details, credit card information, and shopping activity.

The goal is to explore customer demographics, understand purchasing behavior, and identify useful patterns from the data.

## Objectives

- Explore and understand the customer dataset.
- Analyze customer demographics and professions.
- Identify customer purchasing patterns.
- Examine credit card usage and expiration dates.
- Analyze email providers and customer shopping trends.
- Practice data filtering, aggregation, and exploration using Pandas.

## Dataset Information

- **Total Records:** 30,000
- **Total Columns:** 20
- **Dataset Type:** Synthetic Customer Data
- **Format:** CSV

### Key Features

| Category | Features |
|---|---|
| Customer Information | Name, Gender, Age |
| Contact Information | Email, Phone, Postal Code |
| Professional Information | Company, Profession |
| Location | Province |
| Payment Information | Credit Card Number, Expiry Date, Card Type |
| Purchase Information | Purchase Amount (CAD) |
| Additional Information | Favorite Color, IP, Weekday, AM/PM, Date |

## Analysis Performed

1. Dataset loading and initial exploration.
2. Customer age analysis.
3. Identification of the three most common first names.
4. Duplicate phone number investigation.
5. Structural Engineer customer analysis.
6. Gender and provincial filtering.
7. Purchase amount analysis.
8. Identification of customers with zero spending.
9. Identification of customers spending CAD 100 or more.
10. Credit card number and email investigation.
11. Credit card expiration analysis.
12. Visa card usage analysis.
13. Customer profession analysis.
14. Email provider analysis.
15. Identification of customers using `am.edu` email addresses.
16. Customer visits by weekday.

## Key Findings

- **Average Customer Age:** 41.55 years
- **Minimum Customer Age:** 18 years
- **Maximum Customer Age:** 65 years
- **Average Purchase Amount:** CAD 49.99
- **Maximum Purchase Amount:** CAD 100
- **Minimum Purchase Amount:** CAD 0
- **Structural Engineers:** 87
- **Male Structural Engineers:** 43
- **Visa Card Users:** 1,721
- **Cards Expiring in 2019:** 2,684
- **Most Common Shopping Day:** Saturday (4,376 customers)

## Technologies Used

- Python
- Pandas
- Google Colab
- Jupyter Notebook

## Skills Demonstrated

- Data Loading and Exploration
- Data Filtering and Selection
- Conditional Filtering
- Data Aggregation
- `value_counts()`, `count()`, `sum()`
- Lambda Functions
- String Manipulation
- Exploratory Data Analysis (EDA)

## Repository Structure

```text
E-commerce-Customer-Purchase-Data-Analysis/
│
├── E-commerce-Customer-Purchase-Data-Analysis.ipynb
├── Cust_Purch_FakeData.csv
└── README.md
```

