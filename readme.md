# California Housing Price Prediction

## Overview

This project demonstrates a machine learning workflow using the California Housing dataset. A Linear Regression model is trained to predict median house values based on demographic and geographic features.

## Objectives

- Load the California Housing dataset
- Perform Exploratory Data Analysis (EDA)
- Apply feature scaling using StandardScaler
- Split the data into training and testing sets
- Train a Linear Regression model
- Evaluate the model using Mean Squared Error (MSE) and R² Score
- Visualize the results

## Dataset

The project uses the California Housing dataset provided by Scikit-learn.

Target Variable:
- House_Value

Features:
- MedInc
- HouseAge
- AveRooms
- AveBedrms
- Population
- AveOccup
- Latitude
- Longitude

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
California-Housing-Price-Prediction
│
├── notebook
│   └── California_Housing_Price_Prediction.ipynb
│
├── images
│   ├── correlation_heatmap.png
│   ├── house_value_distribution.png
│   ├── income_vs_housevalue.png
│   └── actual_vs_predicted.png
│
├── README.md
└── requirements.txt
```

## Machine Learning Workflow

1. Load Dataset
2. Data Exploration
3. Data Visualization
4. Feature Scaling
5. Train-Test Split
6. Linear Regression
7. Model Evaluation

## Evaluation Metrics

- Mean Squared Error (MSE)
- R² Score

## Author

Naman Goyal