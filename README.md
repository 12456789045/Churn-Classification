# Churn Classification Project

This project builds and deploys a customer churn prediction model using an Artificial Neural Network (ANN) with TensorFlow/Keras. It includes a Streamlit web app for making predictions from user-entered customer data.

## Project Files

- `app.py` – Streamlit web application for prediction
- `experments.ipynb` – Training notebook for the ANN model
- `prediction.ipynb` – Notebook for loading the saved model and testing predictions
- `model.h5` – Trained Keras model
- `scaler.pkl` – Saved StandardScaler
- `label_gender.pkl` – Saved label encoder for the Gender column
- `onehot_geo.pkl` – Saved OneHotEncoder for Geography
- `requirement.txt` – Python dependencies

## Requirements

Install dependencies using:

```bash
pip install -r requirement.txt
```

## Run the App

Start the Streamlit app with:

```bash
streamlit run app.py
```

## Model Overview

The model predicts whether a customer is likely to churn based on features such as:

- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Credit Card status
- Active member status
- Estimated Salary

## Notes

- The model uses preprocessing pipelines saved as pickle files for consistent inference.
- Make sure the project files are present in the same directory when running the app.

## GitHub

Repository: https://github.com/12456789045/Churn-Classification.git
