# House Price Prediction

## Project Overview

This project predicts residential house prices using machine learning regression models. The project includes exploratory data analysis, data preprocessing, feature engineering, model training, hyperparameter tuning, ensemble learning, and final prediction generation.

The project was developed using the House Prices dataset from a Kaggle regression competition.

## Objective

The objective of this project is to build a machine learning model that can accurately predict house sale prices based on various numerical and categorical property features.

The project explores multiple regression algorithms and combines selected models using ensemble techniques such as Voting Regressor and Stacking Regressor.

## Project Workflow

The project follows these main steps:

1. Data loading and initial exploration
2. Exploratory Data Analysis (EDA)
3. Missing value analysis and treatment
4. Categorical feature encoding
5. Numerical feature preprocessing
6. Feature engineering and transformation
7. Train-validation split
8. Training multiple regression models
9. Hyperparameter tuning
10. Model evaluation using RMSE
11. Voting ensemble
12. Stacking ensemble
13. Final prediction generation

## Models Used

The following regression models were explored and trained:

* Gradient Boosting Regressor
* Random Forest Regressor
* XGBoost Regressor
* LightGBM Regressor
* CatBoost Regressor

The project also uses ensemble learning methods:

* Voting Regressor
* Stacking Regressor

The stacking model combines predictions from multiple tuned base regressors to generate the final predictions.

## Model Evaluation

The models were evaluated using Root Mean Squared Error (RMSE).

RMSE measures the average prediction error while giving greater weight to larger errors. A lower RMSE value indicates better predictive performance.

## Hyperparameter Tuning

Hyperparameter tuning was performed using cross-validation techniques such as GridSearchCV and RandomizedSearchCV.

Important parameters such as the following were explored depending on the model:

* Number of estimators
* Learning rate
* Maximum tree depth
* Minimum samples per leaf
* Number of leaves
* Maximum features

The best-performing estimators were then used in ensemble models.

## Ensemble Approach

### Voting Regressor

The Voting Regressor combines predictions from multiple regression models to produce a final prediction.

### Stacking Regressor

The Stacking Regressor uses predictions from multiple base models as inputs to a final estimator.

The base models used in the stacking ensemble include:

* Gradient Boosting
* XGBoost
* CatBoost
* LightGBM
* Random Forest

## Technologies and Libraries

The project uses:

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* LightGBM
* CatBoost
* Joblib
* Jupyter Notebook

## Project Structure

```text
house-price-prediction/
│
├── notebooks/
│   └── house_price_prediction.ipynb
│
├── models/
│   └── house_price_model.pkl
│
├── submissions/
│   └── submission.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

1. Clone the repository.

2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the notebook inside the `notebooks` folder and run the cells in order.

## Key Learning Outcomes

Through this project, I gained practical experience with:

* Exploratory data analysis
* Handling missing values
* Encoding categorical variables
* Feature preprocessing
* Regression modeling
* Hyperparameter tuning
* Cross-validation
* Model evaluation
* Voting ensembles
* Stacking ensembles
* Generating predictions for unseen data
* Creating competition submission files

## Future Improvements

Possible improvements to the project include:

* More advanced feature engineering
* Feature selection
* More efficient hyperparameter optimization
* Comparing additional ensemble strategies
* Using a cleaner end-to-end preprocessing pipeline
* Model explainability using feature importance and SHAP
* Building a simple web application for house price predictions

## Author

Developed by Prakhar Naudiyal as part of a machine learning portfolio to demonstrate regression modeling, feature engineering, hyperparameter optimization, and ensemble learning using Python and scikit-learn.
