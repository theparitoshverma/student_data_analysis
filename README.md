# 📊 Student Performance Analysis (EDA)

## 📌 Project Overview
This project analyzes **student performance data** to understand the factors influencing academic success (Final Grade: `G3`).  
Using **Exploratory Data Analysis (EDA)** techniques, we identify correlations between study habits, demographics, lifestyle choices, and grades.  

The project also includes a **simple predictive model** (Linear Regression) to estimate student performance.

---

## 🎯 Objectives
- Perform **data cleaning** and preprocessing.  
- Explore **univariate & bivariate distributions** of key features.  
- Visualize **relationships** between study time, absences, failures, and final grades.  
- Analyze the impact of **lifestyle & parental factors** on academic success.  
- Build a **basic prediction model** for student grades.  

---

## 📂 Dataset
- **File**: `student-por.csv`  
- **Target Variable**: `G3` (Final Grade)  
- **Features** include:
  - **Demographics**: Age, Gender, Address (urban/rural)  
  - **Parental Info**: Education level, Job  
  - **Study Habits**: Study time, Failures, Absences  
  - **Lifestyle**: Free time, Going out, Alcohol consumption  
  - **School Support**: Internet access, Paid classes, Family support  

---

## 🛠️ Tech Stack
- **Python**  
- Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`  
- Notebook: Jupyter / Google Colab  

---

## 📊 Analysis Performed
1. **Data Cleaning**
   - Checked missing values & duplicates  
   - Encoded categorical variables (`yes/no → 1/0`, label encoding)  

2. **Univariate Analysis**
   - Histograms & value counts for numeric and categorical variables  

3. **Bivariate Analysis**
   - Boxplots & scatterplots of studytime, absences, failures vs `G3`  
   - Comparison of grades across gender, internet access, parental education  

4. **Correlation Analysis**
   - Correlation heatmap  
   - Identified features most related to `G3` (e.g., `G1`, `G2`, study time)  

5. **Predictive Modeling (Optional)**
   - Linear Regression to predict `G3`  
   - Evaluated with RMSE and R² score  

---

## 📌 Key Insights
- **Prior grades (G1 & G2)** are the strongest predictors of final grade (G3).  
- **Study time** positively influences grades, while **absences & failures** negatively affect them.  
- **Lifestyle factors** (alcohol, going out) shows a negative correlation with performance.  
- **Parental education & support** play a role in better academic outcomes.  

---
