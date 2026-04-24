# Credit-Risk-Assessment
# 💳 credit-risk-assessment-using-machine-learning

## 📌 Project Overview
This project focuses on building a **predictive machine learning model** to assess the **creditworthiness of loan applicants** using financial and personal data.

The system applies multiple classification algorithms such as:
- Logistic Regression  
- Decision Trees  
- Random Forest  
- Gradient Boosting  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  

The goal is to **predict loan default risk** and assist financial institutions in making **data-driven lending decisions**.

---

## 🎯 Objectives
- Develop a predictive model for credit risk assessment  
- Compare multiple classification algorithms  
- Improve accuracy of loan approval decisions  
- Reduce the risk of loan defaults  
- Support financial institutions with intelligent decision-making  

---

## 🧠 Key Concepts
- Credit Risk Assessment  
- Predictive Modeling  
- Classification Algorithms  
- Feature Engineering  
- Model Evaluation (Accuracy, Precision, Recall, ROC Curve)  

---

## 📊 Dataset
- Source: `loan_data.csv`  
- Contains:
  - Financial history  
  - Personal information  
  - Loan details  
- Target variable:
  - `credit.policy` →  
    - `1` = Approved  
    - `0` = Not Approved  

---

## 🛠️ Methodology

### 🔹 1. Data Collection
- Data loaded from CSV file into **Pandas DataFrame**

---

### 🔹 2. Data Preprocessing
- Handling missing values  
- Removing duplicates  
- Label Encoding (categorical → numerical)  
- Feature Scaling (normalization/standardization)  

---

### 🔹 3. Exploratory Data Analysis (EDA)
- 📊 Correlation Matrix (heatmap)  
- 📊 Loan Purpose Distribution (count plot)  
- 📊 Interest Rate Distribution (histogram + KDE)  
- 📊 Scatter plots (feature relationships)  

---

### 🔹 4. Data Sampling
- ⚖️ Under-sampling used to handle class imbalance  

---

### 🔹 5. Model Training
The following models were trained:

- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- Gradient Boosting Classifier  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  

---

## 📈 Results

| Model                     | Accuracy | Precision | Recall |
|--------------------------|----------|----------|--------|
| Logistic Regression      | 83.61%   | 93.74%   | 85.36% |
| Decision Tree            | 98.22%   | 99.40%   | 98.38% |
| Gradient Boosting        | **98.75%** | 99.35% | 99.09% |
| Random Forest            | 98.01%   | 99.34%   | 98.18% |
| Support Vector Machine   | 64.77%   | 85.76%   | 67.48% |
| K-Nearest Neighbors      | 62.58%   | 85.98%   | 63.99% |

---

## 🏆 Key Findings
- **Gradient Boosting Classifier** achieved the highest performance  
- **Random Forest** and **Decision Tree** also performed strongly  
- Ensemble models outperform traditional methods  
- SVM and KNN showed lower performance due to dataset complexity  

---

## 📊 Visualizations
- Confusion Matrix  
- ROC Curve  
- Accuracy vs K (for KNN)  
- Feature correlation heatmap  

---

## 🔍 Discussion

### ✔ Performance Insights
- Ensemble models (Gradient Boosting & Random Forest) handle complex data better  
- Logistic Regression provides strong baseline performance  
- Tree-based models capture non-linear relationships effectively  

---

### ✔ Precision & Recall Importance
- High precision → fewer false approvals  
- High recall → better detection of risky applicants  

---

## 🛠️ Technologies Used

### Programming:
- Python  

### Libraries:
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## 🔄 Project Workflow

1. Load dataset  
2. Preprocess data  
3. Perform EDA  
4. Handle imbalance  
5. Train multiple models  
6. Evaluate performance  
7. Compare results  

---

## ✅ Conclusion
This project demonstrates how **machine learning models** can effectively predict creditworthiness and improve credit risk assessment.

- Gradient Boosting and Random Forest achieved the best results  
- ML models can significantly enhance lending decisions  
- The system provides a strong foundation for real-world financial applications  

---
