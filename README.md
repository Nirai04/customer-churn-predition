# Customer Churn Prediction and Retention Prioritisation

Losing customers is expensive, and a company can't send offers to everyone.
In this project I looked at who is likely to leave and whom to contact first.

## The data
I used the [IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
dataset from Kaggle. It covers 7,043 customers, and about 27% of them left.

## What I did
I converted `TotalCharges` to numbers (11 values were blank) and explored which
groups leave more often. I split the data 80/20 before any preprocessing, then
compared logistic regression with a random forest. The two performed almost the
same, so logistic regression was used. Finally, I set a risk threshold on the
training data and ranked customers by the expected value of contacting them.

## What I found
- 42.7% of month-to-month customers left, compared with 2.8% on two-year contracts
- Nearly half (47.4%) of customers left in the group with up to 12 months' tenure
- Electronic check users churned far more (45.3%) than others (15–19%)

## How well the model works
On test data, it scored a ROC-AUC of 0.84. It caught 79% of the customers who
left, and half of those it flagged actually did.

After weighing offer costs, the contact list has 560 of 1,409 test customers
and reaches 76% of leavers.

## What I would try
- Offer month-to-month customers a reason to move to a yearly contract
- Check in with customers during their first year
- Encourage automatic payments
- Ask fibre optic customers about price and service, as the model rates them
  higher risk

Each idea should be A/B tested before rolling it out.

## Limitations
The offer cost (50), save rate (30%) and months saved (12) are my assumptions.
When I doubled the offer cost, the list shrank from 560 to 359 customers.
The results show patterns, not causes, and haven't been tried in a real campaign.

## Run it yourself
Download the CSV from Kaggle, save it as `data/telco.csv` and run the notebook.
It needs pandas, numpy, matplotlib and scikit-learn, all included in Google Colab.
