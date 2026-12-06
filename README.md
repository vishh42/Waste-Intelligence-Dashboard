# 🌍 Waste Intelligence Dashboard
### Turning Urban Waste Data into Smarter, Data-Driven Decisions

An interactive analytics and forecasting dashboard designed to explore urban municipal waste generation, identify city-level trends, and estimate daily waste generation using data-driven techniques.

The project brings together **Big Data Processing, Machine Learning, and Interactive Data Visualization** to demonstrate how analytics can support smarter waste-management planning.

## 🚀 Project Highlights

- **Interactive Analytics:** Explore waste-generation patterns across multiple cities using interactive charts and visualizations.
- **City-Level Intelligence:** Compare waste generation, population trends, and city-wise performance.
- **Time-Based Analysis:** Discover monthly and seasonal variations in municipal waste generation.
- **Dynamic Filters:** Filter the dashboard by city and date range to focus on specific observations.
- **Dataset Explorer:** Search and explore records, upload custom CSV data, and copy selected records in CSV format.
- **Waste Forecasting:** Experiment with city, date, population, temperature, and rainfall inputs to estimate daily waste generation.
- **Visual Insights:** Explore city analytics, model evaluation gauges, historical comparisons, and project reports.

## 🎯 The Problem We Are Addressing

Urbanization and population growth are increasing the complexity of municipal waste management. Without reliable estimates of future waste generation, cities can face challenges in planning collection vehicles, allocating resources, and managing disposal capacity.

This project explores how historical patterns, population information, seasonal factors, and environmental conditions can be used to make waste-generation analysis more informed and accessible.

## 🧠 Machine Learning Approach

The associated forecasting workflow uses **Apache Spark and PySpark MLlib** to process data and build a Linear Regression model.

The workflow includes:

1. Data generation and ingestion
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Feature engineering and seasonal analysis
5. Model training using a Spark ML Pipeline
6. Model evaluation and prediction

The dashboard also provides an interactive, in-browser forecasting experience for exploring different input scenarios.

## 📊 Model Evaluation

Recorded results from the PySpark model's test-set evaluation:

| Metric | Result |
|---|---:|
| R² Score | 0.9926 |
| Pearson Correlation | 0.9963 |
| MAPE | 3.2377% |

*Important: These results were obtained using a synthetic dataset. They demonstrate performance on the generated test data and should not be interpreted as validated real-world forecasting accuracy.*

## 🛠️ Technology Stack

**Dashboard:** HTML5, CSS3, JavaScript, Plotly.js

**Data Engineering & Machine Learning:** Python, Apache Spark, PySpark, Spark MLlib

**Data Analysis:** Pandas, NumPy, Matplotlib

**Development & Exploration:** Jupyter Notebook

## 🏙️ Dataset Overview

The bundled sample dataset models five Indian cities:

- Delhi
- Mumbai
- Bengaluru
- Chennai
- Kolkata

It covers the period from **January 2022 to December 2024** and includes variables such as date, city, population, daily waste quantity, collection vehicles, temperature, and rainfall.

The dataset is synthetic and reproducibly generated for project development and evaluation.

## ▶️ Run the Dashboard

1. Clone this repository:

   ```bash
   git clone https://github.com/vishh42/Waste-Intelligence-Dashboard.git
   ```

2. Open the project folder:

   ```bash
   cd Waste-Intelligence-Dashboard
   ```

3. Open `index.html` in your browser.

The dashboard uses Plotly.js through a CDN, so an internet connection is required to load its charts.

## 🔮 Future Enhancements

- Integration with real-world municipal waste datasets.
- Deployment of the trained PySpark model through a prediction API.
- Time-series forecasting and advanced machine learning models.
- Real-time data ingestion and monitoring.
- Ward-level waste analysis and resource-allocation insights.
- Cloud deployment with automated data updates.

## 💡 Why This Project Matters

Waste management is not only about collecting and disposing of waste; it is also about understanding patterns, anticipating demand, and making better operational decisions.

**Waste Intelligence Dashboard demonstrates how Big Data, Machine Learning, and interactive analytics can work together to turn raw urban data into meaningful insights.**

---
Link : file:///Users/apple/Downloads/Waste%20Intelligence%20Dashboard.html

⭐ **If you find this project interesting, consider giving the repository a star!**

Built with a focus on data-driven problem solving, analytical thinking, and practical machine learning applications.
