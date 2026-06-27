# Customer Churn Prediction Analysis | BCG X Data Science Virtual Experience

## Project Overview

This project was completed as part of the **BCG X Data Science Virtual Experience Program (Forage)**.

The objective was to analyze customer churn behavior for **PowerCo**, a major utility company, and determine whether **price sensitivity** is a significant driver of customer churn. The project followed an end-to-end data science workflow, including exploratory data analysis, feature engineering, machine learning modeling, and business recommendations.

---

## Business Problem

PowerCo was experiencing customer attrition within its SME customer segment and hypothesized that customers were becoming increasingly sensitive to energy price changes.

The key business questions were:

* Is price sensitivity the primary driver of customer churn?
* Which customer characteristics are most associated with churn?
* Can machine learning accurately predict customers likely to leave?

---

## Project Methodology

### 1. Business Understanding

* Defined churn prediction objectives
* Identified potential churn drivers
* Developed hypotheses around price sensitivity

### 2. Exploratory Data Analysis (EDA)

Performed:

* Data quality assessment
* Missing value analysis
* Descriptive statistics
* Distribution analysis
* Outlier detection
* Customer churn analysis
* Pricing behavior exploration

### 3. Feature Engineering

Created additional features including:

* Contract duration
* Days until renewal
* Consumption growth
* Forecast-to-actual consumption ratios
* Margin ratios
* Product-level metrics
* Price sensitivity indicators

### 4. Predictive Modeling

Built a:

* Random Forest Classifier

Model evaluation included:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

### 5. Business Insights & Recommendations

Identified key churn drivers and developed actionable retention recommendations.

---

## Dataset

The project utilized three datasets:

### Customer Data

Contains:

* Customer characteristics
* Consumption information
* Contract details
* Margin information
* Churn labels

### Pricing Data

Contains:

* Historical energy prices
* Fixed and variable pricing information
* Monthly pricing records

### Engineered Dataset

Contains:

* Cleaned data
* Engineered features
* Model-ready variables

---

## Tools & Technologies

| Tool         | Purpose                  |
| ------------ | ------------------------ |
| Python       | Data Analysis & Modeling |
| Pandas       | Data Manipulation        |
| NumPy        | Numerical Analysis       |
| Matplotlib   | Visualization            |
| Seaborn      | Visualization            |
| Scikit-Learn | Machine Learning         |
| Google Colab | Development Environment  |
| GitHub       | Version Control          |

---

## Machine Learning Model

### Random Forest Classifier

Why Random Forest?

* Handles non-linear relationships
* Robust against overfitting
* Works well with mixed feature types
* Provides feature importance scores
* Strong performance on tabular datasets

---

## Key Findings

### Customer Churn Can Be Predicted Accurately

The Random Forest model successfully identified customers at risk of churn using customer behavior, pricing, and contract-related variables.

### Price Sensitivity Matters, But Is Not the Primary Driver

Analysis showed that:

* Price-related variables contribute to churn prediction.
* Customer tenure and usage behavior are stronger predictors.
* Profitability and consumption patterns play a significant role.

### Most Important Drivers

Examples of influential variables included:

* Net Margin
* Annual Consumption
* Forecast Consumption
* Maximum Power Usage
* Contract Tenure
* Price Sensitivity Features

---

## Business Recommendations

### Target High-Risk Customers

Deploy retention campaigns for customers identified as likely to churn.

### Improve Customer Engagement

Focus on customers nearing contract renewal and those exhibiting declining consumption patterns.

### Optimize Pricing Strategy

Instead of broad discounts:

* Offer targeted pricing incentives
* Develop personalized retention offers
* Monitor price-sensitive customer segments

### Operationalize the Model

Integrate churn predictions into CRM and customer retention workflows.

---

## Project Structure

```text
├── data/
│   ├── client_data.csv
│   ├── price_data.csv
│   ├── clean_data_after_eda.csv
│   └── data_for_predictions.csv
│
├── notebooks/
│   ├── EDA.ipynb
│   ├── Feature_Engineering.ipynb
│   └── Churn_Prediction.ipynb
│
├── images/
│   ├── churn_distribution.png
│   ├── feature_importance.png
│   └── confusion_matrix.png
│
├── README.md
└── requirements.txt
```

---

## Results

The project demonstrates how data science can be used to:

* Predict customer churn
* Identify key business drivers
* Support retention strategies
* Improve customer lifetime value
* Generate actionable business insights

---

## Author

**Md Farhan**

MBA | Talent Acquisition Professional transitioning into Data Analytics

Skills:

* SQL
* Python
* Power BI
* Excel
* Business Analytics
* Data Visualization
* Machine Learning

---

## Acknowledgements

This project was completed as part of the **BCG X Data Science Virtual Experience Program by Forage** and is intended for educational and portfolio purposes.
