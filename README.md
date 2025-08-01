# Fraud Detection Using Machine Learning

This project builds a fraud detection system using a real-world financial transaction dataset (6M+ rows). The goal is to accurately classify transactions as fraudulent or legitimate using machine learning techniques.


## Project Highlights

- Cleaned and preprocessed 6.3M+ transaction records
- Applied one-hot encoding and feature scaling
- Built an XGBoost classifier for fraud detection
- Achieved ROC-AUC score of **0.9712**
- Visualized ROC curve and feature importance
- Provided business insights and prevention strategies

## Tech Stack

- Python (Jupyter Notebook)
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn


## Business Insights (Summary)

- Most fraudulent transactions are of type `TRANSFER` or `CASH_OUT`
- Fraudsters often empty the account completely (`newbalanceOrig = 0`)
- Destination accounts with no previous balance are suspicious
- Large amount transfers from accounts with low balance are risky

### Suggested Prevention Strategies

- Auto-flag transfers to new/zero balance accounts
- Set daily transfer limits
- Add confirmation for high-value transactions
- Monitor patterns like TRANSFER followed by CASH-OUT

## Files Included

| File Name                              | Description                     |
|----------------------------------------|---------------------------------|
| `AkarshanDhyani_FraudDetection.ipynb`  | Full Jupyter Notebook           |
| `Data Dictionary.txt`                  | Column explanations             |
| `README.md`                            | This file                       |


## Dataset Info

The original dataset contains **6,362,620** simulated financial transactions with labels for fraud detection.

**Note**: The full dataset (`Fraud.csv`) is **not shared in this repo** due to privacy and size limitations. It was provided privately by Accredian for assignment use.

**To run the notebook**:  
Please download the dataset from the original Accredian source or use any transaction dataset with the same column structure.


##  Author

**Akarshan Dhyani**  
 July 2025  
(https://github.com/akarshandhyani) 

