# S&P 500 Index Forecasting using ARIMA and LSTM

## 📌 Project Overview
This project forecasts the S&P 500 Index using ARIMA and LSTM models. ARIMA modelling is conducted using the Box-Jenkins Methodology. Lastly, the two models are compared on forecasting performance. In this setting, ARIMA model performs better the LSTM model.

---

## 🎯 Objectives
- Build S&P 500 forecasting model using ARIMA and LSTM model
- Compare the two models using forecasting performance
 
---

## 🧾 Dataset Description
- **Key Variable:** S&P 500 Index time series since 2014
- **Time Period:** 2014-2025

> ⚠️ Note: Dataset is sourced from Yahoo Finance, which is available publicly 

---

## 🛠️ Methodology

### 1️⃣ Data Preparation
- Data extracted from Yahoo finance

### 2️⃣ Model Implemented
- LSTM
- ARIMA Model
  - Checking for stationarity
  - Box-Jenkins Methodology for Model selection
  - Residual diagnostics   

### 3️⃣ Forecasting and Model Comparison
 - Forecasting conducted using LSTM and ARIMA and compared using RMSE

---

## 🏆 Key Results

| Model | RMSE |
|------|-----|
| LSTM | 83.1 |
| ARIMA | 68.6 |

- ARIMA had a better forecasting performance than the LSTM model

<p align="center">
  <img src="https://github.com/siddharthverma3110/LSTM-ARIMA-Project-Python/blob/main/sp500_predictions.png"><br>
  <em>Figure 1: Forecasts from LSTM and ARIMA models</em>
</p>

---

## 🧰 Tech Stack
- **Programming:** Python  
- **Libraries:**  
  - pandas, numpy  
  - matplotlib, seaborn
  - statsmodel, tensorflow, keras  

---
## 📚 References

1. *Github Repositoty*<br>
      https://github.com/Joshwen7947/LSTM-Stock-Prediction-
2. *Geeks for Geeks*<br>
      https://www.geeksforgeeks.org/machine-learning/box-jenkins-methodology-for-arima-models/
   
---

## 👤 Author
**Siddharth Verma**  

