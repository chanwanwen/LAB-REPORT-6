**Project overview**
This project applies MLOps to predict concrete compressive strength (MPa) using regression models. It covers exploratory data analysis, model training, hyperparameter tuning, MLflow experiment tracking, FastAPI, Docker and continuous integration.

**Dataset and exploratory data analysis**
The dataset is available at concrete.csv. It contains 1,030 observations, eight input features (cement, blast furnace slag, fly ash, water, superplasticizer, coarse aggregate, fine aggregate and age) and one target variable (concrete compressive strength in MPa).

During Streamlit EDA, 25 duplicate records were removed, leaving 1,005 observations with no missing values. Cement had the strongest positive correlation with strength (0.49), strength generally increased with age, and water had a negative correlation with strength (-0.27).

**Model comparison and tuning**
The Streamlit experiments used an 80:20 train-test split and five-fold cross-validation.

Model	CV RMSE (100 trees where applicable)
Baseline	16.028
Linear Regression	10.202
Decision Tree	7.426
Random Forest	5.501
Gradient Boosting	4.885
Gradient Boosting was selected for further tuning.
Trees	CV RMSE	Test MAE	Test RMSE	Test R²
100	4.8852	3.0001	4.4969	0.9322
200	4.7081	2.8068	4.3426	0.9368
300	4.6757	2.7221	4.2811	0.9386
