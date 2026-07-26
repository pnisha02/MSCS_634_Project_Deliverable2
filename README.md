# MSCS 634 Project Deliverable 2

## Regression Modeling and Performance Evaluation

**Student:** Nisha  
**Course:** Advanced Big Data and Data Mining (MSCS-634-B01) – Second Bi-term  
**Dataset:** IBM Telco Customer Churn

## Project Overview

This project continues the analysis completed in Project Deliverable 1. The cleaned IBM Telco Customer Churn dataset contains 7,043 customer records and 21 original attributes.

Because `Churn` is categorical, this regression analysis uses `MonthlyCharges` as the continuous target variable. The project includes feature engineering, data preprocessing, three regression models, performance evaluation, five-fold cross-validation, and model comparison visualizations.

## Deliverable 1 Improvements

The instructor’s feedback from Deliverable 1 was incorporated into this phase:

- Exactly 11 blank `TotalCharges` values were replaced with the median.
- No duplicate records were found, so 0 duplicates were removed.
- Potential outliers were retained because they represented plausible long-term or high-service customers.
- Additional visualizations were created to examine churn by payment method and internet service type.

## Dataset

The IBM Telco Customer Churn dataset contains customer information related to:

- Demographics
- Tenure
- Phone and internet services
- Streaming services
- Contract types
- Payment methods
- Monthly charges
- Total charges
- Churn status

The cleaned dataset from Deliverable 1 was used for this analysis.

## Regression Target

The target variable is:

`MonthlyCharges`

This variable represents the amount billed to each customer every month.

The following columns were excluded from the predictors:

- `customerID` because it is only an identifier.
- `MonthlyCharges` because it is the target variable.
- `TotalCharges` because it is calculated largely from monthly charges and tenure, which could cause data leakage.

## Feature Engineering

The following new features were created:

- `ServiceCount`: Number of optional services used by the customer.
- `HasInternet`: Whether the customer has internet service.
- `HasStreaming`: Whether the customer uses streaming TV or movies.
- `IsAutoPay`: Whether the customer uses automatic payments.
- `TenureGroup`: Groups customers according to the length of their relationship with the company.

Categorical features were converted using one-hot encoding. Numerical features were processed using median imputation and standardization when required.

## Regression Models

Three regression models were developed and compared:

1. Multiple Linear Regression
2. Ridge Regression
3. Random Forest Regression

## Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)
- Five-fold cross-validation

Lower MAE, MSE, and RMSE values indicate better performance. A higher R² value indicates that the model explains more variation in monthly charges.

## Results

| Model | MAE | MSE | RMSE | R² | CV RMSE | CV R² |
|---|---:|---:|---:|---:|---:|---:|
| Multiple Linear Regression | 0.7893 | 1.1057 | 1.0515 | 0.9988 | 1.0225 | 0.9988 |
| Ridge Regression | 0.7926 | 1.1175 | 1.0571 | 0.9988 | 1.0265 | 0.9988 |
| Random Forest Regression | 0.8579 | 1.3084 | 1.1439 | 0.9986 | 1.1089 | 0.9986 |

## Best Model

Multiple Linear Regression performed best because it produced the lowest test RMSE of `1.0515`.

Its R² value of `0.9988` indicates that the model explained approximately 99.88% of the variation in customer monthly charges. The five-fold cross-validation results were close to the testing results, showing that the model performed consistently across different subsets of the data.

## Key Insights

- Customer service selections strongly influence monthly charges.
- Internet service type is one of the most important predictors.
- Streaming TV and streaming movies increase monthly charges.
- The number of active services is strongly related to the customer’s monthly bill.
- Multiple Linear Regression slightly outperformed Ridge and Random Forest Regression.
- Similar testing and cross-validation results suggest that the models generalize well to unseen data.

## Challenges and Solutions

### Categorical Features

Most dataset columns contained text values.

**Solution:** One-hot encoding was used to convert categorical values into numerical model inputs.

### Different Feature Scales

Numerical variables had different measurement scales.

**Solution:** Standardization was applied for Multiple Linear Regression and Ridge Regression.

### Data Leakage

`TotalCharges` is closely related to `MonthlyCharges` and tenure.

**Solution:** `TotalCharges` was excluded from the predictors to avoid giving the models information derived from the target.

### Potential Outliers

The IQR method identified unusual charge values during Deliverable 1.

**Solution:** These observations were retained because they represented reasonable customer behavior rather than data-entry errors. Removing them could exclude valid high-value or long-term customers.

### Model Generalization

A single training and testing split may not provide a reliable evaluation.

**Solution:** Five-fold cross-validation was used to evaluate performance across multiple data partitions.

## Visualizations

The project includes:

- Churn by payment method
- Churn by internet service type
- Regression model RMSE comparison
- Actual versus predicted monthly charges
- Feature importance comparison

## Project Structure

```text
MSCS_634_ProjectDeliverable_2/
├── data/
│   └── cleaned_telco_customer_churn.csv
├── outputs/
│   ├── actual_vs_predicted.png
│   ├── churn_by_internet_service.png
│   ├── churn_by_payment_method.png
│   ├── feature_importance.png
│   ├── model_comparison.png
│   ├── model_evaluation.csv
│   └── predictions.csv
├── screenshots/
├── MSCS634_Project_Deliverable2.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Download or clone the GitHub repository.

2. Open Command Prompt inside the project folder.

3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the following notebook:

   ```text
   MSCS634_Project_Deliverable2.ipynb
   ```

6. From the Jupyter Notebook menu, select:

   ```text
   Kernel → Restart Kernel and Run All Cells
   ```

7. Wait until all notebook cells finish without errors.

8. Save the completed notebook by pressing:

   ```text
   Ctrl + S
   ```

## Conclusion

This project successfully developed and evaluated three regression models using the cleaned IBM Telco Customer Churn dataset. Multiple Linear Regression achieved the best overall performance based on RMSE and R².

Feature engineering improved the dataset by summarizing customer services, internet access, streaming activity, automatic payments, and tenure groups. Cross-validation confirmed that the models performed consistently on unseen data. The results demonstrate that customer service selections are strong predictors of monthly charges.