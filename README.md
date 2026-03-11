# 💳 Credit Risk Scorecard Project

> Built by Diksha Yadav | Python | Machine Learning | Credit Risk Analysis

---

## 📌 Project Overview

This project builds a complete **Credit Risk Scorecard** using real German bank data to predict loan defaults. The scorecard assigns credit scores between 300-850 to loan applicants — exactly like real bank scoring systems used by financial institutions worldwide.

The project goes beyond standard analysis by conducting **4 unique investigations** that uncover powerful insights about credit risk factors.

---

## 🎯 Key Results

| Metric | Value |
|---|---|
| Model Accuracy | 80.5% |
| ROC-AUC Score | 0.74 |
| Low Risk Default Rate | 9.6% |
| Very High Risk Default Rate | 63.2% |
|3+ Risk Flags Combined | 66.7%+ Default Rate |
| Checking Account Spread | 37.6% vs Savings 23.5% |

---

## 📊 Analyses Conducted

### Standard EDA
- ✅ Good vs Bad Customer Distribution
- ✅ Age vs Default Rate
- ✅ Credit Amount vs Default Rate
- ✅ Loan Purpose vs Default Rate
- ✅ Employment Duration vs Default Rate

### Other Analyses
- 🔍 **Dependents vs Default** — Does family size affect default risk?
- 🔍 **Checking vs Savings Impact** — Which account predicts default better?
- 🔍 **Riskiest Combination** — What happens when risk factors combine?
- 🔍 **Perfect vs Worst Profile** — What does the safest and riskiest customer look like?

---

## 🧠 Model Building

- **Algorithm:** Logistic Regression
- **Scaling:** Standard Scaler
- **Split:** 80/20 Train Test (800 training, 200 testing)
- **Encoding:** One Hot Encoding for categorical variables
- **Feature Engineering:** 6 new features created from unique analyses
- **Scoring:** Credit scores generated between 300 and 850

---

## 💡 Key Findings

### 1. Checking Account is More Powerful Than Savings
Checking account status shows a **37.6% spread** in default rates compared to only **23.5% for savings** — making it a 60% stronger predictor of default!

### 2. Risk Combinations are Deadly
Combining just 4 risk factors creates a perfect staircase:
- 0 flags → 17% default rate
- 1 flag → 24% default rate
- 2 flags → 46.6% default rate
- 3 flags → 66.7% default rate
- 4 flags → **100% default rate!**

### 3. The Perfect vs Worst Customer
| Factor | Safe Customer | Risky Customer |
|---|---|---|
| Age | 44 years | 26 years |
| Credit Amount | €2,081 | €6,011 |
| Loan Duration | 15 months | 29 months |
| Employment | 7+ years | 1-4 years |
| Checking Account | No checking | Negative! |
| Default Rate | 0% | 50% |

### 4. Risk Band Performance
| Risk Band | Customers | Default Rate |
|---|---|---|
| Low Risk | 83 | 9.6% |
| Medium Risk | 45 | 17.8% |
| High Risk | 15 | 46.7% |
| Very High Risk | 57 | 63.2% |

---

## 🛠️ Tools Used

- **Python** — Core programming language
- **Pandas** — Data manipulation
- **Numpy** — Mathematical operations
- **Matplotlib & Seaborn** — Data visualisation
- **Scikit-learn** — Machine learning model
- **Jupyter Notebook** — Development environment

---

## 📁 Dataset

- **Source:** Hans Hofmann German Credit Dataset
- **Repository:** UCI Machine Learning Repository
- **Size:** 1000 loan applicants, 21 features
- **Distribution:** 70% good customers, 30% defaulters

---

## 🚀 How to Run This Project

1. Clone this repository
2. Install required libraries:
```
pip install pandas numpy matplotlib seaborn scikit-learn
```
3. Open `scorecard.ipynb` in Jupyter Notebook
4. Run all cells from top to bottom

---

## 📈 Business Impact

By implementing this scorecard a bank can:
- Reduce portfolio default rate from **30% to 12%**
- Save approximately **₹1.8 lakhs per ₹10 lakhs** lent
- Identify the **riskiest customer combinations** instantly
- Make faster, data driven lending decisions

---

## 👩‍💻 About Me

I am Diksha Yadav, an aspiring Credit Risk Analyst with a passion for combining financial knowledge with data science to solve real world banking problems.

📧 [dikshayadav.uk@gmail.com]
💼 [www.linkedin.com/in/diksha2910]