# ML Projects Portfolio

A comprehensive collection of machine learning projects covering various domains including healthcare, finance, real estate, and more. Each project demonstrates different machine learning algorithms and techniques for solving real-world problems.

## 📋 Table of Contents

- [Overview](#overview)
- [Projects](#projects)
- [Technologies Used](#technologies-used)
- [Project Details](#project-details)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)

## 🎯 Overview

This repository contains 12 machine learning projects that showcase expertise in:
- **Supervised Learning**: Regression and Classification
- **Feature Engineering**: Data preprocessing, encoding, and standardization
- **Model Evaluation**: Cross-validation, accuracy metrics, and R² scores
- **Data Visualization**: Exploratory data analysis using matplotlib and seaborn

## 🚀 Projects

### 1. Calories Burnt Prediction (XGBoost)
**Algorithm**: XGBoost Regressor  
**Domain**: Health & Fitness  
**Performance**: R² Score - 99.9% (Training), 99.9% (Test)  
**Description**: Predicts calories burned during exercise based on user demographics and exercise parameters.

### 2. Car Price Prediction
**Algorithm**: Linear Regression, Lasso Regression  
**Domain**: Automotive  
**Performance**: R² Score - 42.3% (Training), 48.5% (Test)  
**Description**: Predicts car selling prices using features like year, seller type, transmission, fuel type, and owner history.

### 3. Credit Card Fraud Detection
**Algorithm**: Logistic Regression  
**Domain**: Finance & Security  
**Performance**: Accuracy - 95.3% (Training), 92.7% (Test)  
**Description**: Detects fraudulent credit card transactions. Handles imbalanced dataset using undersampling techniques.

### 4. Diabetes Prediction
**Algorithm**: Support Vector Machine (SVM)  
**Domain**: Healthcare  
**Performance**: Accuracy - 78.7% (Training), 77.3% (Test)  
**Description**: Predicts diabetes using PIMA dataset with features like glucose, blood pressure, BMI, and age. Uses data standardization for optimal performance.

### 5. Gold Price Prediction
**Algorithm**: Random Forest Regressor  
**Domain**: Finance  
**Performance**: R² Score - 98.9% (Test)  
**Description**: Predicts gold prices based on market indicators including SPX, USO, SLV, and EUR/USD exchange rates.

### 6. Heart Disease Prediction
**Algorithm**: Logistic Regression  
**Domain**: Healthcare  
**Performance**: Accuracy - 85.1% (Training), 82.0% (Test)  
**Description**: Predicts the presence of heart disease using patient medical records and diagnostic measurements.

### 7. House Price Prediction (Boston Housing)
**Algorithm**: XGBoost Regressor  
**Domain**: Real Estate  
**Performance**: R² Score - 99.9% (Training), 90.5% (Test)  
**Description**: Predicts median house prices in Boston using features like crime rate, number of rooms, accessibility, and socioeconomic factors.

### 8. Medical Insurance Cost Prediction
**Algorithm**: Linear Regression  
**Domain**: Healthcare & Insurance  
**Performance**: R² Score - 74.1% (Training), 78.3% (Test)  
**Description**: Predicts medical insurance costs based on age, BMI, number of children, smoking status, and region.

### 9. Parkinson's Disease Prediction
**Algorithm**: Support Vector Classifier (SVC)  
**Domain**: Healthcare  
**Performance**: Accuracy - 88.5% (Training), 87.2% (Test)  
**Description**: Classifies patients with Parkinson's disease using voice measurements and biomedical features. Uses StandardScaler for feature normalization.

### 10. Sonar Mine Detection
**Algorithm**: Logistic Regression  
**Domain**: Defense & Security  
**Performance**: Accuracy - 83.4% (Training), 76.2% (Test)  
**Description**: Binary classification system to distinguish between mines and rocks using sonar signal data. Uses stratified sampling for balanced class distribution.

### 11. Titanic Survival Prediction
**Algorithm**: Logistic Regression  
**Domain**: Historical Data Analysis  
**Performance**: Accuracy - 80.8% (Training), 78.2% (Test)  
**Description**: Predicts passenger survival on the Titanic using features like age, sex, class, fare, and embarkation port. Includes comprehensive data cleaning and feature engineering.

### 12. Wine Quality Prediction
**Algorithm**: Random Forest Classifier  
**Domain**: Food & Beverage  
**Performance**: Accuracy - 100% (Training), 91.6% (Test)  
**Description**: Classifies wine quality (good/bad) based on chemical properties including acidity, sugar, alcohol content, and pH levels.

## 🛠️ Technologies Used

- **Python**: Core programming language
- **NumPy**: Numerical computations
- **Pandas**: Data manipulation and analysis
- **Matplotlib**: Data visualization
- **Seaborn**: Statistical data visualization
- **Scikit-learn**: Machine learning algorithms and utilities
  - Linear Regression
  - Logistic Regression
  - Lasso Regression
  - Support Vector Machine (SVM)
  - Random Forest (Classifier & Regressor)
  - XGBoost (Classifier & Regressor)
- **XGBoost**: Gradient boosting framework
- **Statsmodels**: Statistical modeling

## 📊 Project Details

### Data Preprocessing Techniques
- Missing value handling (mean imputation, mode imputation, backward fill)
- Categorical encoding (label encoding, one-hot encoding)
- Feature scaling and standardization (StandardScaler)
- Data normalization
- Handling imbalanced datasets (undersampling)

### Model Evaluation Metrics
- **Regression**: R² Score, Mean Absolute Error (MAE), Mean Squared Error (MSE)
- **Classification**: Accuracy Score, Confusion Matrix

### Data Visualization
- Correlation heatmaps
- Distribution plots
- Count plots
- Scatter plots
- Bar plots

## 🚦 Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost statsmodels
```

### Running the Projects

1. Clone the repository:
```bash
git clone <repository-url>
cd ml-projects
```

2. Open any notebook in Jupyter Notebook or JupyterLab:
```bash
jupyter notebook
```

3. Ensure the required dataset files are in the same directory as the notebook or update the file paths accordingly.

### Required Datasets

Each notebook requires its corresponding dataset file:
- `calories.csv` & `exercise.csv` - Calories prediction
- `car.csv` - Car price prediction
- `creditcard.csv` - Fraud detection
- `diabetes.csv` - Diabetes prediction
- `gold.csv` - Gold price prediction
- `heart.csv` - Heart disease prediction
- Boston Housing dataset (loaded from UCI ML repo) - House price prediction
- `insurance.csv` - Insurance cost prediction
- `parkinsons.csv` - Parkinson's prediction
- `sonar_data.csv` - Sonar mine detection
- `Titanic-Dataset.csv` - Titanic survival prediction
- `winequality.csv` - Wine quality prediction

## 📁 Project Structure

```
ml-projects/
│
├── calories_burnt_prediction(XG_Boost).ipynb
├── car_price_prediction(linear&lasso_regression).ipynb
├── credit_card_fraud_detection(Logistic_regression).ipynb
├── Diabetics_prediction.ipynb
├── GoldPrice_Prediction(RandomForestRegressor).ipynb
├── Heart_disease_prediction(logistic_regression).ipynb
├── Housepriceprediction(XGBoost).ipynb
├── medical_insurance_cost_prediction(linear_regression).ipynb
├── parkinsons_disease_prediction(SVC).ipynb
├── sonar_mine(logistic_regression).ipynb
├── titanic_dataset(logistic_regression).ipynb
├── Wine_quality_prediction(Random_Forest).ipynb
└── README.md
```

## 📈 Key Highlights

- **Diverse Domains**: Projects span healthcare, finance, real estate, automotive, and security domains
- **Multiple Algorithms**: Demonstrates proficiency with various ML algorithms including linear models, tree-based models, and ensemble methods
- **Real-world Applications**: Each project addresses practical problems with measurable outcomes
- **Comprehensive Analysis**: Includes EDA, feature engineering, model training, and evaluation
- **Production-Ready Code**: Well-structured notebooks with clear documentation and visualization

## 🔍 Model Performance Summary

| Project | Algorithm | Metric | Training | Test |
|---------|-----------|--------|----------|------|
| Calories Prediction | XGBoost | R² Score | 99.96% | 99.89% |
| Car Price | Linear/Lasso | R² Score | 42.33% | 48.48% |
| Fraud Detection | Logistic Regression | Accuracy | 95.27% | 92.67% |
| Diabetes | SVM | Accuracy | 78.66% | 77.27% |
| Gold Price | Random Forest | R² Score | - | 98.95% |
| Heart Disease | Logistic Regression | Accuracy | 85.12% | 81.97% |
| House Price | XGBoost | R² Score | 99.99% | 90.52% |
| Insurance Cost | Linear Regression | R² Score | 74.13% | 78.30% |
| Parkinson's | SVC | Accuracy | 88.46% | 87.18% |
| Sonar Mine | Logistic Regression | Accuracy | 83.42% | 76.19% |
| Titanic | Logistic Regression | Accuracy | 80.76% | 78.21% |
| Wine Quality | Random Forest | Accuracy | 100% | 91.56% |

## 📝 Notes

- Some projects may require dataset files that are not included in this repository due to size constraints or licensing
- Datasets can be obtained from public sources like Kaggle, UCI ML Repository, or other open data platforms
- Model performance metrics are based on the specific train-test splits used in each notebook
- Some notebooks may show deprecation warnings for certain functions (e.g., `distplot`, `fillna` with method parameter) - these are non-critical and can be updated to newer API versions

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

**Abhiram Rangoon**

---

*Last Updated: 2025*

#   m l - p r o j e c t s  
 