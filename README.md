# Airbnb Price Prediction Using Machine Learning

## Project Overview

This project predicts Airbnb listing prices using machine learning regression algorithms. It analyzes property, host, and location-related features to estimate listing prices accurately.

## Problem Statement

Airbnb listing prices depend on multiple factors such as room type, location, host information, availability, and customer reviews. The objective of this project is to build a machine learning model that predicts the price of an Airbnb listing based on these features.

## Dataset Features

The dataset contains Airbnb listing information including:

### Property Information

* Room Type
* Neighbourhood
* Neighbourhood Group
* Country
* Country Code
* Construction Year

### Host Information

* Host ID
* Host Name
* Host Identity Verified
* Calculated Host Listings Count

### Booking Information

* Instant Bookable
* Cancellation Policy
* Minimum Nights
* Availability (365 Days)

### Review Information

* Number of Reviews
* Reviews Per Month
* Review Rate Number
* Last Review

### Location Information

* Latitude
* Longitude

### Target Variable

* Price

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Missing Value Handling
5. Feature Engineering
6. Multicollinearity Analysis (VIF)
7. Data Preprocessing
8. Model Training
9. Model Evaluation
10. Model Comparison

## Machine Learning Models Used

* Linear Regression
* Ridge Regression
* Lasso Regression
* Decision Tree Regressor
* Random Forest Regressor
* XGBoost Regressor

## Evaluation Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

## Data Preprocessing

* Missing Value Handling
* Duplicate Removal
* One-Hot Encoding
* Feature Scaling
* ColumnTransformer
* Pipeline Implementation

## Key Insights

* Location and room type significantly influence Airbnb prices.
* Host-related features and availability contribute to price prediction.
* Feature engineering and preprocessing improve model performance.
* Comparing multiple regression models helps identify the best-performing model.

## Project Structure

```text
Airbnb-Price-Prediction/
│
├── airbnb_price_prediction.ipynb
├── Air.csv
├── README.md
```

## Future Improvements

* Perform hyperparameter tuning using Optuna.
* Deploy the model using Streamlit.
* Integrate real-time Airbnb listing data.

## Author

**Chandramouli Neerukonda**

* GitHub: https://github.com/Chandramouli299
* LinkedIn: https://www.linkedin.com/in/chandramouli-neerukonda-69204a268/

