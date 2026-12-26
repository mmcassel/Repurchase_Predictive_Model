# Customer Repurchase Prediction (Online Retail II)

Predicting which customers of a UK online retailer will buy again in the next three months, and turning those predictions into a prioritized win-back list for marketing.

**Tools:** Python (pandas, scikit-learn), SQL (SQLite), Jupyter notebooks in VS Code

---

## Business question

> Which customers are likely to stop buying, and which of them are worth trying to win back?

Retention campaigns cost money. Sending offers to everyone wastes budget on customers who would have returned anyway and on customers who are already gone. This project builds a model that scores every customer's chance of returning, then segments the results so marketing can focus on the customers where an offer is most likely to change the outcome with the greatest chance of win-back.

---

## Key results

| Measure | Result |
|---|---|
| Model accuracy (test set) | **73.7%** |
| Baseline accuracy ("predict no one returns") | 56.3% |
| ROC AUC | **0.80** |
| Customers who won't return, caught by the model (recall) | **78%** |
| Precision when flagging a customer as at risk | 76% |

The model makes about 40% fewer mistakes than the baseline.

**What drives repurchase:** recency (days since last purchase) and purchase frequency were by far the strongest predictors. Customers who bought a wider variety of products were also more likely to return. Total spend added little once frequency was known.

**Business output:**

| Segment | Definition | Customers | Recommended action |
|---|---|---|---|
| **Cooling** | Last purchase 60–180 days ago, return probability under 50% | **654** | Priority win-back campaign |
| **Lapsed** | Last purchase over 180 days ago, return probability under 40% | 2,288 | Low-cost reactivation email, or let go |

The cooling list is led by proven repeat buyers, including accounts with up to 8 past orders and £11,000 in spending.

---

## Approach

### 1. Set up the prediction (observation vs. prediction window)

The data covers **1 December 2009 to 9 December 2011**. I picked a cutoff date of **9 September 2011**:

- **Observation window** (before the cutoff): used to build each customer's features
- **Prediction window** (the three months after the cutoff): used only to create the label: did the customer buy again?

Keeping the two windows separate prevents **data leakage**. The model never sees any information from the period it is trying to predict.

### 2. Build the customer feature table in SQL (`notebooks/01_features.ipynb`)

One row per customer, built from cleaned transactions with two CTEs and a LEFT JOIN:

| Feature | Description |
|---|---|
| `recency_days` | Days from the customer's last purchase to the cutoff |
| `frequency` | Number of distinct orders |
| `monetary` | Total spend (£) |
| `avg_order_value` | Total spend ÷ number of orders |
| `tenure_days` | Days from the customer's first purchase to the cutoff |
| `distinct_products` | Number of different products bought |
| `bought_again` (label) | 1 if the customer ordered during the prediction window, else 0 |

The result is 5,253 customers: 43.7% bought again, and 56.3% did not.

### 3. Train and evaluate the model (`notebooks/02_model.ipynb`)

- **Train/test split:** 75% training (3,939 customers), 25% test (1,314), stratified so both sets keep the same 56/44 class balance
- **Model:** logistic regression in a scikit-learn pipeline with `StandardScaler`, so features on very different scales (days vs. pounds) are comparable
- **Evaluation:** accuracy against a baseline, confusion matrix, precision and recall per class, and ROC AUC

**Confusion matrix (test set):**

|  | Predicted: won't buy | Predicted: will buy |
|---|---|---|
| **Actually didn't buy** | 576 | 164 |
| **Actually bought** | 182 | 392 |

### 4. Interpret the model

Logistic regression coefficients (on scaled features) show each feature's direction and relative strength:

| Feature | Coefficient |
|---|---|
| recency_days | −0.81 |
| monetary | −0.07 |
| tenure_days | −0.02 |
| avg_order_value | +0.05 |
| distinct_products | +0.44 |
| frequency | +0.75 |

Monetary's near-zero coefficient doesn't mean spend is irrelevant. Spend overlaps heavily with frequency (more orders means more total spend), so once the model knows frequency, spend adds little new information (multicollinearity).

### 5. Turn predictions into action

Each customer received a return probability from `predict_proba`. I then split the at-risk customers by recency, because a customer quiet for three months and one gone for eighteen months need very different treatment. The probability cutoffs (0.5 for cooling, 0.4 for lapsed) are business choices: a lower cutoff gives a smaller, more certain list, and a higher one gives a larger list with more wasted offers.

### 6. Compare with a random forest

| Model | Accuracy | ROC AUC |
|---|---|---|
| Logistic regression | 73.7% | 0.802 |
| Random forest (300 trees) | 75.6% | 0.814 |

The random forest scored slightly higher, with about 25 more correct predictions out of 1,314. Both models ranked recency as the most important feature. The forest ranked monetary second, while logistic regression gave it almost no weight; the two features overlap with frequency, and the models divide credit between them differently.

I kept logistic regression as the main model because it is nearly as accurate, and its coefficients show marketing which way each factor pushes, not just which factors matter. For an automated scoring system where explanations aren't needed, the random forest would be the better choice.

---

## Limitations

- **Seasonality:** the prediction window (September–December 2011) includes the retailer's peak holiday season, so return rates may be higher than in a typical quarter. A production model would be tested across several cutoff dates.
- **Business lists score all customers:** the cooling and lapsed lists include the customers the model was trained on. The performance figures above come only from the held-out test set, which is the trustworthy measure.
- **Explainability vs. accuracy:** a random forest was about 2 points more accurate, but logistic regression was kept for its explainability. Other models (such as gradient boosting) were not tested.
- **Wholesale customers:** many of this retailer's customers are businesses buying in bulk, so these patterns may not carry over to a consumer retailer.
- **Data preparation:** the `clean_transactions` table was built in an earlier project (cancellations, missing customer IDs and invalid prices removed). A script to rebuild it from the raw Excel file is a planned addition.

---

## Repository structure

```
Repurchase_Predictive_Model/
├── notebooks/
│   ├── 01_features.ipynb   # SQL feature table and label
│   └── 02_model.ipynb      # training, evaluation, interpretation, segments
├── data/                   # not tracked in Git (see below)
├── .gitignore
└── README.md
```

## How to run

1. Download the Online Retail II dataset (link below) and build the `clean_transactions` table in `data/online_retail_II.db`.
2. Install the requirements: `pip install pandas scikit-learn jupyter`
3. Run `notebooks/01_features.ipynb`, then `notebooks/02_model.ipynb`.

The `data/` folder is excluded from Git because of file size.

---

## Data source and license

Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

---

## Author

**[YOUR NAME]** · [LinkedIn URL] · [GitHub profile URL]
