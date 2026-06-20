# House Price Prediction

A machine learning project that predicts house prices based on property features such as area, number of bedrooms, bathrooms, parking spaces, and amenities. The project involves data preprocessing, exploratory data analysis, visualization, and regression model comparison using Linear Regression and Random Forest Regression.

## Project Overview

The objective of this project is to estimate house prices and identify the key factors that influence property value. The dataset was cleaned and preprocessed before training machine learning models to make predictions and derive insights.

## Dataset

* **Source:** Kaggle Housing Prices Dataset
* **File:** `Housing.csv`
* **Target Variable:** `price`

## Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Exploratory Data Analysis

The following visualizations were created:

* Distribution of house prices using a histogram
* Correlation heatmap of numerical features
* Area vs Price scatter plot colored by number of bedrooms
* Feature importance analysis using Random Forest

## Data Preprocessing

* Checked for missing values
* Removed duplicate records
* Encoded categorical variables using One-Hot Encoding
* Split the dataset into training and testing sets in an 80:20 ratio

## Models Used

### Linear Regression

* Trained using Scikit-learn
* Evaluated using MAE, RMSE, and R² Score

### Random Forest Regression

* Used for comparison with Linear Regression
* Feature importance analysis performed

## Model Performance

| Model                    | R² Score |
| ------------------------ | -------- |
| Linear Regression        | ~0.65    |
| Random Forest Regression | ~0.61    |

Linear Regression performed slightly better and was able to explain approximately 65% of the variation in house prices.

## Key Insights

* House area had the strongest influence on price.
* Bathrooms, parking spaces, air conditioning, and number of stories were also important factors.
* Most houses belonged to the middle price range.
* Larger houses generally had higher prices.
* Houses with more bedrooms tended to be more expensive.

## Project Structure

```text
HousePricePrediction
│
├── analysis.ipynb
├── Housing.csv
├── summary.pdf
│
└── charts
    ├── house_price_distribution.png
    ├── correlation_heatmap.png
    ├── area_vs_price_bedrooms.png
    └── feature_importance.png
```

## Future Improvements

* Hyperparameter tuning for improved performance
* Experiment with XGBoost and Gradient Boosting models
* Deploy the model using Streamlit
* Add an interactive dashboard for visualization

## Libraries Used

```python
pandas
numpy
matplotlib
seaborn
scikit-learn
```

## Author

Sachi Wadajkar
