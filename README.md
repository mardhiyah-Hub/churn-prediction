
# 📊 Telecom Customer Churn Prediction

## 📌 Project Overview
This project focuses on predicting customer churn for a telecommunications company (SyriaTel). 
Customer churn occurs when customers stop using a company's services. Predicting churn helps businesses:
- Improve customer retention
- Reduce revenue loss
- Target high-risk customers proactively

This notebook explores the dataset, performs data analysis, and builds machine learning models to predict whether a customer will churn.

---

## 📂 Dataset Information
The dataset contains 3333 customer records and 21 features.

### Key Feature Categories
- Customer service usage
- Call minutes and charges (day, evening, night, international)
- Voicemail usage
- International plan subscription
- Customer service calls
- Churn status (Target variable)

### Target Variable
- **churn** → Binary classification
    - True = Customer leaves
    - False = Customer stays

---

## 🔍 Project Workflow

### 1️⃣ Data Exploration
- Checked missing values
- Explored distributions
- Examined churn patterns
- Identified key predictive features

### 2️⃣ Data Preprocessing
- Feature encoding
- Data cleaning
- Train-test split

### 3️⃣ Machine Learning Models
The following models were trained and evaluated:
- Logistic Regression
- Decision Tree
- Random Forest

### 4️⃣ Model Evaluation
Models were compared using classification metrics such as:
- Accuracy
- Precision
- Recall
- Confusion Matrix

---

## 📈 Key Insights
- High customer service call frequency is strongly associated with churn
- Customers with international plans show different churn behavior
- Usage patterns (minutes and charges) help predict churn risk

---

## 🧠 Business Value
This model helps telecom companies:
✔ Identify customers likely to leave  
✔ Improve retention strategies  
✔ Reduce customer acquisition costs  
✔ Increase long-term profitability  

---

## ⚙️ How to Run the Project
1. Install required libraries:
```
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Open the Jupyter Notebook:
```
project.ipynb
```

3. Run all cells to reproduce results.

---

## 📌 Future Improvements
- Hyperparameter tuning
- Feature engineering
- Model deployment
- Real-time prediction dashboard

---

## 👤 Author
Data Analysis / Machine Learning Project
