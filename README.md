# 📈 Yes Bank Stock Price Analysis & Prediction

A data science project exploring **Yes Bank’s historical stock prices** through **Exploratory Data Analysis (EDA)** and building a **predictive model** to forecast future closing prices.  
This repository demonstrates skills in **data wrangling, visualization, statistical analysis, and machine learning modeling**.

---

## 📑 Table of Contents
1. [Project Overview](#project-overview)  
2. [Dataset](#dataset)  
3. [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)  
4. [Feature Engineering](#feature-engineering)  
5. [Modeling](#modeling)  
6. [Results](#results)  
7. [How to Run](#how-to-run)  
8. [Future Work](#future-work)  
9. [Contact](#contact)  

---

## 🔍 Project Overview
The goal of this project is to analyze Yes Bank’s stock price trends and build a model that can predict future closing prices.  
Key highlights:
- Cleaned and preprocessed raw stock price data.
- Conducted EDA to uncover trends, volatility, and correlations.
- Engineered lag features and rolling averages for time series modeling.
- Built and evaluated predictive models.

---

## 📊 Dataset
- **Source**: Historical Yes Bank stock prices (2005–2020).  
- **Columns**: Date, Open, High, Low, Close.  
- **Size**: ~15 years of monthly data.  

---

## 🔎 Exploratory Data Analysis (EDA)
- Checked for missing values and duplicates.  
- Visualized stock price trends over time.  
- Created lag features (`Close_lag_1`, `Close_lag_2`, etc.).  
- Applied rolling averages (`Rolling_Mean_3`, `Rolling_Mean_7`) to smooth volatility.  
- Correlation analysis between Open, High, Low, and Close.  

---

## ⚙️ Feature Engineering
- Lag features for autoregressive modeling.  
- Rolling mean features for trend detection.  
- Normalization and scaling for model input.  

---

## 🤖 Modeling
- Implemented regression models (Linear Regression, Random Forest).  
- Compared performance using metrics like RMSE and R².  
- Selected the best model for prediction.  

---

## 📈 Results
- Visualized actual vs. predicted closing prices.  
- Demonstrated predictive capability with reasonable accuracy.  
- Showed how lag and rolling features improve model performance.  

---

## 🚀 How to Run
1. Clone the repository:  
   ```bash
   git clone https://github.com/yourusername/yesbank-stock-analysis.git
   cd yesbank-stock-analysis

## creator
1. Name - Amninder singh
