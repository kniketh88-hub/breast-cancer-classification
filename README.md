# Breast Cancer Classification using Logistic Regression

## Project Overview
A machine learning project that uses Logistic Regression to classify breast tumours as benign or malignant using the Wisconsin Breast Cancer Dataset.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
The Wisconsin Breast Cancer Dataset provided by Scikit-learn.
- 569 samples
- 30 numerical features
- 2 classes: Benign and Malignant

## Machine Learning Workflow
1. Dataset loading and exploration
2. Data preprocessing
3. Train-test splitting (80:20)
4. Feature scaling using StandardScaler
5. Logistic Regression training
6. Model evaluation
7. Regularization experiments

## Model Performance
- Algorithm: Logistic Regression
- Selected C value in this experiment: 100
- Test accuracy: 98.25%
- Correct predictions: 112 out of 114

## Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

## How to Run
1. Clone this repository.
2. Install dependencies:
   pip install -r requirements.txt
3. Open the Jupyter Notebook:
   jupyter notebook
4. Run the notebook cells.

## Disclaimer
This project is for educational and machine learning practice purposes only. It is not a medical diagnostic tool.
