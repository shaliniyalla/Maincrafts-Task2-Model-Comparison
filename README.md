# House Price Prediction – Model Comparison

## Artificial Intelligence & Machine Learning Internship – Task 2

### Project Overview
This project focuses on building and comparing multiple machine learning regression models to predict house prices using the California Housing Dataset.

### Objectives
- Prepare and explore the dataset.
- Apply feature scaling using StandardScaler.
- Train multiple regression models.
- Evaluate model performance using MAE, RMSE and R² Score.
- Compare models and select the best-performing model.

### Technologies Used
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Joblib

### Models Implemented
1. Linear Regression
2. Ridge Regression
3. Decision Tree Regressor (max_depth=5)

### Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Decision Tree | 0.5223 | 0.7242 | 0.5997 |
| Ridge Regression | 0.5332 | 0.7456 | 0.5758 |
| Linear Regression | 0.5332 | 0.7456 | 0.5758 |

### Best Model
Decision Tree Regressor achieved the lowest RMSE and highest R² Score among the three models.

### Project Files
- `AI_ML_Task2_Model_Comparison.ipynb` – Complete implementation and evaluation.
- `best_house_price_model.pkl` – Saved best model and scaler.
- `AI_ML_Task2_Final_Internship_Report.pdf` – Project report.

### Conclusion
The project demonstrates data preprocessing, feature scaling, regression model training, performance evaluation and model selection using Python and Scikit-learn.
