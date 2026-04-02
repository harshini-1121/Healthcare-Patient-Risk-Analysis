# 🏥 Healthcare Patient Risk Analysis

## 📌 Overview

This project focuses on analyzing healthcare data to predict patient test results and generate AI-based medical recommendations. The system combines data preprocessing, machine learning, anomaly detection, and rule-based AI logic to simulate real-world healthcare decision support.

---

## 🎯 Objectives

* Perform data cleaning and exploratory data analysis (EDA)
* Build machine learning models to predict patient test results
* Detect anomalies in billing data
* Generate AI-based doctor recommendations

---
## 📂 Dataset Description

The dataset contains healthcare-related information of patients, including demographic details, medical conditions, hospital information, and billing data.

### Key Attributes

- Name – Patient name (removed during preprocessing)
- Age – Age of the patient
- Blood Type – Patient's blood group
- Medical Condition – Disease or health condition (e.g., Diabetes, Cancer)
- Date of Admission – Hospital admission date
- Doctor – Attending doctor (removed during preprocessing)
- Hospital – Hospital name (removed during preprocessing)
- Insurance Provider – Insurance details
- Billing Amount – Cost of treatment
- Room Number – Assigned hospital room
- Admission Type – Type of admission (Emergency, Urgent, Elective)
- Discharge Date – Discharge date (removed during preprocessing)
- Medication – Prescribed medication
- Test Results – Target variable (Normal, Abnormal, Inconclusive)

## 🧹 Data Preprocessing

- Removed irrelevant columns such as Name, Doctor, Hospital, and dates
- Handled categorical variables using Label Encoding
- Checked for duplicates and removed them
- Verified absence of missing values
- Performed outlier detection using IQR method

## 📊 Task 1: Exploratory Data Analysis

* Analyzed distributions of Age, Billing Amount, and Room Number
* Visualized frequency of medical conditions, admission types, and medications
* Identified patterns and data consistency

---

## 🤖 Task 2: Supervised Learning

* Implemented multiple models:

  * Logistic Regression
  * Random Forest
  * Bagging Classifier
* Compared performance and selected **Bagging Classifier** as final model
* Achieved ~43% accuracy (better than random baseline for 3-class problem)
* Evaluated using classification report and confusion matrix

---

## ⚠️ Task 3: Anomaly Detection

* Used IQR method to detect unusual billing values
* No significant anomalies found
* Indicates stable and consistent billing distribution

---

## 🧠 Task 4: AI Doctor Recommendation

* Built a rule-based system to generate doctor-style advice
* Combined:

  * Predicted results
  * Patient age
  * Medical condition
  * Medication
* Produced human-readable healthcare recommendations

---

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies:

   ```
   pip install -r requirements.txt
   ```
3. Open `analysis.ipynb` in Jupyter/VS Code
4. Run all cells

---

## 📌 Conclusion

This project demonstrates an end-to-end machine learning pipeline for healthcare analytics, including prediction, anomaly detection, and AI-based recommendation generation.

---

## 🚀 Future Improvements

* Improve model accuracy with advanced feature engineering
* Deploy as a web application (Streamlit/Flask)
* Integrate real LLM-based recommendations
