# Public-Health-Indicators-Logistic-Regression
Public Health Classification using Logistic Regression and Machine Learning
# 🏥 Public Health Indicators Classification using Logistic Regression

## 📌 Project Overview

This project focuses on classifying public health conditions using Machine Learning, specifically **Logistic Regression**.

The objective is to analyze different public health indicators and predict health status based on factors such as life expectancy, mortality rates, immunization, healthcare accessibility, and other health-related indicators.

The project uses Python for data preprocessing, exploratory data analysis, visualization, model training, and evaluation.

## 🎯 Objectives

- Analyze public health indicators.
- Perform Exploratory Data Analysis (EDA).
- Understand relationships between health indicators.
- Build a Logistic Regression classification model.
- Evaluate model performance using different metrics.
- Optimize model parameters using GridSearchCV.
- Predict health status using new data.

## 📂 Dataset Information

- **Dataset:** Public Health Indicators
- **Records:** 10,000
- **Features:** 23 columns
- **Format:** CSV
- **Data Type:** Synthetic practice data (not official health observations).

### Important Features

| Feature | Description |
|---|---|
| Country | Country name |
| Year | Observation year |
| Population | Population size |
| Life Expectancy | Expected lifespan |
| Adult Mortality Rate | Adult mortality indicator |
| Infant Mortality Rate | Infant mortality indicator |
| Immunization Rate | Immunization coverage |
| Vaccination Coverage | Vaccination percentage |
| Healthcare Access | Healthcare accessibility |
| Health Expenditure | Healthcare spending |
| Physicians per 1000 | Physician availability |
| Hospital Beds per 1000 | Hospital bed availability |
| Clean Water Access | Access to clean water |
| Sanitation Access | Sanitation facilities |
| Health Status | Target variable |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Loading
- Imported dataset using Pandas.
- Checked dataset structure and dimensions.
- Inspected data types.

### 2. Data Cleaning
- Checked missing values.
- Handled missing values using Mean and Median.
- Checked duplicate records.
- Performed data preprocessing.

### 3. Exploratory Data Analysis (EDA)

Performed different visualizations:

- Histogram
- Bar Chart
- Count Plot
- Box Plot
- Violin Plot
- Heatmap
- Scatter Plot
- Pair Plot
- Radar Chart
- KDE Plot

### 4. Data Preprocessing

- Separated independent and dependent variables.
- Applied One-Hot Encoding.
- Split data into training and testing sets.
- Used an 80:20 train-test split.

### 5. Model Building

Algorithm used:

**Logistic Regression**

The model was trained to classify public health status into two classes:

- Class 0
- Class 1

### 6. Model Evaluation

Evaluation metrics:

- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Confusion Matrix
- ROC Curve
- AUC Score

### 7. Hyperparameter Tuning

Used GridSearchCV with:

- Regularization Parameter (C)
- L1 Regularization
- L2 Regularization
- Liblinear Solver
- 5-Fold Stratified Cross-Validation

## 📊 Model Performance

### Initial Logistic Regression Model

| Metric | Result |
|---|---:|
| Accuracy | 99.25% |
| Training Data | 80% |
| Testing Data | 20% |

### Hyperparameter Tuning

| Parameter | Best Value |
|---|---|
| C | 0.1 |
| Penalty | L1 |
| Solver | Liblinear |
| Cross-Validation | 5-Fold |
| Best CV Accuracy | 99.76% |

**Note:** These results are from synthetic practice data and should not be interpreted as real-world public health prediction performance.

## 📈 Key Learnings

Through this project, I learned:

- Data Cleaning and Preprocessing.
- Exploratory Data Analysis.
- Data Visualization.
- Logistic Regression Classification.
- Model Evaluation Techniques.
- Confusion Matrix Interpretation.
- ROC-AUC Analysis.
- Cross-Validation.
- Hyperparameter Tuning using GridSearchCV.
- Making predictions on new data.

## 📁 Repository Structure

```text
Public-Health-Indicators-Logistic-Regression/
│
├── Health indicators final (3).ipynb
├── public_health_indicators_10000_rows(2).csv
└── README.md
```

## 🚀 Future Improvements

- Experiment with other classification algorithms.
- Compare Logistic Regression with SVM, Random Forest and KNN.
- Improve model generalization.
- Perform feature selection.
- Test the model on real-world validated datasets.

## 👨‍💻 Author

**Amit Mukesh Chache**

Aspiring Data Scientist | Machine Learning Enthusiast

Interested in Data Science, Machine Learning, Python, and Data Analytics.

---

⭐ If you find this project interesting, feel free to explore the repository!
