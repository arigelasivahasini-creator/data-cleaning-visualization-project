
# Data Cleaning & Visualization Project

## Project Title
Sales & Customer Insights Dashboard Using Python

## Objective
This project focuses on:
- Cleaning raw business data
- Handling missing values & outliers
- Exploratory Data Analysis (EDA)
- Creating visual dashboards
- Storytelling with insights

---

## Dataset Sources
- Kaggle: https://www.kaggle.com/datasets
- UCI ML Repository: https://archive.ics.uci.edu/ml/index.php
- Data.gov: https://data.gov

---

## Python Libraries
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

Optional:
```python
import plotly.express as px
```

---

## Step 1 — Load Dataset
```python
df = pd.read_csv("sales_data.csv")
print(df.head())
```

---

## Step 2 — Explore the Data
```python
print(df.info())
print(df.describe())
print(df.isnull().sum())
```

---

## Step 3 — Handle Missing Values

Remove missing rows:
```python
df.dropna(inplace=True)
```

Fill missing values:
```python
df['Sales'].fillna(df['Sales'].mean(), inplace=True)
```

---

## Step 4 — Remove Duplicates
```python
df.drop_duplicates(inplace=True)
```

---

## Step 5 — Detect Outliers
```python
Q1 = df['Sales'].quantile(0.25)
Q3 = df['Sales'].quantile(0.75)

IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

df = df[(df['Sales'] >= lower) & (df['Sales'] <= upper)]
```

---

## Step 6 — Data Visualization

### Sales Distribution
```python
plt.figure(figsize=(8,5))
sns.histplot(df['Sales'], kde=True)
plt.title("Sales Distribution")
plt.show()
```

### Monthly Sales Trend
```python
monthly_sales = df.groupby('Month')['Sales'].sum()

monthly_sales.plot(kind='line', figsize=(10,5))
plt.title("Monthly Sales Trend")
plt.ylabel("Revenue")
plt.show()
```

### Top Products
```python
top_products = df.groupby('Product')['Sales'].sum().sort_values(ascending=False)

top_products.head(10).plot(kind='bar')
plt.title("Top 10 Products")
plt.show()
```

### Correlation Heatmap
```python
sns.heatmap(df.corr(numeric_only=True), annot=True)
plt.title("Correlation Matrix")
plt.show()
```

---

## Dashboard Tools
- Streamlit: https://streamlit.io
- Tableau: https://www.tableau.com
- Power BI: https://powerbi.microsoft.com

---

## Example Insights
- Sales increased during holiday months.
- Product category X generated the highest profit.
- Region Y had the lowest customer retention.
- Outliers indicated unusually large enterprise orders.

---

## Folder Structure
```text
data-cleaning-project/
│
├── data/
│   └── sales_data.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── visuals/
│   └── charts/
│
├── dashboard/
│   └── app.py
│
└── README.md
```

---

## Skills Learned
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Visualization techniques
- Dashboard creation
- Business insight generation
- Python data stack

---

## Final Deliverables
1. Cleaned dataset
2. Jupyter Notebook
3. Visual charts
4. Dashboard/report
5. README documentation
6. Key business insights
