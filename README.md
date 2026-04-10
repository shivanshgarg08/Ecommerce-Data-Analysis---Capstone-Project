# 🛒 E-Commerce Sales Analysis (Python + Pandas)

> Analyzing 500K+ online retail transactions to uncover revenue trends, top markets, and best-selling products using Python and data visualization.

---

## 📌 Project Overview

This project focuses on solving real-world business problems using an E-Commerce dataset with 500,000+ rows. The data is cleaned and transformed using **Pandas**, and insights are generated using **Python-based data visualization**.

---

## 🗂️ Project Structure
Ecommerce-Analysis/
├── analysis.ipynb # Main analysis notebook
├── data.csv # Raw dataset
├── monthly_revenue.png # Chart: Monthly revenue trend
├── top_countries.png # Chart: Top countries by revenue
├── top_products.png # Chart: Best-selling products
└── README.md


---

## 🚀 Project Features

✅ Load and clean large CSV files (500K+ rows) using Python  
✅ Perform data cleaning — handle nulls, duplicates, cancelled orders  
✅ Solve business problems using Pandas groupby and aggregation  
✅ Create insightful visualizations using Matplotlib and Seaborn  
✅ End-to-end project — ideal for resume and interview portfolio  

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, automation |
| Pandas | DataFrame operations & analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts |
| Jupyter Notebook | Exploratory analysis |

---

## 💡 Business Problems Solved

- 📅 Which month generated the highest revenue?
- 🌍 Which countries are the top international markets?
- 🏆 Which products are the most sold?
- 👥 Who are the highest-value customers?
- 📉 What percentage of orders were cancelled?

---

## 🔍 Key Insights

- 📈 **November 2011** had the highest monthly revenue — driven by festive season demand
- 🌍 **Netherlands and EIRE** are the top international markets after the UK
- 🏆 **"White Hanging Heart T-Light Holder"** was the #1 best-selling product
- 👥 Top 10 customers contributed **~15% of total revenue**
- ❌ ~2% of orders were cancelled orders (removed from analysis)

---

## 📊 Visualizations

### 📈 Monthly Revenue Trend
![Monthly Revenue](monthly_revenue.png)

> Revenue peaked in **November 2011**, showing a clear festive season effect. This insight helps businesses plan inventory and marketing campaigns before October.

---

### 🌍 Top 10 Countries by Revenue
![Top Countries](top_countries.png)

> Netherlands, EIRE, and Germany are the strongest international markets, suggesting high potential for region-specific marketing campaigns.

---

### 🏆 Top 10 Best-Selling Products
![Top Products](top_products.png)

> Decorative and gifting items dominate the top sellers list, aligning with the festive-season revenue peaks seen in monthly trends.

---

## 🔄 Workflow
Raw CSV → Load with Pandas → Clean Data → EDA → Visualize → Insights



1. **Data Loading** — Read CSV with encoding fix (`ISO-8859-1`)
2. **Cleaning** — Remove nulls, duplicates, cancelled orders, negative values
3. **Feature Engineering** — Create `Revenue = Quantity × UnitPrice`
4. **EDA** — Monthly trends, country analysis, product ranking
5. **Visualization** — Line chart, bar charts, horizontal bar chart

---

## ▶️ How to Run

```bash
# Install dependencies
pip install pandas matplotlib seaborn jupyter

# Launch notebook
jupyter notebook analysis.ipynb
```

---

## 🔮 Future Enhancements

- 📊 Add a Streamlit interactive dashboard
- 📤 Export charts and tables to Excel report
- 🤖 Customer segmentation using RFM Analysis
- 🔮 Revenue forecasting using time series ML

---

## 👤 Author

**[Your Name]**  
🎓 B.Tech CSE (AI/ML) | GITAM, Meerut | 2027 Batch  
🔗 [GitHub Profile](https://github.com/shivanshgarg08)  
🔗 [LinkedIn](https://www.linkedin.com/in/shivansh-garg-49ba00230/)
