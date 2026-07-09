[README_churn_prediction.md](https://github.com/user-attachments/files/29838611/README_churn_prediction.md)
# Customer Churn Prediction - PowerCo (BCG X Data Science Virtual Experience)

## About this project

I did this project as part of the BCG X Data Science Virtual Experience on Forage. PowerCo, a large utility company, was losing SME customers and their internal team suspected that customers were leaving because they had become more sensitive to energy price changes. My job was to actually test that assumption using data instead of just going with the gut feeling, and to build a model that could flag customers likely to churn before they actually left.

## The business problem

PowerCo wanted answers to three things:

- Is price sensitivity really the main reason customers are churning?
- What other customer traits are tied to churn?
- Can we build something that reliably predicts who is going to leave?

## How I approached it

**Understanding the business first.** Before touching any code, I spent time framing what churn actually meant for PowerCo and wrote out a few hypotheses around pricing, since that was the leading theory going in.

**Exploring the data.** I checked data quality, looked for missing values, ran descriptive stats, checked distributions and outliers, and dug into churn patterns and how pricing behaved across customers.

**Building features.** The raw data didn't tell the full story on its own, so I engineered new variables: contract duration, days left until renewal, how consumption was trending, the gap between forecasted and actual usage, margin ratios, product-level details, and a few features specifically meant to capture price sensitivity.

**Modeling.** I trained a Random Forest Classifier. I went with Random Forest because it handles non-linear patterns well, doesn't overfit as easily as some other models, works fine with a mix of numerical and categorical features, and gives you feature importance out of the box, which was useful here since interpretability mattered as much as accuracy.

**Evaluating.** I measured performance using accuracy, precision, recall, F1, and ROC-AUC rather than relying on just one metric.

## What the data actually showed

The model was able to pick out at-risk customers with reasonable accuracy using a mix of behavioral, pricing, and contract data.

Here's the part that surprised me a bit: price sensitivity does play a role, but it's not the biggest factor. Customer tenure and how much a customer uses the service turned out to matter more than price. Profitability and consumption patterns had a bigger say in whether someone churned than price did.

The variables that mattered most were:

- Net margin
- Annual consumption
- Forecasted consumption
- Maximum power usage
- Contract tenure
- Price sensitivity indicators (still relevant, just not the top driver)

## What I'd recommend to PowerCo

Go after the high-risk customers first, don't try to retain everyone equally. Pay closer attention to customers approaching renewal and to anyone whose usage is trending down, since that combination tends to precede churn. Instead of blanket discounts, target pricing incentives at the specific segments that are actually price-sensitive rather than assuming everyone is. And eventually, this shouldn't just live in a notebook, it needs to be plugged into the CRM so retention teams can act on the predictions directly.

## Tools I used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, Google Colab for development, and GitHub for version control.

## Dataset

Three files were used for this: customer data (demographics, consumption, contract info, margins, and churn labels), pricing data (historical fixed and variable pricing at a monthly level), and the final engineered dataset that combined and cleaned everything into a model-ready form.

## Repo structure

```
data/
    client_data.csv
    price_data.csv
    clean_data_after_eda.csv
    data_for_predictions.csv
notebooks/
    EDA.ipynb
    Feature_Engineering.ipynb
    Churn_Prediction.ipynb
images/
    churn_distribution.png
    feature_importance.png
    confusion_matrix.png
README.md
requirements.txt
```

## About me

I'm Md Farhan. I have an MBA background and I'm currently transitioning from talent acquisition into data analytics. Skills I work with regularly: SQL, Python, Power BI, Excel, business analytics, data visualization, and machine learning.

## Note

This project was completed as part of the BCG X Data Science Virtual Experience Program by Forage, and I'm sharing it here purely for learning and portfolio purposes.
