# Customer Churn Prediction

If a telecom retention team can contact only 100 customers, can a model help it find more customers who are likely to leave?

## Results

A logistic regression model ranked customers in a held-out test set. **73 of the 100 highest-risk customers actually left**, compared with **26.5 expected** from picking 100 test customers at random. The analysis measures how well the model ranks churn risk. The effect of contacting customers was outside the scope of the analysis.

The [notebook’s churn-by-contract chart](customer-churn-prediction.ipynb) shows churn rates of **42.7%** for month-to-month contracts, **11.3%** for one-year contracts, and **2.8%** for two-year contracts.

## Data and setup

The project uses 7,043 sample customer records from the [IBM Telco Customer Churn dataset](https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv).

1. Install the dependencies with `python -m pip install pandas matplotlib scikit-learn notebook`.
2. [Download the CSV](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv) and save it as `Telco-Customer-Churn.csv` in the same folder as the notebook.
3. Run `python -m notebook` from that folder, open `customer-churn-prediction.ipynb`, and select **Run All Cells**.
