# FUTURE_ML_01
# 📊 Sales Forecasting Using Python and Tableau

## 📌 Project Overview

This project focuses on analyzing historical retail sales data and forecasting future sales using Python and Machine Learning. The project uses the **UCI Online Retail dataset** to clean and analyze sales transactions, create time-based features, build a forecasting model, evaluate its performance, and visualize future sales.

The final results are presented through Python visualizations and an interactive **Tableau dashboard** designed to communicate sales trends and forecasts to non-technical stakeholders.

---

## 🎯 Objectives

- Clean and prepare historical retail sales data.
- Create time-based features such as month, year, quarter, and season.
- Analyze monthly sales trends.
- Build a sales forecasting model using Linear Regression.
- Evaluate the model using MAE, RMSE, and MAPE.
- Forecast sales for the next 6 months.
- Create visualizations to compare actual and predicted sales.
- Develop a Tableau dashboard for business users.
- Provide insights that can support sales and inventory planning.

---

## 📂 Dataset

**Dataset:** UCI Online Retail Dataset

The dataset contains retail transaction records with information such as:

- Invoice Number
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

A new `Sales` column was created using:

**Sales = Quantity × Unit Price**

The original dataset is not included in this repository because of file size and repository-management considerations.

---

## 🛠️ Tools & Technologies

- **Python**
- **Google Colab / Jupyter Notebook**
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Scikit-learn** – Machine learning and forecasting
- **Tableau** – Dashboard and business visualization
- **GitHub** – Project version control and portfolio

---

## 🔄 Project Workflow

```text
Raw Retail Data
       ↓
Data Cleaning
       ↓
Feature Engineering
       ↓
Monthly Sales Aggregation
       ↓
Train-Test Split
       ↓
Linear Regression Model
       ↓
Model Evaluation
       ↓
6-Month Sales Forecast
       ↓
Python Visualizations
       ↓
Tableau Dashboard
```

---

## 🧹 Data Cleaning

The following preprocessing steps were performed:

- Removed records with missing product descriptions.
- Removed duplicate records.
- Converted `InvoiceDate` into datetime format.
- Removed transactions with negative or zero quantity.
- Removed transactions with zero or negative unit prices.
- Created a `Sales` column from quantity and unit price.

```python
df["Sales"] = df["Quantity"] * df["UnitPrice"]
```

---

## 📅 Feature Engineering

Time-based features were created from the invoice date, including:

- Year
- Month
- Month Name
- Quarter
- Day
- Day of Week
- Season

The data was then aggregated into **monthly sales** to identify long-term sales trends.

---

## 🤖 Forecasting Model

A **Linear Regression** model was used as the baseline forecasting model.

The model uses a time index to learn the overall sales trend:

```text
Time Index → Sales
```

The historical data was divided into training and testing sets using an **80/20 time-based split**.

The model was then used to predict sales for the testing period and forecast sales for the **next 6 months**.

---

## 📏 Model Evaluation

The forecasting model was evaluated using:

### Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted sales.

### Root Mean Squared Error (RMSE)

Measures prediction error while giving greater importance to larger errors.

### Mean Absolute Percentage Error (MAPE)

Measures prediction error as a percentage of actual sales.

The evaluation results are available in:

```text
sales-forecasting-online-retail/outputs/model_evaluation.csv
```

---

## 📈 Visualizations

### Monthly Historical Sales

Shows the overall monthly sales trend.

![Monthly Sales](sales-forecasting-online-retail/visualisations/monthly_sales.png)

### Actual vs Predicted Sales

Compares actual sales with the model's predicted sales during the testing period.

![Actual vs Predicted](sales-forecasting-online-retail/visualisations/actual_vs_predicted.png)

### Future Sales Forecast

Shows historical sales together with the forecast for the next six months.

![Future Forecast](sales-forecasting-online-retail/visualisations/future_forecast.png)

---

## 📊 Tableau Dashboard

The Tableau dashboard presents the forecasting results in a business-friendly format.

### Dashboard Includes

- Total Sales
- Average Monthly Sales
- Forecasted Sales
- Forecast Period
- Historical Sales Trend
- Actual vs Forecast Sales
- Seasonal Sales Analysis

Dashboard screenshot:

![Sales Forecasting Dashboard](sales-forecasting-online-retail/tableau/sales_forecasting_dashboard.png)

---

## 💼 Business Use Case

Sales forecasting can help businesses make better decisions about:

- Inventory planning
- Stock replenishment
- Sales target setting
- Demand planning
- Resource allocation
- Seasonal planning
- Business strategy

For example, if the forecast indicates increasing sales in upcoming months, a business can prepare inventory and resources in advance.

---

## 📁 Project Structure

```text
sales-forecasting-online-retail/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── README.md
│   └── monthly_sales.csv
│
├── notebooks/
│   └── sales_forecasting.ipynb
│
├── src/
│   └── sales_forecasting.py
│
├── outputs/
│   ├── sales_forecast.csv
│   └── model_evaluation.csv
│
├── visualizations/
│   ├── monthly_sales.png
│   ├── actual_vs_predicted.png
│   └── future_forecast.png
│
└── tableau/
    └── sales_forecasting_dashboard.png
```

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Arshiya-Projects/sales-forecasting-online-retail.git
```

### 2. Open the project folder

```bash
cd sales-forecasting-online-retail
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

Open:

```text
notebooks/sales_forecasting.ipynb
```

Run the cells in order to perform data cleaning, feature engineering, forecasting, evaluation, and visualization.

---

## 📦 Requirements

The main Python libraries used in this project are:

```text
pandas
numpy
matplotlib
scikit-learn
openpyxl
jupyter
```

---

## 🚀 Future Improvements

The current project uses Linear Regression as a baseline forecasting model. Future improvements could include:

- ARIMA / SARIMA
- Prophet
- Random Forest Regression
- XGBoost
- Lag-based features
- Rolling averages
- More detailed seasonality analysis
- Hyperparameter tuning
- Comparison of multiple forecasting models

---

## 👩‍💻 Author

**Arshiya Chaudhary**

B.Sc. Data Science Student

Interested in **Data Analytics, Business Intelligence, Python, SQL, Tableau, and Machine Learning**.

---

## ⭐ Project Highlights

**Skills demonstrated:**

`Python` `Pandas` `NumPy` `Scikit-learn` `Data Cleaning` `Feature Engineering` `Forecasting` `Data Visualization` `Tableau` `Business Analytics` `GitHub`
