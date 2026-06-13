# Access Decision Model

## Overview

This project processes and models a dataset of 2000 user login events to predict access decisions (i.e., whether to **Grant**, **Deny**, or **Ask 2FA** for a login). The code performs comprehensive preprocessing including:

- Date/Time conversion and feature extraction.
- Categorical encoding and IP address hashing.
- Feature scaling.
- Balancing the dataset using SMOTE.
- Model training with a RandomForestClassifier.
- Evaluation through accuracy, classification report, and confusion matrix.

The final artifacts (label encoders, scaler, and trained model) are saved for future inference.

## Features

- **Data Preprocessing**: Converts and extracts useful features from raw datetime columns.
- **Feature Engineering**: Transforms categorical variables using label encoding and hashes IP addresses.
- **Data Balancing**: Uses SMOTE to handle class imbalance.
- **Modeling**: Trains a RandomForestClassifier to determine access decisions.
- **Evaluation & Visualization**: Displays evaluation metrics and plots to analyze model performance.
- **Artifact Saving**: Saves the trained model, scaler, and label encoders for deployment.

## Prerequisites

Make sure you have Python 3.x installed. The following Python libraries are required:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `imbalanced-learn`
- `joblib`

You can install the dependencies using pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib
