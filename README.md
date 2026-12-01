Project Overview

This project focuses on predicting whether passengers survived the Titanic disaster using machine learning techniques.

The project follows an end-to-end machine learning workflow, including data exploration, data preprocessing, feature engineering, model development, evaluation, and hyperparameter tuning.

Objectives

* Explore and understand the Titanic passenger dataset.
* Identify patterns and factors associated with passenger survival.
* Handle missing values and prepare data for machine learning.
* Create meaningful features to improve model performance.
* Build and compare different classification models.
* Evaluate model performance using appropriate classification metrics.
* Generate predictions for the Kaggle test dataset.

Project Workflow

1. Data Exploration (EDA)

* Explored the training and test datasets.
* Analysed data distributions and statistical summaries.
* Investigated missing values.
* Visualised survival patterns based on gender, passenger class, age, family size, and embarkation port.

2. Data Cleaning & Preprocessing

* Handled missing values in Age, Fare, and Embarked where required.
* Removed the Cabin column due to a high percentage of missing values.
* Converted categorical variables into numerical features using One-Hot Encoding.
* Aligned training and test feature columns.

3. Feature Engineering

Created additional features to provide more useful information for the models:

* FamilySize: Calculated using SibSp + Parch + 1.
* IsAlone: Identified whether a passenger was travelling alone.

4. Model Building

Trained and compared three classification algorithms:

* Logistic Regression
* Random Forest Classifier
* Decision Tree Classifier

5. Model Evaluation

Evaluated model performance using:

* Accuracy
* Confusion Matrix
* Precision
* Recall
* F1-score

6. Hyperparameter Tuning

Used GridSearchCV with 5-fold cross-validation to find suitable Random Forest hyperparameters.

The tuned model was compared against the original Random Forest model to assess whether tuning improved validation performance.

7. Feature Importance

Analysed feature importance using the Random Forest model to identify which variables contributed most to its predictions.

The most important features were:

* Sex
* Fare
* Age
* Passenger Class

Model Performance

The models were evaluated using an 80/20 training and validation split.

Model	Validation Accuracy
Logistic Regression	80.45%
Random Forest	82.68%
Decision Tree	79.89%
Tuned Random Forest	80.45%

The original Random Forest achieved the highest validation accuracy of 82.68% and was selected for the final predictions.

Final Prediction

The selected Random Forest model was used to generate predictions for the 418 passengers in the test dataset.

Note: The dataset is provided by Kaggle and is not included in this repository.
