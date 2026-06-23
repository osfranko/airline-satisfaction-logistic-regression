# Airline Customer Satisfaction Prediction using Logistic Regression

**A Machine Learning Project using Python & Scikit-learn**

---

## Project Overview

This project builds a **Binomial Logistic Regression** model to predict whether an airline passenger is **satisfied** or **dissatisfied** based on survey responses. 

The main objective is to identify the key factors driving customer satisfaction and provide actionable business recommendations to help the airline improve service quality and customer retention.

---

## Dataset

- **Total Records**: 129,880 passenger survey responses
- **Target Variable**: `satisfaction` (Binary: Satisfied vs Dissatisfied)
- **Features**: 21 variables including passenger demographics, flight information, and service quality ratings (e.g., Inflight entertainment, Seat comfort, Delays, etc.)

---

## Methodology

The project follows these key steps:

- Data loading and exploratory analysis
- Data cleaning and missing value handling
- Feature engineering with One-Hot Encoding for categorical variables
- Train-test split (80/20 stratified)
- Feature scaling using StandardScaler
- Training a Logistic Regression model
- Model evaluation using Confusion Matrix, Precision, Recall, and ROC-AUC
- Coefficient interpretation to find key satisfaction drivers

---

## Model Performance

**Test Set Results:**

- **Accuracy**: 83%
- **Precision**: 0.84
- **Recall**: 0.84
- **F1-Score**: 0.84
- **ROC-AUC**: **0.9035**

The model demonstrates strong predictive performance with good balance between Precision and Recall.

---

## Key Insights

### Top Drivers of Passenger Satisfaction

**Strongest Positive Factors:**
- Inflight entertainment (Highest impact)
- Seat comfort
- On-board service
- Checkin service
- Ease of Online booking

**Strongest Negative Factors:**
- Disloyal Customer status
- Economy class travel
- Personal travel purpose
- Arrival delays
- Food and drink quality

---

## Business Recommendations

Based on the model analysis, the airline should prioritize the following areas:

- **Invest heavily in Inflight Entertainment** – This is the most influential factor for passenger satisfaction.
- Improve **Seat Comfort** and **On-board Service** quality.
- Enhance the **digital experience** (Online booking and boarding processes).
- Develop targeted **loyalty programs** to convert disloyal customers.
- Focus on minimizing **flight delays**, particularly arrival delays.
## Technologies Used
- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib & Seaborn
- Jupyter Notebook

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/osfranko/airline-satisfaction-logistic-regression.git
