
# Transit Time Analysis / Delivery Delay Classification

## Problem Understanding

In logistics platforms, predicting delivery delays is important for improving customer experience and optimizing operational efficiency. Delays can occur due to multiple factors such as distance, delivery mode, courier partner performance, package characteristics, and environmental conditions.

The objective of this project is to build a binary classification model that predicts whether a delivery will be delayed based on operational and delivery-related features.

This type of system can help logistics platforms identify high-risk deliveries early and take preventive actions such as adjusting SLAs, prioritizing shipments, or reallocating resources.

---

## Dataset Description

This project uses an open logistics delivery dataset containing 25,000 delivery records.

Each record contains delivery-related operational information including:

* Package type
* Package weight
* Distance between pickup and delivery locations
* Vehicle type
* Delivery mode (standard, express, same-day, etc.)
* Courier partner
* Region
* Weather condition
* Delivery rating
* Delivery cost
* Expected delivery time (SLA)
* Actual delivery time
* Delay status (target variable)

Target Variable:

* 0 → Delivery completed on time
* 1 → Delivery delayed

The dataset simulates real-world logistics operations.

---

## Approach and Methodology

The solution follows a standard and correct machine learning workflow.

### 1. Data Loading and Exploration

* Loaded dataset using pandas
* Checked dataset shape, structure, and data types
* Verified missing values and duplicates
* Performed Exploratory Data Analysis (EDA) using visualizations

EDA helped identify patterns between delay and features such as region, courier partner, vehicle type, and distance.

---

### 2. Data Cleaning and Preprocessing

The following preprocessing steps were applied:

* Fixed incorrectly formatted time columns
* Converted numeric columns such as distance and package weight
* Handled missing values using SimpleImputer
* Used StandardScaler for numeric feature normalization
* Used OneHotEncoder for categorical features
* Used ColumnTransformer for clean preprocessing pipeline

This ensures no data leakage and reproducible preprocessing.

---

### 3. Feature Engineering

New features were created to better represent delivery operational conditions:

* SLA_ratio
  Represents how tight the delivery SLA is relative to distance

* expected_speed
  Represents the required delivery speed to meet SLA

* distance_cat
  Categorized distance into short, medium, and long

* weight_cat
  Categorized package weight into light, medium, and heavy

These features improve model learning and reflect real-world logistics constraints.

---

### 4. Model Training

Two classification models were implemented and compared:

1. Logistic Regression
   Used as a baseline model because it is simple and interpretable.

2. Random Forest Classifier
   Used as the main model because it can capture nonlinear relationships and works well with mixed feature types.

A train-test split of 80% training and 20% testing was used with stratification to maintain class balance.

---

## Evaluation Metrics

The following evaluation metrics were used:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report

These metrics provide a balanced evaluation of model performance.

---

## Results

Both models were able to successfully learn patterns in the dataset.

Random Forest performed better overall compared to Logistic Regression, as it can model complex relationships between delivery features.

Example predictions show realistic delay predictions based on SLA tightness, distance, and delivery conditions.

The model successfully predicts both delayed and on-time deliveries.

---

## Correct Machine Learning Workflow Followed

This project follows correct ML practices:

* Train-test split used properly
* No data leakage
* Feature engineering performed before training
* Preprocessing done inside pipeline
* Models evaluated on unseen test data

This ensures reliable and unbiased model performance.

---

## Limitations

Some limitations of this project include:

* Dataset is limited in size and may not fully represent real-world complexity
* External factors such as traffic, holidays, and operational disruptions are not included
* No hyperparameter tuning was performed due to assignment time constraints
* Model performance may improve with larger and more diverse datasets

---

## Improvements with More Time

With additional time, the following improvements could be made:

* Hyperparameter tuning using GridSearchCV or RandomizedSearchCV
* Testing additional models such as Gradient Boosting or XGBoost
* Using cross-validation for more robust evaluation
* Adding more operational features such as route complexity or delivery density
* Deploying the model as a simple API for real-time predictions

---

## Repository Structure

```
delivery-delay-prediction/
│
├── data/
│   └── Delivery_Logistics.csv
│
├── delivery_delay_prediction.ipynb
├── requirements.txt
└── README.md
```

---

## How to Run the Project

Install dependencies:

```
pip install -r requirements.txt
```

Run the notebook:

```
jupyter notebook
```

Open:

```
delivery_delay_prediction.ipynb
```

Run all cells sequentially.

---

## Conclusion

This project demonstrates the ability to:

* Understand a real-world logistics problem
* Perform data cleaning and feature engineering
* Build and evaluate machine learning models correctly
* Follow proper ML workflow without data leakage
* Deliver a clear and explainable solution

