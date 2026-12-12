# 💳 CODSOFT Task 2: Credit Card Fraud Detection

Machine learning project completed as part of my **CODSOFT Machine Learning Internship**.

## 🎯 Objective
Detect whether a credit card transaction is **fraudulent** or **genuine**.

## 📊 Dataset
- Credit Card Fraud Detection dataset (Kaggle, `creditcard.csv`)
- 284,807 transactions, of which only 492 are fraud (about 0.17%)
- Features `V1` to `V28` are anonymized (PCA), plus `Time` and `Amount`
- Target: `Class` (1 = fraud, 0 = genuine)
- Dataset link: `<paste your Kaggle dataset link here>`

> The dataset is larger than GitHub's 25 MB upload limit, so the CSV is **not** included in this repository. Download it from the Kaggle link above.

## ⚠️ Key Challenge: Imbalanced Data
Fraud is extremely rare, so accuracy alone is misleading (a model that always says "genuine" is 99.8% accurate). This project focuses on **precision, recall and F1-score** for the fraud class.

## 🧠 Approach
1. Load the data and check for missing values
2. Scale the `Amount` and `Time` columns
3. Handle the class imbalance (undersampling, oversampling or class weights)
4. Split into training and test sets
5. Train and compare three models
6. Evaluate with a confusion matrix, precision, recall and F1-score

## 🤖 Models Used
| Model | Precision (Fraud) | Recall (Fraud) | F1 (Fraud) |
|---|---|---|---|
| Logistic Regression | `<your score>` | `<your score>` | `<your score>` |
| Decision Tree | `<your score>` | `<your score>` | `<your score>` |
| Random Forest | `<your score>` | `<your score>` | `<your score>` |

## 🛠️ Tools & Libraries
Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter Notebook

## 📁 Files
```
CODSOFT_TASK2/
├── Credit Card Fraud Detection.ipynb
└── README.md
```

## ▶️ How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```
Open `Credit Card Fraud Detection.ipynb`, place `creditcard.csv` in the same folder, and choose **Kernel → Restart & Run All**.

## 👤 Author
**Sruthi**
GitHub: [sruthiayyappan96-code](https://github.com/sruthiayyappan96-code)
