# Lab 6 – Concrete Compressive Strength Prediction

[![CI](https://github.com/chanwanwen/LAB-REPORT-6/actions/workflows/ci.yml/badge.svg)](https://github.com/chanwanwen/LAB-REPORT-6/actions)

## Project Overview

This project demonstrates the application of Machine Learning Operations (MLOps) to predict concrete compressive strength using machine learning regression models. The workflow includes exploratory data analysis, model training, hyperparameter tuning, experiment tracking, API development, Docker deployment and continuous integration.

## Project Links

- GitHub Repository: https://github.com/chanwanwen/LAB-REPORT-6
- Public Web Application: https://lab-report-6-enpgnccnabburuyynt8hnj.streamlit.app/
- GitHub Actions: https://github.com/chanwanwen/LAB-REPORT-6/actions

## 1. Dataset Description

The Concrete Compressive Strength dataset contains 1,030 observations, eight input features and one target variable.

Dataset location: `data/concrete.csv`

| Feature | Description |
|---|---|
| Cement | Amount of cement in the mixture |
| Blast Furnace Slag | Amount of blast furnace slag |
| Fly Ash | Amount of fly ash |
| Water | Amount of water |
| Superplasticizer | Amount of superplasticizer |
| Coarse Aggregate | Amount of coarse aggregate |
| Fine Aggregate | Amount of fine aggregate |
| Age | Concrete curing age in days |
| Concrete Compressive Strength | Target variable measured in MPa |

## 2. Exploratory Data Analysis (EDA)

During data preparation, 25 duplicate records were identified and removed. The cleaned dataset contained 1,005 observations with no missing values or duplicate records.

### Main Findings

- Cement had the strongest positive correlation with concrete compressive strength, with a correlation coefficient of approximately 0.49.
- Concrete compressive strength generally increased with curing age.
- Water had a negative correlation of approximately -0.27 with concrete compressive strength.
- The distribution of concrete compressive strength was slightly right-skewed.

## 3. Model Training and Evaluation

The cleaned dataset was divided into 80% training data and 20% testing data. Five-fold cross-validation was used to compare the performance of five regression models.

### Model Comparison

| Model | Cross-Validation RMSE |
|---|---:|
| Baseline | 16.028 |
| Linear Regression | 10.202 |
| Decision Tree | 7.426 |
| Random Forest | 5.501 |
| Gradient Boosting | 4.885 |

Gradient Boosting achieved the lowest cross-validation RMSE in the initial comparison and was selected for further hyperparameter tuning.

### Hyperparameter Tuning

The number of trees was increased from 100 to 200 and 300 to evaluate its effect on model performance.

<img width="1007" height="331" alt="image" src="https://github.com/user-attachments/assets/31a9dd92-d39e-43c2-b192-d395a0a11910" />
<img width="989" height="325" alt="image" src="https://github.com/user-attachments/assets/f77cac4d-0f5e-4c5c-b930-1834dde53d5b" />
<img width="996" height="327" alt="image" src="https://github.com/user-attachments/assets/85c2e1c4-e878-44e1-975a-c8bd81641211" />

| Number of Trees | CV RMSE | Test MAE | Test RMSE | Test R² |
|---:|---:|---:|---:|---:|
| 100 | 4.8852 | 3.0001 | 4.4969 | 0.9322 |
| 200 | 4.7081 | 2.8068 | 4.3426 | 0.9368 |
| 300 | 4.6757 | 2.7221 | 4.2811 | 0.9386 |

### Selected Model

Gradient Boosting with 300 trees was selected as the best configuration in the Streamlit tuning experiments.

| Evaluation Metric | Result |
|---|---:|
| Cross-Validation RMSE | 4.6757 |
| Test MAE | 2.7221 MPa |
| Test RMSE | 4.2811 MPa |
| Test R² | 0.9386 |

The model explained approximately 93.86% of the variation in concrete compressive strength in the test dataset.

## 4. MLflow Experiment Tracking

MLflow was used to record model parameters, evaluation metrics and training experiments.

Experiment name: `mlops-lab-custom-regression`

### MLflow Model Comparison
<img width="1088" height="159" alt="image" src="https://github.com/user-attachments/assets/f79f4da0-ccea-4ec1-83c2-a65e7a490170" />

| Model | CV RMSE | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| Baseline | 16.890 | 13.050 | 16.050 | -0.0002 |
| Linear Regression | 10.630 | 7.746 | 9.797 | 0.628 |
| Decision Tree | 7.109 | 5.248 | 7.479 | 0.783 |
| Random Forest | 5.485 | 3.967 | 5.555 | 0.880 |
| Gradient Boosting | 4.839 | 3.201 | 4.760 | 0.912 |

Gradient Boosting also achieved the best performance in the MLflow experiments.

The MLflow command-line training used the original dataset of 1,030 observations, while the Streamlit tuning experiments used the cleaned dataset of 1,005 observations. Therefore, the evaluation results are different.

To launch MLflow:

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db
```

MLflow dashboard: http://localhost:5000

## 5. FastAPI Model Serving

FastAPI was used to serve the trained machine learning model and provide predictions through an API.

### API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Check API service status |
| GET | `/custom/regression` | Retrieve model input requirements |
| POST | `/predict/custom/regression` | Predict concrete compressive strength |

<img width="1064" height="667" alt="image" src="https://github.com/user-attachments/assets/e614f4fb-22c3-4a0f-9556-29b3ac3baf1b" />
<img width="1088" height="536" alt="image" src="https://github.com/user-attachments/assets/c3c9dc4a-503e-4856-b175-a909f4b85afa" />
<img width="1088" height="506" alt="image" src="https://github.com/user-attachments/assets/cf81604c-44f2-451b-a893-c1cb9359cab9" />

The custom regression endpoint was successfully tested using Swagger UI. The API returned an HTTP 200 response with a predicted concrete compressive strength of approximately 69.19 MPa and no warnings.

To start FastAPI:

```bash
uvicorn api.main:app --reload
```

API documentation: http://localhost:8000/docs

## 6. Docker Deployment

Docker was used to package the application and its dependencies into containers.

The application consists of two services:

- FastAPI: Handles model prediction requests.
- Streamlit: Provides an interactive web application for users.

To build and start the containers:

```bash
docker compose up --build
```

To check container status:

```bash
docker compose ps
```

Both containers were successfully started and verified as healthy.

The Streamlit application communicated with FastAPI through the internal Docker network using `http://api:8000`.

A sample prediction through the deployed application returned a concrete compressive strength of 42.05 MPa.

### Local Application Addresses

| Service | URL |
|---|---|
| Streamlit | http://localhost:8501 |
| FastAPI | http://localhost:8000/docs |
| MLflow (started separately) | http://localhost:5000 |

## 7. GitHub and Continuous Integration

The project was uploaded to GitHub for version control and continuous integration.

GitHub Actions automatically executes the configured workflow whenever changes are pushed to the repository.

The initial CI workflow completed successfully in approximately three minutes.

Workflow configuration: `.github/workflows/ci.yml`

## 8. System Architecture

```mermaid
flowchart LR
    A[Concrete Dataset] --> B[Data Preparation and EDA]
    B --> C[Model Training]
    C --> D[Model Evaluation]
    D --> E[Saved Model]
    C --> F[MLflow Experiment Tracking]
    E --> G[FastAPI]
    G --> H[Streamlit Web Application]
    E -->|Local model mode| H
    I[GitHub Repository] --> J[GitHub Actions]
    I --> K[Streamlit Community Cloud]
```

## 9. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data preparation and analysis |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning model development |
| Streamlit | Interactive web application |
| MLflow | Experiment tracking |
| FastAPI | Model serving through API |
| Docker | Application containerization |
| Git and GitHub | Version control |
| GitHub Actions | Continuous integration |

## 10. Project Structure

```text
LAB-REPORT-6/
├── .github/workflows/
├── .streamlit/
├── api/
├── data/
│   └── concrete.csv
├── docker/
├── docs/
├── mlops_lab/
├── models/
│   └── custom_regression.joblib
├── pages/
├── tests/
├── views/
├── Home.py
├── README.md
├── docker-compose.yml
├── pyproject.toml
├── requirements.txt
└── requirements-dev.txt
```

## 11. Installation and Usage

Clone the repository:

```bash
git clone https://github.com/chanwanwen/LAB-REPORT-6.git
cd LAB-REPORT-6
```

Create a virtual environment on Windows:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements-dev.txt
```

Run the Streamlit application:

```bash
streamlit run Home.py
```

Open the application at http://localhost:8501.

To explore the concrete dataset, open Regression Studio and upload `data/concrete.csv`.

## 12. Testing

The following commands can be used to perform code quality checks and automated testing:

```bash
ruff check .
pytest
```

The initial GitHub Actions CI workflow passed successfully.

## 13. Future Improvements

- Perform further hyperparameter optimization.
- Explore additional regression algorithms.
- Implement model performance monitoring.
- Introduce automated model retraining.
- Deploy the application for public access.

## 14. Conclusion

This project demonstrates how machine learning models can be developed, evaluated, tracked and deployed using MLOps practices.

Gradient Boosting with 300 trees achieved the best performance in the Streamlit tuning experiments, with a test R² of 0.9386 and a test RMSE of 4.2811 MPa.

MLflow was used for experiment tracking, FastAPI was used for model serving, and Docker was used to deploy the application locally. GitHub Actions successfully completed the configured continuous integration workflow.

These tools help improve the reproducibility, reliability and maintainability of machine learning applications.

---
