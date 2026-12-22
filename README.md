# Himalayan Guardian – GLOF Risk Prediction

An end-to-end Machine Learning and interactive dashboard application designed to monitor glacial lakes, analyze area trends, and predict Glacial Lake Outburst Flood (GLOF) risk.

## Key Features
- **Interactive Dashboard (`app.py`):** Streamlit frontend for visualizing lake risk scores, historical area trends, nearby vulnerable villages, and forecasts.
- **ML Inference Service (`ml_service/`):** Serves predictions using a trained `glof_risk_model.joblib` model.
- **Backend API (`backend/`):** Structured data serving layer for lake risk, history, forecast, and village datasets.
- **Full ML Pipeline (Notebooks):** Includes data preprocessing, U-Net satellite segmentation, and risk modeling workflows.

## Project Structure
- `app.py` – Main Streamlit dashboard
- `requirements.txt` – Root dependencies
- `backend/` – Backend API (`main.py`), dependencies, and processed datasets
- `ml_service/` – ML service (`main.py`), dependencies, and saved model (`model/glof_risk_model.joblib`)
- `data/` – Feature table, lake risk, forecast, summary, and village datasets
- `himalayan_guardian_data_pipeline.ipynb` – Data collection and preprocessing pipeline
- `Part2_UNet_Segmentation.ipynb` – U-Net segmentation notebook
- `Part3_Risk_Prediction.ipynb` – GLOF risk prediction modeling notebook

## How to Run Locally
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
```
2. Run the Streamlit app:
   ```bash
   streamlit run app.py
```
