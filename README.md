

---

# 🌾 Sugarcane Production – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project performs a comprehensive **Exploratory Data Analysis (EDA)** on global sugarcane production data using **Python**. The goal is to clean raw agricultural data, uncover production patterns across countries and continents, and derive meaningful insights through statistical analysis and visualizations.

The analysis highlights **top sugarcane-producing countries**, land utilization, yield efficiency, and regional production dominance.

---

## 🎯 Objectives

* Clean and preprocess raw sugarcane production data
* Analyze production, acreage, yield, and per-capita production
* Identify top producers and production concentration
* Detect and interpret outliers in agricultural output
* Visualize insights using industry-standard plotting libraries

---

## 📂 Dataset

* **Source:** List of Countries by Sugarcane Production (CSV)
* **Granularity:** Country-level data
* **Key Columns:**

  * Country
  * Continent
  * Production (Tons)
  * Production per Person (Kg)
  * Acreage (Hectare)
  * Yield (Kg/Hectare)

---

## 🧹 Data Cleaning & Preparation

The following steps were performed:

* Removed unnecessary columns
* Handled missing values by dropping incomplete records
* Cleaned numeric columns (removed separators, fixed decimal formats)
* Renamed columns for clarity and consistency
* Converted all numerical fields to appropriate data types

---

## 📊 Exploratory Data Analysis

### 🔹 Univariate Analysis

* Distribution of sugarcane production by continent
* Summary statistics for production, yield, and acreage
* Box plots to identify outliers

### 🔹 Outlier Analysis

* Outliers were intentionally **retained**, as they represent countries with exceptionally high production and provide meaningful insights

### 🔹 Distribution Analysis

* Histograms and density plots for all numerical variables
* Violin plots to observe data spread and skewness

---

## 🔗 Bivariate Analysis & Insights

### 🌍 Top Sugarcane Producers

* **Brazil, India, and China** together contribute **~65% of global sugarcane production**
* Brazil is the **largest producer worldwide**

### 🌱 Land Utilization

* Comparison of countries with the highest acreage under sugarcane cultivation

### ⚙️ Yield Efficiency

* Identification of countries with the highest yield per hectare

---

## 📈 Visualizations Used

* Bar charts
* Pie charts
* Box plots
* Distribution plots
* Violin plots

All visualizations were created using **Matplotlib** and **Seaborn**.

---

## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:**

  * Pandas
  * NumPy
  * Matplotlib
  * Seaborn

---

## 🚀 How to Run the Project

```bash
# Clone the repository
git clone https://github.com/your-username/sugarcane-eda.git

# Navigate to the project directory
cd sugarcane-eda

# Install required libraries
pip install pandas numpy matplotlib seaborn

# Run the script
python sugarcane_eda.py
```

---

## 📌 Key Takeaways

* Sugarcane production is highly concentrated among a few countries
* Large acreage does not always imply higher yield
* Agricultural efficiency varies significantly across regions

---



