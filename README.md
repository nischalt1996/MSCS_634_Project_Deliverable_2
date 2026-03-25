# MSCS_634_ProjectDeliverable_2

## Overview
This project focuses on regression modeling and performance evaluation 
using the Online Retail dataset. The goal was to predict the TotalPrice of 
transactions using multiple regression techniques and evaluate their 
performance using different metrics.

---

## Dataset Summary
The dataset contains transactional retail data with features such as 
Quantity, Price, Customer_ID, date-related features (Year, Month, Day), 
and Country information.

A new feature was created:
- TotalPrice = Quantity × Price

- Number of records: 500+  
- Number of features after preprocessing: 40  

---

## Modeling Process

### Feature Engineering
- Created TotalPrice from Quantity and Price  
- Extracted Year, Month, Day from date  
- Applied one-hot encoding for Country  

### Data Preparation
- Cleaned dataset and removed inconsistencies  
- Split data into training and testing sets (80/20)  

### Data Leakage Issue
Initially, Polynomial Regression produced a perfect R² score of 1.0. 
However, this was due to data leakage.

The target variable TotalPrice was directly derived from Quantity and 
Price, and both of these features were included in the input features. 
Because of this, the model was able to perfectly predict the target 
without learning any real relationships.

To fix this:
- Removed Quantity and Price from features  
- Re-trained all models  

This step was important to ensure valid and realistic results.

---

## Models Implemented
- Linear Regression  
- Polynomial Regression (Degree 2)  
- Ridge Regression  
- Lasso Regression  

---

## Model Evaluation

### Metrics Used
- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  
- Root Mean Squared Error (RMSE)  
- R² Score  

### Results

| Model | MAE | MSE | RMSE | R² |
|------|-----|-----|------|-----|
| Linear Regression | 19.25 | 6471.97 | 80.45 | 0.0076 |
| Polynomial Regression | 19.23 | 6436.92 | 80.23 | 0.0130 |
| Ridge Regression | 19.25 | 6471.99 | 80.45 | 0.0076 |
| Lasso Regression | 19.29 | 6483.13 | 80.52 | 0.0059 |

---

## Cross Validation
Polynomial Regression achieved a cross-validation R² score of 
approximately 0.0065, which is close to its test performance. This 
indicates that the model is stable and not overfitting.

---

## Key Insights
- Polynomial Regression performed slightly better than other models  
- All models have very low R² scores, indicating weak predictive power  
- RMSE values are similar across all models  
- Regularization (Ridge and Lasso) did not significantly improve 
performance  
- The dataset does not contain strong predictors for TotalPrice  

---

## Challenges Faced
- Data leakage due to derived features  
- Misleading initial results (R² = 1.0)  
- Re-running models after fixing features  
- Managing feature expansion in Polynomial Regression  

---

## Conclusion
This project highlights the importance of proper feature selection and 
validation in regression modeling. Although multiple models were tested, 
none showed strong predictive performance. Identifying and correcting data 
leakage was a key step in ensuring valid results.

---

## How to Run
1. Open the Jupyter Notebook  
2. Run all cells in order  
3. View outputs and visualizations
