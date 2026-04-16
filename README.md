# 🍷 Wine Quality Prediction using Random Forest

## 📖 Project Overview

This project focuses on predicting the quality of wine based on its physicochemical properties using a Machine Learning approach. The goal is to classify wines as **Good Quality** or **Bad Quality** based on multiple input features.

The model is built using the **Random Forest Classifier**, achieving high prediction accuracy and providing insights into key factors affecting wine quality.

---

## 📂 Dataset Information

* Total Records: **1599 rows**
* Features: **11 input variables + 1 target variable (quality)**
* No missing values in the dataset

### Key Features:

* Fixed Acidity
* Volatile Acidity
* Citric Acid
* Residual Sugar
* Chlorides
* Free Sulfur Dioxide
* Total Sulfur Dioxide
* Density
* pH
* Sulphates
* Alcohol

👉 Dataset validation confirmed **0 missing values across all columns** 

---

## 🔍 Data Analysis & Visualization

Performed Exploratory Data Analysis (EDA) using:

* Bar plots to understand feature vs quality relationship
* Count plots to observe quality distribution
* Correlation heatmap for feature relationships

### Key Insights:

* Alcohol has a **positive correlation** with wine quality
* Volatile acidity has a **negative impact** on quality
* Most wines fall in **medium quality range (5–6)**

---

## ⚙️ Data Preprocessing

* Separated features and target variable
* Converted quality into binary classification:

  * `1 → Good Quality (>=7)`
  * `0 → Bad Quality (<7)`
* Split dataset:

  * Training: 80%
  * Testing: 20%

---

## 🤖 Model Building

Used **Random Forest Classifier** for prediction.

### Steps:

* Model training using training dataset
* Prediction on test dataset
* Performance evaluation using classification metrics

---

## 📊 Model Performance

* Accuracy: **92.5%**
* Strong performance on majority class

### Classification Report Highlights:

* Precision (Class 0): 0.94
* Recall (Class 0): 0.98
* Precision (Class 1): 0.74
* Recall (Class 1): 0.54

👉 Model shows high accuracy but slightly lower recall for minority class 

---

## 📉 Confusion Matrix

* True Negatives (TN): 276
* False Positives (FP): 7
* False Negatives (FN): 17
* True Positives (TP): 20

This indicates the model performs well in identifying bad quality wine but can be improved for detecting good quality wine.

---

## 🚀 Predictive System

Built a simple prediction system where user input values are used to classify wine quality.

### Example:

Input:

```
(7.5, 0.5, 0.36, 6.1, 0.071, 17.0, 102.0, 0.9978, 3.35, 0.8, 10.5)
```

Output:

```
Good Quality Wine
```

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## 📌 Key Learnings

* End-to-end ML pipeline implementation
* Feature impact analysis using visualization
* Model evaluation using classification metrics
* Handling class imbalance challenges

---

## 🔗 Author

**Priyanka Alur**
🔗 GitHub: https://github.com/priyanka-alur

---

## ⭐ Future Improvements

* Improve recall for good quality wine
* Try advanced models (XGBoost, Gradient Boosting)
* Hyperparameter tuning
* Deploy as a web application

---
