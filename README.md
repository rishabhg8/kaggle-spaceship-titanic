# Spaceship Titanic Survival Prediction

## Project Overview

This project implements machine learning models to predict passenger survival on the Spaceship Titanic using various passenger features. The goal is to predict whether a passenger was transported to an alternate dimension during the Spaceship Titanic's collision with a spacetime anomaly.

## Data Preprocessing Steps

1. Data Loading and Concatenation
   - Combined training and test datasets for consistent preprocessing
   - Added placeholder target column to test set for alignment

2. Feature Engineering
   - Cabin column split into three features:
     - Deck (A-G, T)
     - Number
     - Side (P/S)
   - Label encoding for categorical variables
   - KNN Imputation for missing values
   - One-hot encoding for HomePlanet and Destination
   
3. Additional Feature Creation
   - Total amount spent (sum of all spending columns)
   - Standard deviation of spending
   - Mean amount spent
   - Combined high-correlation features
   - Combined low-correlation features

## Models Implemented

Tested multiple classification models:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. XGBoost Classifier
5. LightGBM Classifier (Best performing)

## Data Features

Key features used in the model:

- Passenger demographics (Age, VIP status)
- Cabin information (Deck, Number, Side)
- Travel details (CryoSleep status)
- Spending patterns (RoomService, FoodCourt, ShoppingMall, Spa, VRDeck)
- Origin and destination planets
- Engineered features combining multiple attributes

## Files

- `project.ipynb`: Main notebook containing all analysis and modeling code
- `train.csv`: Training dataset (not included in repo)
- `test.csv`: Test dataset (not included in repo)
- `submission.csv`: Final predictions file (not included in repo)

## Libraries Used

- pandas: Data manipulation and analysis
- numpy: Numerical operations
- matplotlib & seaborn: Data visualization
- scikit-learn: Machine learning tools
- xgboost: XGBoost implementation
- lightgbm: LightGBM implementation

## How to Run

1. Clone the repository
2. Download the dataset from Kaggle's "Spaceship Titanic" competition
3. Place the CSV files in the project directory
4. Run the notebook cells sequentially
5. Final predictions will be saved in submission.csv

## Model Evaluation

Models were evaluated using accuracy score on a 20% test split of the training data.
