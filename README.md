# Car Price Prediction with Machine Learning

## Project Overview

This project focuses on predicting used-car selling prices using Python and Machine Learning regression algorithms.

The objective is to analyze vehicle characteristics, identify the factors influencing resale prices, and develop regression models capable of estimating the selling price of a used car.

The project includes data cleaning, Exploratory Data Analysis (EDA), feature engineering, model training, hyperparameter tuning, and model evaluation.

## Objectives

- Analyze used-car price distributions and relationships between features.
- Clean and prepare the dataset.
- Perform Exploratory Data Analysis and visualization.
- Engineer new predictive features.
- Train and compare multiple regression algorithms.
- Optimize model hyperparameters.
- Evaluate model performance using regression metrics.
- Save and test the final prediction pipeline.

## Dataset

The original dataset contains 301 observations and 9 columns.

After removing duplicate records, the cleaned dataset contains 299 observations.

### Features

| Feature | Description |
|---|---|
| Car_Name | Vehicle model |
| Year | Manufacturing year |
| Selling_Price | Target variable |
| Present_Price | Current vehicle price |
| Driven_kms | Distance driven |
| Fuel_Type | Fuel category |
| Selling_type | Dealer or Individual |
| Transmission | Manual or Automatic |
| Owner | Number of previous owners |
| Car_Age | Engineered vehicle age |

The `Car_Age` feature was created using a fixed reference year of 2020.

## Exploratory Data Analysis

The EDA revealed several important findings:

- Present_Price has a strong positive correlation with Selling_Price (0.876).
- Car_Age has a negative correlation with Selling_Price (-0.234).
- Dealer vehicles have a higher average selling price than individually sold vehicles.
- Automatic vehicles have a higher average selling price than manual vehicles.
- Diesel vehicles show a higher average selling price than petrol vehicles.
- Vehicle models show substantial differences in average resale prices.

## Machine Learning Models

Four regression algorithms were evaluated:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor

### Data Preprocessing

- StandardScaler for numerical features.
- OneHotEncoder for categorical features.
- ColumnTransformer and Pipeline for preprocessing.
- Train-test split: 80% training and 20% testing.
- Random state: 42.

### Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Initial Test Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Decision Tree | 1.0048 | 2.0240 | 0.8411 |
| Linear Regression | 1.4361 | 2.6533 | 0.7269 |
| Gradient Boosting | 1.1825 | 2.7040 | 0.7163 |
| Random Forest | 1.3618 | 3.2704 | 0.5850 |

The initial Decision Tree achieved the best results on the selected test split.

However, its perfect training score indicates overfitting. Hyperparameter tuning and cross-validation were also performed to investigate model generalization.

## Feature Importance

The Decision Tree feature importance analysis identified:

- Present_Price: 86.80%
- Car_Age: 7.27%
- Car_Name_land cruiser: 4.58%
- Driven_kms: 0.52%

Present_Price was the dominant predictive feature.

## Final Model

The selected model is the initial Decision Tree pipeline, including its preprocessing transformations.

The trained pipeline was saved using Joblib and tested with a new sample vehicle.

Example prediction:

- Car model: City
- Present price: 8.5
- Driven kilometers: 30,000
- Fuel type: Petrol
- Transmission: Manual
- Car age: 5 years
- Predicted selling price: 6.50

The prediction is expressed in the same price units as the original dataset.

## Project Structure

```text
CodeAlpha_CarPricePrediction/
│
├── data/
│   ├── car_data.csv
│   └── car_data_cleaned.csv
│
├── notebooks/
│   ├── 01_car_price_prediction.ipynb
│   └── 02_car_price_modeling.ipynb
│
├── models/
│   └── car_price_prediction_model.pkl
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/hibaloughal1/CodeAlpha_CarPricePrediction.git
```

Navigate to the project directory:

```bash
cd CodeAlpha_CarPricePrediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## Limitations

- The dataset contains only 299 observations after cleaning.
- The dataset is relatively small and may not represent the entire used-car market.
- Present_Price is a dominant feature and must be available at prediction time.
- The initial Decision Tree showed overfitting.
- Model performance may vary with different train-test splits.

The reported test results are exploratory and should not be interpreted as an independent estimate of real-world performance.

## Conclusion

This project demonstrates a complete Machine Learning workflow for used-car price prediction, from data exploration and preprocessing to regression modeling and evaluation.

It highlights the importance of feature engineering, model comparison, cross-validation, and overfitting analysis in developing predictive models.