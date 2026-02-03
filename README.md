# Customer Retention Risk Scoring (Behavioral Proxy)

## Project Overview
The goal of this project is to identify **which customers should be prioritized for retention outreach at a given point in time**, under realistic business constraints.

Because a clean, long-horizon churn label was not available, the problem is framed as **retention risk scoring using behavioral disengagement signals**. The model is designed for **risk ranking and prioritization**, not definitive churn classification.

---

## Business Problem
Retention teams operate with limited budgets and cannot contact all customers.  
The key question addressed is:

> **Which customers exhibit the highest risk of disengagement and should be prioritized for proactive retention efforts?**

This project approaches the problem as a **ranking task**, enabling targeted outreach to a small, high-risk subset of customers rather than blanket intervention.

---

## Data Structure
The project uses **two related datasets**:

### 1. Transaction / Interaction Data
- One row per customer interaction or snapshot
- Contains all **model features**, including:
  - Delivery experience
  - Engagement behavior
  - Spend and discount information
  - Customer ratings

This dataset represents information **available at the time a retention decision is made**.

### 2. Customer-Level Outcome Data
- Contains a customer-level indicator of return behavior
- Used **exclusively as the outcome label**
- Never used as a model feature

The two datasets are merged **only for model training and evaluation**, with strict separation between features and labels to avoid leakage.

---

## Target Definition
A direct churn label was not available. Instead, retention risk is approximated using a **behavioral disengagement proxy** derived from customer interaction patterns.

As a result:
- The model estimates **relative disengagement risk**
- Outputs are intended for **prioritization**, not causal or absolute churn prediction

This framing reflects common real-world constraints where explicit churn outcomes are unavailable or delayed.

---

## Methodology

### 1. Feature Engineering
Features were engineered to capture:
- **Customer experience quality** (delivery delays, ratings)
- **Engagement intensity** (session duration, pages viewed)
- **Expectation mismatch** (high spend combined with poor experience)
- **Friction signals** (inefficient or low-quality engagement)

Interaction and composite features were included to better reflect real-world dissatisfaction patterns.

All features are decision-time available, and no post-outcome information is used.

---

### 2. Train / Test Split
To simulate real deployment conditions:
- A **time-based split** was used
- Training data consists of earlier time periods
- Test data consists of later, unseen customer snapshots
- No random shuffling was performed

This ensures evaluation reflects forward-looking performance.

---

### 3. Modeling
A probabilistic classification model was trained to output a **retention risk score** for each customer.

The model is used to:
- Rank customers by disengagement risk
- Support targeted retention decisions under budget constraints

Model simplicity, stability, and interpretability were prioritized.

---

### 4. Evaluation Strategy
Because retention is a **budget-constrained decision**, evaluation focuses on ranking-based metrics rather than raw accuracy:

- **ROC AUC** for overall risk separation
- **PR AUC** for performance under class imbalance
- **Precision@K and Recall@K** to simulate targeted outreach
- **Lift vs random targeting** to quantify business value

Accuracy at a fixed threshold is reported only as a secondary diagnostic metric.

---

## Results

- **ROC AUC:** 0.91  
- **PR AUC:** 0.68  
- **Precision@15%:** 0.64  
- **Recall@15%:** 0.53  
- **Lift vs Random:** 3.6×

These results indicate that targeting only the highest-risk customers captures a large share of disengaged users while significantly outperforming random outreach.

---

## Key Insights
- Retention risk is driven by **experience mismatch**, not a single variable
- Customers with high effort or spend but poor experience are especially vulnerable
- No individual feature dominates, reinforcing the need for probabilistic ranking
- Behavioral signals can effectively support prioritization even without explicit churn labels

---

## Final Deliverable
The final output is a ranked list of customers including:
- Retention risk score
- Risk tier (high / medium / low)
- Recommended outreach priority

This output is designed to integrate directly into a customer success or retention workflow.

---

## Conclusion

Churn risk is highest among customers who demonstrate a mismatch between effort or spend and the quality of experience received. In particular, customers who spend more or engage more deeply but experience delivery delays or low satisfaction are disproportionately represented among high-risk segments. Customers with low engagement intensity or inconsistent interaction patterns also show elevated risk, while those with balanced engagement and positive experience signals tend to be more stable. These patterns support a prioritization strategy focused on customers exhibiting experience friction rather than targeting based on demographics alone.

This project demonstrates a **leakage-aware, time-consistent retention risk scoring system** built under realistic data constraints. By focusing on prioritization rather than absolute churn prediction, the model provides actionable guidance for retention teams even when explicit churn labels are unavailable.
