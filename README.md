# Machine Learning, NLP & Time Series Project

This project demonstrates the application of multiple data science techniques including:

- Customer Segmentation (Clustering)
- Supervised Learning (Classification & Regression)
- Natural Language Processing (Sentiment Analysis)
- Time Series Forecasting

The goal was to compare different models for each problem, evaluate performance using appropriate metrics, and select the best model based on both accuracy and business interpretability.

---

# Project Overview

This project is divided into five main sections:

1. Customer Segmentation (Clustering)
2. Classification Modeling
3. Regression Modeling
4. Sentiment Analysis (NLP)
5. Time Series Forecasting

---

# Customer Segmentation (Clustering)

### Models Used:
- K-Means (k=3)


### Evaluation Metric:
- Silhouette Score

### Results:
K=2, Silhouette=0.8765846412843014
K=3, Silhouette=0.8731719754964355
K=4, Silhouette=0.7707511546123378
K=5, Silhouette=0.7511655637071014

### Final Selection:
K-Means (k=3) was selected due to better business interpretability and more actionable customer groups.

---

# Classification Modeling

### Models Compared:
- Logistic Regression
- Decision Tree
- Random Forest
- 
### Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1 Score

### Results:
Classification Model Evaluation


Random Forest achieved the highest overall performance with strong positive class recall (84%), meaning it effectively identifies satisfied customers.

However, performance on the negative class remains moderate across all models, with negative recall ranging between 40–49%.

This indicates that while the model is effective at detecting positive reviews, additional techniques such as class balancing or threshold tuning may improve detection of dissatisfied customers.



### Final Selection:
Random Forest was selected as the final classification model due to its superior overall performance and robustness.


---

# Regression Modeling

### Models Compared:
- Linear Regression
- Random Forest Regressor

### Evaluation Metrics:
- MAE
- RMSE
- R² Score

### Results:
- Random Forest Regressor achieved lower MAE and RMSE
- Higher R² score compared to Linear Regression

### Final Selection:
Random Forest Regressor was selected due to better predictive accuracy and ability to capture non-linear patterns.

---

# NLP – Sentiment Analysis

### Task:
Classify customer reviews into:
- Positive
- Negative

### Preprocessing:
- Text cleaning
- Lowercasing
- Stopword removal
- TF-IDF Vectorization 

### Models Compared:
- Logistic Regression
- RandomForestClassifier

### Results:
LogisticRegression achieved the best performance with highest accuracy and balanced F1-score.

---

# Time Series Forecasting

### Task:
Forecast future revenue.

### Steps:
- MonthlyRevenue
- Stationarity testing (ADF Test)
- Train-test split
- Model comparison

### Models Compared:
- ARIMA
- SARIMA
- Prophet

### Evaluation Metrics:
- MAE
- RMSE

### Results:
- ARIMA achieved the lowest RMSE.
- SARIMA was selected due to its ability to model seasonality.
- Final model used for 12-month future forecasting.

---

# Key Skills Demonstrated

- Data Cleaning & Preprocessing
- Feature Engineering
- Model Comparison
- Evaluation Metrics
- Ensemble Learning
- NLP with TF-IDF
- Time Series Forecasting
- Business Interpretation of Models

---

# How to Run

1. Clone the repository
2. Install dependencies:

   pip install -r requirements.txt

3. Open and run the Jupyter notebooks in order.

---

# Final Conclusion

- Ensemble methods (Random Forest) consistently performed best in classification and regression tasks.
- K-Means provided actionable customer segmentation.
- NLP models successfully classified customer sentiment using TF-IDF features.
- SARIMA was selected for forecasting due to seasonality modeling capability.

This project demonstrates end-to-end application of machine learning, NLP, and time series modeling techniques on real-world structured and unstructured data.