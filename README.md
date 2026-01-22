# ❤️ Heart Disease Prediction

## 📌 Overview

This project focuses on **predicting the likelihood of heart disease** using machine learning techniques applied to the **UCI Heart Disease Dataset**. The goal is to analyze clinical data, identify the most influential features, and build accurate predictive models that can assist in early diagnosis and decision support.

The project covers the **full data science pipeline**: data preprocessing, feature selection, clustering, model training, evaluation, and deployment using **Streamlit**.

---

## 🧠 Motivation

Heart disease is one of the leading causes of death worldwide. Early detection can significantly improve patient outcomes. This project demonstrates how **data-driven approaches** and **machine learning models** can help uncover hidden patterns in medical data and support healthcare professionals.

---

## 📂 Project Structure

```
heart-disease-prediction/
│── data/              # Raw & processed datasets
│── notebooks/         # Step-by-step Jupyter/Colab notebooks
│── models/            # Saved trained models (.pkl files)
│── results/           # Evaluation metrics, plots, and figures
│── app.py             # Streamlit app for deployment
│── requirements.txt   # Python dependencies
│── README.md          # Project documentation
│── .gitignore         # Ignored files
```

---

## 📊 Dataset Information

* **Source:** UCI Machine Learning Repository
  [https://archive.ics.uci.edu/dataset/45/heart+disease](https://archive.ics.uci.edu/dataset/45/heart+disease)
* **Number of Records:** 303 patients
* **Number of Features:** 13 clinical attributes
* **Target Variable:** Presence of heart disease (Binary Classification: 0 = No, 1 = Yes)

### 🔑 Key Features

* `age` – Age of the patient
* `sex` – Gender (1 = male, 0 = female)
* `cp` – Chest pain type
* `trestbps` – Resting blood pressure
* `chol` – Serum cholesterol
* `thalach` – Maximum heart rate achieved
* `exang` – Exercise-induced angina
* `oldpeak` – ST depression induced by exercise
* `slope` – Slope of the peak exercise ST segment
* `ca` – Number of major vessels
* `thal` – Thalassemia

---

## 🔬 Methodology

### 1️⃣ Data Preprocessing

* Handling missing and inconsistent values
* Encoding categorical variables (One-Hot Encoding)
* Feature scaling using StandardScaler

### 2️⃣ Feature Selection

To identify the most important predictors, multiple techniques were applied:

* **Random Forest Feature Importance**
* **Recursive Feature Elimination (RFE)**
* **Chi-Square Test**

### 3️⃣ Selected Key Predictors

```
thalach, oldpeak, slope, thal, ca, exang, cp
```

### 4️⃣ Modeling

Supervised learning models:

* Logistic Regression
* Random Forest Classifier
* Support Vector Machine (SVM)

Unsupervised learning:

* K-Means Clustering
* Hierarchical Clustering

### 5️⃣ Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* ROC-AUC Curve

---

## 📈 Results & Insights

* **Best Performing Model:** ✅ Random Forest Classifier
* The model achieved strong performance across all evaluation metrics.
* Feature selection significantly improved model accuracy and interpretability.

---

## 🚀 Deployment

The project includes a **Streamlit web application** that allows users to:

* Input patient clinical data
* Receive real-time heart disease prediction
* Visualize results in an interactive interface

To run the app locally:

```bash
pip install -r requirements.txt
streamlit run app.py
```

---

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Streamlit
* Jupyter Notebook

---

## 👤 Author

**Yasmen Ramadan**
Machine Learning & Data Science Enthusiast

📧 Email: [yasmin18ramadan@gmail.com](mailto:yasmin18ramadan@gmail.com)
🐙 GitHub: [https://github.com/Yasmmiinaah](https://github.com/Yasmmiinaah)
🔗 LinkedIn: [https://www.linkedin.com/in/yasmenramadan/](https://www.linkedin.com/in/yasmenramadan/)

---

## ⭐ Acknowledgments

* UCI Machine Learning Repository
* Open-source Python community

---

## 📌 Notes

This project is intended for **educational and research purposes only** and should not be used as a substitute for professional medical diagnosis.
