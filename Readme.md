# Machine Learning Classification Projects

This repository contains three machine learning classification projects using **Random Forest** and **Naive Bayes**. Each project involves training models, evaluating performance, and visualizing results.

---

## 📂 Projects

### 1) 🍄 Mushroom Edibility Prediction — Random Forest (Classification)

**Scenario:**
Build a model to classify mushrooms as **edible** or **poisonous**.

**Approach:**

* Preprocess categorical features using encoding.
* Train a **Random Forest Classifier**.
* Evaluate performance.

**Evaluation Metrics:**

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix
* Feature Importance (visualized)

---

### 2) 💳 Credit Default Prediction — Random Forest (Classification)

**Scenario:**
Predict whether a credit card client will default on their payment next month.


**Approach:**

* Handle categorical and numerical features.
* Train a **Random Forest Classifier**.
* Compare model performance with baseline.

**Evaluation Metrics:**

* Accuracy
* AUC (Area Under ROC Curve)
* Feature Importance Visualization

---

### 3) 🚢 Titanic Survival Prediction — Naive Bayes (Classification)

**Scenario:**
Predict passenger survival during the Titanic disaster.


**Approach:**

* Handle missing values (Age, Cabin, Embarked).
* Encode categorical features (Sex, Embarked, etc.).
* Train a **Gaussian Naive Bayes Classifier**.

**Evaluation Metrics:**

* Accuracy
* Classification Report (Precision, Recall, F1-score)
* Confusion Matrix

---

## 📊 Tools & Libraries

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn

---

## 📌 Results & Insights

* **Mushrooms:** Feature importance shows certain characteristics (e.g., odor, spore print color) are strong predictors of edibility.
* **Credit Default:** Model highlights key risk factors like bill statement amounts and past payment history.
* **Titanic:** Gender, passenger class, and family size strongly influenced survival predictions.

---


