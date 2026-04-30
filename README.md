# Heart Disease Prediction
### Data Mining Lab Project | Spring 2026 | BUBT

---

## 📌 Objective
To predict whether a patient has heart disease or not based on their 
health indicators, using machine learning classification algorithms.

---

## 📂 Dataset
- **Source:** Kaggle
- **File:** Heart_Disease_Prediction.csv
- **Rows:** 270 patients
- **Features:** 13 health indicators (Age, BP, Cholesterol, Max HR, etc.)
- **Target:** Heart Disease (Presence / Absence)

---

## 🔧 Project Steps
1. Data Loading
2. Basic Inspection (shape, info, describe)
3. Missing Value Analysis
4. Exploratory Data Analysis (EDA)
5. Data Visualization (Histogram, Pairplot, Heatmap, Boxplots, Pie Chart)
6. Data Preprocessing & Label Encoding
7. Train-Test Split
8. Model Training & Evaluation
9. Final Model Comparison

---

## 🤖 Models Used
| Model | Accuracy | Recall |
|---|---|---|
| Logistic Regression | 87.65% | 0.75 |
| Naive Bayes | 83.95% | 0.69 |
| Random Forest | 83.95% | 0.66 |

✅ **Best Model: Logistic Regression** — highest accuracy and recall

---

## 📊 Key Finding
From the Feature Importance analysis, **ST Depression, Thallium, 
and Chest Pain Type** are the strongest predictors of heart disease.

---

## 🛠️ Libraries Used
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn


