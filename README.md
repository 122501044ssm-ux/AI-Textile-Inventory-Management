# AI-Based Smart Inventory Management and Demand Forecasting System for the Textile Industry

## 1. Project Overview

This project focuses on evaluating the impact of Artificial Intelligence-based demand forecasting on inventory management and business profitability in the textile industry.

The system uses Machine Learning techniques to predict future product demand, recommend inventory requirements, reduce potential stock shortages and support better purchasing decisions.

A Random Forest Regression model is developed using Python to analyse historical textile sales data and forecast future demand.

## 2. Project Objectives

- To analyse historical textile sales patterns.
- To predict future product demand using Artificial Intelligence.
- To improve inventory planning and stock management.
- To recommend suitable stock and reorder quantities.
- To compare traditional and AI-based forecasting methods.
- To evaluate the estimated impact on business profitability.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Model development |
| Google Colab | Model execution |
| Pandas | Data processing |
| NumPy | Numerical calculations |
| Scikit-learn | Machine Learning |
| Random Forest Regression | Demand forecasting |
| Matplotlib | Data visualization |
| GitHub | Project storage |

## 4. Machine Learning Model

**Algorithm:** Random Forest Regression

The model uses historical sales, monthly patterns, product price, promotions and previous sales information to predict future demand.

## 5. Project Workflow

1. Textile sales dataset collection.
2. Data preprocessing and preparation.
3. Machine Learning model training.
4. Demand forecasting.
5. Smart inventory recommendations.
6. Traditional and AI-based comparison.
7. Business profitability evaluation.

## 6. Dataset Description

The project uses a simulated textile sales dataset containing 48 monthly records from 2023 to 2026.

Dataset attributes:
- Date
- Month
- Price
- Promotion
- Stock
- Unit Cost
- Selling Price
- Sales

**Note:** The dataset is simulated for academic prototype development and does not represent actual company sales records.

## 7. Model Performance

The following results were obtained during model testing:

| Evaluation Metric | Traditional | Random Forest |
|---|---:|---:|
| MAE | 19.444 | 16.218 |
| RMSE | 21.967 | 20.047 |
| R² Score | -0.580 | -0.316 |

The Random Forest model achieved lower MAE and RMSE than the traditional forecasting baseline. However, both models produced negative R² scores, indicating that further improvement and validation are necessary.

## 8. Inventory Management

The system provides:
- Predicted monthly demand.
- Recommended stock levels.
- Reorder quantity.
- Safety stock calculation.
- Inventory shortage identification.

## 9. Profitability Analysis

The prototype compares traditional and AI-based inventory planning.

The simulated evaluation showed an estimated profit difference of ₹1,398, representing a 0.37% improvement under the model's assumptions.

These values are illustrative and should not be interpreted as actual business savings.

## 10. Repository Files

| File Name | Description |
|---|---|
| README.md | Project documentation |
| Untitled1.ipynb | Python implementation |
| textile_sales_dataset.csv | Textile sales dataset |
| AI_Traditional_Comparison.csv | Inventory comparison |
| Final_AI_Textile_Project_Results.csv | Monthly results |
| AI_Model_Performance.csv | Model evaluation |

## 11. Limitations

- The dataset contains only 48 monthly records.
- The dataset is simulated.
- Forecast accuracy requires further improvement.
- Profitability results depend on assumed costs and inventory conditions.
- Actual business validation is required.

## 12. Future Scope

- Use real textile business sales data.
- Forecast demand for multiple textile products.
- Improve seasonal demand prediction.
- Integrate real-time inventory tracking.
- Develop a web-based inventory management application.
- Evaluate actual business profitability.

## 13. Conclusion

This project demonstrates how Machine Learning can support demand forecasting and inventory management in the textile industry. The prototype provides demand predictions, inventory recommendations and profitability comparisons. Further validation using real business data can help establish its practical effectiveness.
