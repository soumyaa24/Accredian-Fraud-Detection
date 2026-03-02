# Accredian Fraud Detection Case Study

## 1. Problem Statement
The objective of this case study is to proactively detect fraud in financial transactions for a financial company. The goal is to build a robust machine learning model capable of identifying fraudulent activities within a highly imbalanced dataset and to translate these technical findings into an actionable business infrastructure and prevention plan.

## 2. Dataset Overview
- **Total Rows:** 6,362,620
- **Total Columns:** 10
- **Target Variable:** `isFraud` (Binary: 1 for fraud, 0 for legitimate)
- **Nature of Data:** Highly imbalanced, with fraudulent transactions constituting a tiny fraction (< 0.1%) of the overall volume. Types of transactions include CASH_IN, CASH_OUT, DEBIT, PAYMENT, and TRANSFER.

## 3. Data Cleaning & Preprocessing
- **Missing Values:** The original dataset is relatively clean. Handled via standard imputation pipelines where applicable.
- **Outliers:** Instead of traditional outlier removal (which could destroy the crucial fraud signals hidden in large transactions), tree-based models were utilized, which are inherently robust to extreme values in variables like `amount`.
- **Multicollinearity Handling:** Removed perfect multi-collinearity between origin/destination balances by engineering new, mathematically disjointed features (`errorBalanceOrig`, `errorBalanceDest`) and dropping the redundant highly-correlated native columns.
- **Memory Optimization:** Given the 6.3+ million rows, data types were downcast programmatically (e.g., `float64` to `float32`) to optimize memory footprint and ensure the full scope of data could be processed without aggressive, signal-losing sampling.

## 4. Model Used
- **Algorithm:** eXtreme Gradient Boosting (XGBoost) Classifier.
- **Why Chosen:** 
  - **Handling Class Imbalance:** XGBoost intrinsically scales the gradient for the positive (fraudulent) class using the `scale_pos_weight` hyperparameter.
  - **Non-Linear Boundaries:** Easily discovers non-linear, conditional relationships without extensive mathematical scaling.
  - **Robustness:** Resilient to the extreme value distributions present in fraudulent financial amounts without gradient explosion.

## 5. Model Performance
- **Metrics Used:** Primarily evaluated using the **Area Under the Precision-Recall Curve (AUC-PR)**, alongside the F1-Score and Confusion Matrix. Standard Accuracy is a misleading metric for highly imbalanced datasets.
- **Results Summary:** The ensemble model showcased strong recall, capturing the vast majority of fraudulent transactions while keeping the False Positive Rate regulated, successfully avoiding customer friction on legitimate transfers.

## 6. Key Fraud Indicators
The tree model's feature importance extraction highlighted several key variables:
1. `errorBalanceOrig`: Bookkeeping discrepancies on the sender's side (amount withdrawn but balance not fully updated).
2. `amount`: The sheer magnitude of the transaction is a heavy indicator.
3. `oldbalanceOrg`: High starting balances that are suddenly zeroed out.
4. `type`: Almost all malicious activity was structurally bound to `TRANSFER` and `CASH_OUT` operations.

## 7. Business Recommendations & Prevention Strategy
To proactively combat fraud as the company scales its infrastructure, a multi-layered hybrid approach is required:
- **Real-Time ML + Rule-Based Hybrid:** Deploy the XGBoost model as an API endpoint alongside strict hard-coded rules (e.g., "If `errorBalanceOrig` anomaly occurs, instantly deny the transaction").
- **Dynamic Transaction limits & Geo-Velocity Checks:** Implement hard stops on newly registered accounts transferring large liquid amounts instantly, especially across divergent or historically malicious IPs.
- **Adaptive Authentication (MFA):** If the ML model flags a transaction with > 70% probability but < 90%, inject deliberate customer friction via Two-Factor Authentication (OTP/SMS) rather than outright blocking, balancing security with user experience.
- **Model Retraining Strategy:** Set up a continual learning pipeline where the model is retrained monthly to adapt to concept drift as fraudsters iterate their evasion tactics.

## 8. Conclusion
By addressing multicollinearity mathematically and deploying an imbalanced-aware XGBoost architecture, this solution demonstrates a highly sensitive detection model. Translating those model signals into infrastructural checkpoints (MFA, velocity checks) ensures a proactive, logically sound, and scalable defense against financial fraud.
