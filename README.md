# 🏥 Healthcare Patient Risk Analysis

## 📌 Overview

This project focuses on analyzing healthcare patient data to predict test results and generate AI-based medical recommendations.
It demonstrates a complete machine learning pipeline including data preprocessing, exploratory data analysis (EDA), model building, anomaly detection, and AI-style recommendation generation.

---

## 🎯 Objectives

* Perform data cleaning and exploratory data analysis
* Build machine learning models to predict patient test results
* Detect anomalies in billing data
* Generate AI-based doctor recommendations

---

## 📂 Dataset Description

The dataset contains healthcare-related information of patients, including demographic details, medical conditions, hospital data, and billing information.

### Key Attributes

* Name – Patient name (removed during preprocessing)
* Age – Age of the patient
* Gender – Male/Female
* Blood Type – Patient's blood group
* Medical Condition – Disease or health condition
* Date of Admission – Hospital admission date
* Doctor – Attending doctor (removed during preprocessing)
* Hospital – Hospital name (removed during preprocessing)
* Insurance Provider – Insurance details
* Billing Amount – Cost of treatment
* Room Number – Assigned hospital room
* Admission Type – Type of admission
* Discharge Date – Discharge date (removed during preprocessing)
* Medication – Prescribed medication
* Test Results – Target variable (Normal, Abnormal, Inconclusive)

---

## 🧹 Data Preprocessing

* Removed irrelevant columns (Name, Doctor, Hospital, dates)
* Checked and removed duplicate records
* Verified absence of missing values
* Encoded categorical features using Label Encoding
* Performed outlier detection using IQR method

---

## 📊 Task 1: Exploratory Data Analysis

* Analyzed distributions of Age, Billing Amount, and Room Number
* Visualized frequency of:

  * Medical Condition
  * Admission Type
  * Medication
* Observed that the dataset is well-balanced with no major outliers

---

## 🤖 Task 2: Supervised Learning

### Model Comparison

The following models were implemented:

* Logistic Regression
* Random Forest
* Bagging Classifier

Logistic Regression performed poorly due to lack of linear relationships.
Random Forest and Bagging performed better.

### Final Model Selection

Bagging Classifier was selected as the final model as it achieved the highest accuracy.

### Performance

* Accuracy ≈ 43% (above random baseline for 3-class classification)
* Evaluated using:

  * Classification Report
  * Confusion Matrix

### Insight

The moderate accuracy indicates overlapping patterns in the dataset, making classification challenging.

---

## ⚠️ Task 3: Anomaly Detection

### Methodology

Used Interquartile Range (IQR) method to detect anomalies in billing amounts.

### Result

No significant anomalies were detected.

### Interpretation

This indicates that billing values are consistently distributed without extreme deviations.

---

## 🧠 Task 4: AI Doctor Recommendation

### Objective

Generate doctor-style recommendations based on predicted results and patient attributes.

### Methodology

A rule-based system was implemented to simulate AI-generated recommendations using:

* Predicted test result
* Age
* Medical condition
* Medication

### Sample Output

Predicted Result: Abnormal

Doctor’s Recommendation:
Patient shows abnormal results related to Obesity. Immediate medical attention is recommended. Continue prescribed medication and consult a specialist.

### Insight

This demonstrates how machine learning predictions can be transformed into actionable healthcare advice.

---

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## ▶️ How to Run

1. Clone the repository:
git clone https://github.com/harshini-1121/Healthcare-Patient-Risk-Analysis.git

2. Navigate to the project folder:
cd Healthcare-Patient-Risk-Analysis

3. Install dependencies:
pip install -r requirements.txt

4. Open the notebook:
analysis.ipynb

5. Run all cells


## 📌 Conclusion

This project demonstrates a complete end-to-end machine learning workflow in healthcare analytics.
It shows how predictive models can be combined with rule-based logic to generate meaningful recommendations.

---

## 🚀 Future Improvements

* Improve model accuracy using advanced feature engineering
* Apply hyperparameter tuning in depth
* Deploy the system using Streamlit or Flask
* Integrate real LLM-based recommendation systems
