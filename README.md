# Titanic Survival Prediction

# Titanic Survival Prediction

This project uses the Titanic dataset from [Kaggle](https://www.kaggle.com/c/titanic) to predict passenger survival using machine learning.

## Overview
The goal is to build a model that predicts whether a passenger survived based on features like age, gender, ticket class, family size, and more.

## Dataset
- **Source:** Kaggle Titanic: Machine Learning from Disaster
- **Files Used:**
  - `train.csv`
  - `test.csv`
  - `gender_submission.csv`

## Steps
1. **Data Cleaning:**
   - Filled missing Age, Embarked, and Fare values
   - Converted categorical variables to numeric
2. **Feature Engineering:**
   - Created FamilySize and IsAlone features
   - One-hot encoded Embarked
3. **Modeling:**
   - RandomForestClassifier with default parameters
   - 81% validation accuracy
4. **Kaggle Submission:**
   - Score: **0.77033**

## Requirements
- Python 3.x
- pandas, numpy, matplotlib, seaborn
- scikit-learn

## How to Run
1. Clone the repo
2. Install requirements:
   ```bash
   pip install -r requirements.txt


