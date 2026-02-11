House Price Analysis & Prediction
Project Overview:
This project focuses on analyzing and predicting house prices using Machine Learning and Data Visualization techniques.

The objective was to:

* Understand key factors influencing house prices

* Build a baseline ML model for prediction

* Create an interactive Power BI dashboard for business insights.

Exploratory Data Analysis (EDA)

Analyzed dataset structure using df.info()

*Handled missing values and cleaned the dataset
*Studied distribution of important features like:
*YearBuilt, YearRemodAdd, LotArea

Performed correlation analysis with SalePrice
Identified moderate correlation with YearBuilt and weak correlation with LotArea
Key Insight:
House pricing is influenced by multiple factors and shows complex relationships.

Machine Learning Model
Model Used:

*Linear Regression (Baseline Model)
*Preprocessing Steps:

*One-hot encoding for categorical variables
*Log transformation on SalePrice

Train-test split (80-20)
*Model Performance: R² Score ≈ 0.33
*Feature-selected model R² ≈ 0.24

Conclusion:
Linear regression provides limited predictive power, indicating the need for advanced models for better performance.

Power BI Dashboard

Built an interactive dashboard to visualize house price trends:

*KPI cards (Total Sale Price, Avg Year Built, Lot Area)
SalePrice analysis by:
*Zoning
*Building Type
*Exterior Material
*Scatter plot for Lot Area vs Sale Price
*Interactive slicers for dynamic filtering

Dashboard helps in understanding market trends and price drivers.
Tools & Technologies:

Python,Pandas,NumPy,Matplotlib,Seaborn,Scikit-learn,Power BI

Key Learnings

*Importance of data cleaning and preprocessing
*Understanding correlation before modeling
*Limitations of simple linear models
*Value of visualization in communicating insights.

Future Improvements

*Implement Random Forest / XGBoost
*Advanced feature engineering
*Hyperparameter tuning
*Cross-validation

Supriya 
Data Science Student
Python | Machine Learning | Power BI
