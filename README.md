
# California Housing Price Prediction Using Regression

## 1. Project Overview
This project focuses on predicting median house prices in California using supervised machine learning regression techniques.

The California Housing dataset from Scikit-learn is used to train and evaluate different regression algorithms.

## 2. Objective
The main objective is to understand and implement regression techniques and compare their performance using different evaluation metrics.

## 3. Dataset
- **Dataset Name:** California Housing Dataset
- **Source:** Scikit-learn
- **Total Records:** 20,640
- **Number of Features:** 8
- **Target Variable:** MedHouseVal

## 4. Technologies and Libraries Used
- Python
- Jupyter Notebook / Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Data Preprocessing
The following preprocessing steps were performed:
- Loaded the California Housing dataset.
- Converted the dataset into a Pandas DataFrame.
- Checked for missing values.
- Handled missing values using median imputation.
- Split the dataset into 80% training data and 20% testing data.
- Applied feature scaling using StandardScaler.

## 6. Regression Algorithms Implemented
The following five regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regressor (SVR)

## 7. Model Evaluation
The models were evaluated using the following metrics:

- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **Mean Absolute Error (MAE):** Measures the average absolute prediction error.
- **R-squared Score (R²):** Measures how well the model explains variations in house prices.

## 8. Results and Comparison
The performance of all five regression algorithms was compared using MSE, MAE and R² scores.

The best-performing and worst-performing algorithms were identified based on the evaluation results generated in the Jupyter Notebook.

## 9. Project File Structure

```text
California-Housing-Regression/
│
├── California_Housing_Regression.ipynb
│
└── README.md
```

## 10. Conclusion
This project demonstrates the implementation of five supervised machine learning regression algorithms for California house price prediction.

The models were trained, tested and compared using different evaluation metrics to understand their performance and identify the most suitable regression algorithm.

## 11. Author
Machine Learning Regression Assignment
