
# 📊 London Housing Data Analysis

## 🎯 Project Overview

This project focuses on **data preprocessing, transformation, and exploratory data analysis (EDA)** using Python. The main objective is to clean the dataset, extract meaningful features, and generate insights related to housing prices and crime distribution across different areas in England.

The workflow begins with converting raw data into a structured format, followed by feature engineering to enhance the dataset. After cleaning unnecessary columns, various analytical techniques such as filtering, grouping, and aggregation are applied to uncover trends and patterns.

This project demonstrates how real-world datasets can be processed and analyzed to support better decision-making and gain valuable insights into housing trends and crime statistics.

---

## 📁 Dataset

The dataset used in this project contains information about:

* Housing prices 🏠
* Crime rates 🚔
* Area-wise data 📍
* Time-based records 📅

It provides a comprehensive view of housing and crime patterns in England.

---

## 🛠️ Tasks Performed

### 1️⃣ Data Type Conversion

* Converted the **'Date'** column into **Date-Time format**

---

### 2️⃣ Feature Engineering

* Created **'year'** column from Date
* Added **'month'** column as the second column

---

### 3️⃣ Data Cleaning

* Removed columns:

  * `year`
  * `month`

---

### 4️⃣ Filtering Records

* Extracted records where **'No. of Crimes' = 0**
* Counted total number of such records

---

### 5️⃣ Price Analysis (Year-wise)

* Found **maximum and minimum average_price per year** in England

---

### 6️⃣ Crime Analysis (Area-wise)

* Identified **maximum and minimum crimes per area**

---

### 7️⃣ Conditional Aggregation

* Counted records for each area where:

  * `average_price < 100000`

---

## 📊 Tools & Technologies Used

* Python 🐍
* Pandas 📊
* Jupyter Notebook 📓

---

## 📂 Project Structure

```bash id="g89nq7"
📁 London-Housing-Data-Analysis
│-- 📄 README.md
│-- 📊 London Housing Data.csv
│-- 📓 Projectt_5.ipynb
```

---

## ▶️ How to Run the Project

1. Clone the repository:

```bash id="o3jclp"
git clone https://github.com/sriumamaheswari-pureti/London-Housing-Data-Analysis.git
```

2. Install dependencies:

```bash id="jztsrq"
pip install pandas
```

3. Open and run:

```bash id="2v5q4q"
Projectt_5.ipynb
```

---

## 📌 Key Insights

* Time-based features improve analysis
* Housing prices vary across years and locations
* Crime rates differ by area
* Filtering helps identify low-cost regions

---

## 🚀 Future Enhancements

* Add visualizations (Matplotlib / Seaborn / Power BI)
* Build predictive models for housing prices
* Create interactive dashboards
* Perform advanced statistical analysis
* Improve data cleaning techniques

---

## 🙌 Author

**Pureti.Sri Uma Maheswari**
