# 📊 Zepto Loss Analysis Dashboard  

This project focuses on analyzing **sales, costs, and profitability** for **Zepto** using **Power BI**, **DAX**, and **Excel**.  
The goal was to identify the main **loss drivers** and generate **actionable insights** to improve operational efficiency and profitability.

---

## 🧠 Project Overview  

- Developed an **interactive Power BI dashboard** to visualize key financial and operational metrics.  
- Used **Power Query** for data transformation and relationship modeling.  
- Created **DAX measures** to calculate KPIs such as revenue, cost, profit margin, and wastage %.  
- Designed insightful visuals for city-wise, category-wise, and product-level performance tracking.  
- Delivered business insights that helped identify wastage and inefficiencies impacting profit margins.

---

## 🛠️ Tools & Technologies  

- **Power BI** – Dashboard creation, DAX measures, data modeling  
- **Power Query** – Data cleaning, transformation, and merging  
- **Excel** – Data preprocessing and validation  

---

## 📈 Key Features  

- KPIs: **Revenue**, **Profit Margin %**, **Cost-to-Revenue Ratio**, **Wastage %**  
- Interactive slicers for **City**, **Product Category**, and **Month**  
- Trend analysis of profit margin over time  
- Drill-through reports for detailed product and location-level analysis  
- Dynamic visuals for cost and wastage breakdown  

---

## 🧩 Files Included  

- `Zepto_loss_analysis.pbix` → Power BI project file  

---

## 📈 DAX Highlights  
```DAX
Total Revenue = SUMX(Orders, Orders[Quantity] * Orders[Selling Price])
Profit Margin % = DIVIDE([Profit], [Total Revenue], 0) * 100
Wastage % = DIVIDE(SUM(Wastage[Wastage Units]), SUM(Orders[Quantity]), 0) * 100

💡 Insights & Outcomes

Identified high wastage and excessive discounts as key loss contributors.

Suggested improvements in inventory control and discount strategy.

Improved visibility of KPIs and financial performance through real-time dashboards.

Reduced manual reporting time by approximately 30% through automated Power BI insights.

🖼️ Dashboard Preview

![Zepto Loss Analysis Dashboard](![executive summary](https://github.com/user-attachments/assets/1e8e1d35-6780-4804-815a-bf2cc60d91e5)
)

⚙️ How to Use

Download the Power BI file: Zepto_loss_analysis.pbix
Open it using Microsoft Power BI Desktop.
Explore visuals using slicers for City, Product Category, and Month.
Navigate between report pages to view performance and wastage insights.


🔖 Tags / Topics

powerbi data-analysis dax data-visualization business-intelligence analytics-project dashboard

dashboard

👩‍💻 Author

Shivangi Singh
📍 Navi Mumbai, India
🔗 LinkedIn
📧 shivangisingh486@gmail.com
