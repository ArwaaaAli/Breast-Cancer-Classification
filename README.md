# Breast Cancer Classification Using Machine Learning


## Project Overview

This project focuses on classifying breast tumors as Benign (B) or Malignant (M) using Machine Learning techniques.

The project uses the Breast Cancer Wisconsin (Diagnostic) dataset from the UCI Machine Learning Repository. Several Machine Learning models were implemented, trained, and evaluated to identify the best-performing model.

## Dataset

The dataset contains:

- 569 samples.
- 30 numerical features.
- 1 target variable (Diagnosis).

The features describe characteristics of cell nuclei, including radius, texture, perimeter, area, smoothness, and concavity.

## Project Objectives

- Explore and understand the dataset.
- Perform data cleaning and preprocessing.
- Apply feature engineering.
- Analyze feature relationships and importance.
- Develop and compare Machine Learning models.
- Evaluate model performance.

## Machine Learning Models

Three classification models were implemented:

1. Logistic Regression
2. Random Forest
3. Neural Network (MLP)

## Methodology

The project includes the following steps:

- Data Cleaning and Exploration
- Feature Engineering
- Data Splitting (70% Training, 15% Validation, 15% Testing)
- Feature Scaling
- Model Training
- Hyperparameter Optimization using GridSearchCV
- Model Evaluation and Comparison

## Running the Notebook

1. Open `Breast_Cancer_Classification_DS471.ipynb` in Google Colab or Jupyter.
2. Run the cells in order. The notebook reads the original `wdbc.data` from UCI automatically. For offline use, download the headerless file and place it beside the notebook before running it.
3. The checked run used Python 3.12 and scikit-learn 1.8.0. The notebook also uses pandas, NumPy, Matplotlib, and seaborn.

The Logistic Regression and MLP pipelines fit scaling within each training fold. The recommended model is selected using external validation recall, external validation F1, and training cross-validation accuracy, in that order. Test results are generated after model selection.

## Results

Logistic Regression was selected before test evaluation based on higher training cross-validation accuracy after ties on external validation recall and F1-score.

| Model | Accuracy | Precision | Malignant Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 98.84% | 96.97% | 100.00% | 98.46% | 1.0000 |
| Random Forest | 97.67% | 100.00% | 93.75% | 96.77% | 1.0000 |
| Neural Network | 100.00% | 100.00% | 100.00% | 100.00% | 1.0000 |

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Repository Contents

- `Breast_Cancer_Classification_DS471.ipynb`: Complete project notebook.
- `DS471_Project_Revised.docx`: Project report in Word format.
- `DS471_Project_Revised.pdf`: Project report in PDF format.
- `README.md`: Project description and documentation.

## Dataset Source

[Breast Cancer Wisconsin (Diagnostic) Dataset - UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)

## Disclaimer

This project is for educational purposes only and is not intended to replace professional medical diagnosis.

## Project Team

- Arwa Alyami
- Mashael Alaftan
- Rana Alwakeel
- Manal Alnazawi
