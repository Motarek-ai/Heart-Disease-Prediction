# ❤️ Heart Disease Prediction

## 📌 Project Overview
This project predicts the likelihood of **heart disease** in patients based on various medical features.  
The task is a **binary classification problem**, where the output indicates whether a patient is likely to have heart disease (1) or not (0).

It uses **machine learning techniques** to analyze medical data and identify the most effective model for prediction.

---

## 🧠 Models Used
The notebook experiments with multiple classification models:
- **Logistic Regression**
- **Decision Tree Classifier**
- **Gaussian Naive Bayes**

After evaluation, **Logistic Regression** achieved the highest and most stable accuracy and was selected as the **final model**.

---

## 📊 Dataset
- **File:** `heart.csv`
- **Target Column:** `target`
- **Type:** 1 = Heart Disease, 0 = No Heart Disease  
- **Number of Features:** 13

### Example Attributes:
| Feature | Description |
|----------|-------------|
| `age` | Age of the patient |
| `sex` | Gender (1 = male, 0 = female) |
| `cp` | Chest pain type |
| `trestbps` | Resting blood pressure |
| `chol` | Serum cholesterol (mg/dl) |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina (1 = yes, 0 = no) |
| `thal` | Thalassemia type |
| ... | ... |

---

## ⚙️ Steps in the Project

1. **Data Loading & Exploration**
   - Load the dataset using pandas.
   - Check for null values and data distributions.

2. **Exploratory Data Analysis (EDA)**
   - Correlation analysis using Seaborn.
   - Visualization of feature relationships with heart disease.

3. **Data Preprocessing**
   - Feature scaling using `StandardScaler`.
   - Splitting data into training and testing sets.

4. **Model Training**
   - Logistic Regression, Decision Tree, and Naive Bayes were trained using `train_test_split`.

5. **Evaluation**
   - Accuracy, Classification Report, Confusion Matrix.
   - ROC Curve and AUC Score.

---

## 🧾 Results Summary

| Model | Accuracy | AUC | Notes |
|--------|-----------|-----|-------|
| **Logistic Regression** | ⭐ Highest | ✅ Excellent | Best balance of precision and recall |
| Decision Tree | Moderate | - | Slightly overfits |
| Gaussian Naive Bayes | Lower | - | Simplistic assumptions |

**Final Model:** Logistic Regression  
**Evaluation Metrics:**
- **Accuracy:** *(from notebook output)*  
- **AUC Score:** *(from notebook output)*  
- **Classification Report:** printed in the notebook.

---


