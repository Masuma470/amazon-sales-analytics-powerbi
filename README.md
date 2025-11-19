
# 📊 Amazon Sales Analytics Dashboard

A concise Power BI project analyzing Amazon sales performance across regions, categories, and customers. The report leverages DAX measures, interactive visuals, and clean data modeling to uncover key business insights.

![Dashboard Preview](Screenshot.png)


## 📁 Project Files

* **Amazon_Sales_Analytics.pbix** – Final Power BI dashboard
* **Amazon 1 Final.xlsx** – Cleaned dataset
* **Screenshot.png** – Dashboard preview
* **README.md** – Documentation

---

## 📊 Dataset Summary

**3,203 rows · 13 columns**
Includes order details, customer geography, product categories, sales, quantity, and profit.

---

## 🛠 Core DAX Measures

```DAX
Total Sales = SUM('Amazon'[Sales])
Total Profit = SUM('Amazon'[Profit])
Total Orders = DISTINCTCOUNT('Amazon'[Order ID])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```

---

## 📈 Dashboard Highlights

* KPI cards for Sales, Profit, Orders
* Monthly sales trend analysis
* Category-wise revenue breakdown
* State-wise profit performance
* Sales vs. Target gauge

---

## 🔍 Key Insights

* California is the top profit-generating state
* Chairs and Phones contribute major revenue
* Clear seasonal sales peaks
* Regional profitability varies widely

---

## 🚀 How to Use

Download and open the `.pbix` file in **Power BI Desktop** (ensure dataset path is correct).