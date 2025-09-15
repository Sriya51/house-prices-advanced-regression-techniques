# house-prices-advanced-regression-techniques
# 🏡 House Prices Prediction - Task 1

This repository contains my **Task 1** submission for predicting house prices using Linear Regression.

## 📂 Files in this repo
- `Task1 (1).ipynb` → Jupyter Notebook with code  
- `train.csv` → Training dataset  
- `test.csv` → Test dataset  
- `sample_submission.csv` → Example submission format  
- `data_description.txt` → Explanation of dataset features  

## 📊 Task Description
Implement a linear regression model to predict the prices of houses based on:
- Square footage (`GrLivArea`)
- Number of bedrooms (`BedroomAbvGr`)
- Number of bathrooms (`FullBath`)

## ⚙️ Steps in the Notebook
1. Data loading and preprocessing  
2. Feature selection (`GrLivArea`, `BedroomAbvGr`, `FullBath`)  
3. Train/test split  
4. Model training with **Linear Regression**  
5. Model evaluation (MAE, RMSE, R²)  
6. Predictions and submission file creation  

## ✅ Results
- **MAE:** ~35,788  
- **RMSE:** ~52,976  
- **R² Score:** ~0.63  

Sample predictions:

| Actual   | Predicted |
|----------|-----------|
| 154,500  | 113,411   |
| 325,000  | 305,082   |
| 115,000  | 135,905   |
| 159,000  | 205,425   |
| 315,500  | 227,503   |

## 🚀 How to Run
1. Clone this repo  
   ```bash
   git clone https://github.com/YourUsername/house-prices-advanced-regression-techniques.git
