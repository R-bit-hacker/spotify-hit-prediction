# Spotify Hit Song Prediction (2023)

Can we predict whether a song will be a **Hit or Not** based on its **audio features**?

## Dataset
- Kaggle: [Most Streamed Spotify Songs 2023](https://www.kaggle.com/datasets)

## Project Workflow

1. Data Cleaning & Preprocessing (null values, type conversions, etc.)
2. Exploratory Data Analysis (EDA) with visual insights
3. Feature Engineering
4. Model Building using Random Forest Classifier
5. Handled Class Imbalance using **SMOTE**
6. Achieved **91% Accuracy** on test data

## Features Used
- `danceability_%`, `energy_%`, `valence_%`, `acousticness_%`, `instrumentalness_%`, `liveness_%`, `speechiness_%`, `bpm`

## Model Performance (after SMOTE)

| Metric     | Not Hit | Hit  |
|------------|---------|------|
| Precision  | 0.94    | 0.88 |
| Recall     | 0.88    | 0.95 |
| F1-score   | 0.91    | 0.91 |

## Tech Stack
- Python
- Pandas, Seaborn, Matplotlib
- Scikit-learn
- imbalanced-learn (SMOTE)

## Try It Yourself
- Clone this repo
- Open the `.ipynb` file in Jupyter Notebook or Google Colab
