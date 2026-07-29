# Phishing Website Detection using Machine Learning

An end-to-end Machine Learning project that detects whether a website is **Phishing** or **Legitimate** using website and URL-based features. The project follows a modular architecture and includes data ingestion, preprocessing, model training, experiment tracking, and batch prediction using **FastAPI**.

---

## Project Overview

Phishing websites are designed to steal sensitive information such as usernames, passwords, and banking details by impersonating trusted websites.

This project builds a Machine Learning pipeline to classify websites as **Phishing** or **Legitimate** based on 30 website-related features. The application supports model training, experiment tracking with MLflow, and batch prediction through a FastAPI interface.

---

## Features

- End-to-End Machine Learning Pipeline
- MongoDB Data Ingestion
- Data Validation
- Data Transformation
- Model Training & Hyperparameter Tuning
- MLflow Experiment Tracking
- Batch Prediction using FastAPI
- Prediction Results in HTML & CSV
- Modular & Production-Ready Project Structure

---

## Tech Stack

- Python
- Scikit-learn
- Pandas
- NumPy
- FastAPI
- MLflow
- MongoDB
- Jinja2 Templates
- Git & GitHub

---

## Project Workflow

1. Data Ingestion from MongoDB
2. Data Validation
3. Data Transformation
4. Model Training
5. Hyperparameter Tuning
6. Model Evaluation
7. MLflow Experiment Tracking
8. Batch Prediction using FastAPI

---

## Project Structure

```text
Phishing_website_detection/
│
├── Phishing/
│   ├── cloud/
│   ├── components/
│   ├── configuration/
│   ├── constant/
│   ├── entity/
│   ├── exception/
│   ├── logging/
│   ├── pipeline/
│   └── utils/
│
├── templates/
├── notebook/
├── app.py
├── main.py
├── setup.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Dataset

The dataset contains **30 website-related features** extracted from URLs and webpages to classify websites into:

- Legitimate
- Phishing

---

## Model Performance

### Training Performance

- F1 Score: **0.9913**
- Precision: **0.9879**
- Recall: **0.9947**

### Testing Performance

- F1 Score: **0.9867**
- Precision: **0.9840**
- Recall: **0.9895**

---

## API Endpoints

### Train the Model

```
GET /train
```

Triggers the complete training pipeline.

### Batch Prediction

```
POST /predict
```

Upload a CSV file containing website features to generate predictions. The predictions are displayed in an HTML table and also saved as a CSV file.

---

## Future Enhancements

- Docker Containerization
- Real-Time URL Feature Extraction
- Cloud Deployment (AWS/Render)
- Interactive Web Frontend

---

## Author

**Anjali Shah**

GitHub: https://github.com/AnjaliShah-7