💊 Supplement Sales – Weekly Data EDA (2020–2025)
📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on a weekly supplement sales dataset (2020–2025) to uncover key business insights, sales trends, seasonal patterns, and customer preferences.
The dataset covers supplement sales from USA, UK, and Canada, making it possible to study regional market behavior.
We use Pandas, NumPy, Matplotlib, and Seaborn for data cleaning, preprocessing, and visualization.

🎯 Objectives

1.Analyze weekly sales performance across product categories.
2.Compare regional sales trends in USA, UK, and Canada.
3.Identify top-performing supplements and brands.
4.Detect seasonality and sales spikes over time.
5.Understand pricing and revenue contribution by product and region.
6.Provide business recommendations for marketing and inventory planning.

📂 Dataset

The dataset contains weekly supplement sales records from 2020–2025, with the following key features:

#Week → Week number or date of sales record
#Product → Supplement product name
#Category → Product category/type (e.g., Protein, Vitamins, Minerals)
#Units_Sold → Number of units sold per week
#Revenue → Weekly revenue generated
#Price → Average selling price per unit
#Region → Sales location (USA, UK, Canada)

🔄 Workflow
1️⃣ Data Cleaning

1.Handled missing values in sales, price, and revenue.
2.Converted Week column into datetime format.
3.Removed/treated outliers in sales and revenue.

2️⃣ Exploratory Data Analysis (EDA)

1.Weekly Trends → Line plots for sales/revenue growth across 2020–2025.
2.Regional Analysis → Compared USA, UK, and Canada markets.
3.Category Performance → Bar plots to compare sales across supplement categories.
4.Top Products → Identified highest-selling products over time.
5.Seasonality Check → Looked for annual/quarterly peaks.
6.Correlation Study → Heatmap between Price, Units_Sold, and Revenue.

3️⃣ Visualizations

1.Line Charts → Weekly sales & revenue trends (2020–2025).
2.Bar Charts → Product category & region comparisons.
3.Boxplots → Outlier detection in revenue & prices.
4.Heatmaps → Correlation between sales features.

📊 Key Findings
📈 Sales Performance

1.USA leads in total sales, followed by UK and Canada.
2.Certain supplement categories (e.g., Proteins & Vitamins) dominate across all regions.
3.Sales volume shows seasonal peaks (e.g., New Year fitness season, summer).

💰 Revenue Insights

1.A handful of products contribute to majority of revenue (Pareto principle 80/20).
2.Canada shows slightly higher average selling prices than USA and UK.

🛒 Customer Behavior

1.Budget-friendly supplements sell in higher volumes, while premium products contribute higher margins.
2.Promotional weeks cause sharp sales spikes.

🎯 Recommendations
✅ For Business Owners

1.Focus marketing campaigns on top-selling supplements during seasonal peaks.
2.Expand distribution in UK & Canada, where premium pricing works well.
3.Optimize inventory planning to meet demand surges (e.g., January fitness season).

✅ For Pricing Strategy

1.Keep competitive pricing for budget-conscious customers in USA.
2.Leverage premium pricing in Canada where customers accept higher costs.

🔮 Future Work

1.Develop forecasting models (ARIMA, Prophet, LSTM) to predict sales.
2.Perform market basket analysis to detect cross-selling opportunities.
3.Build an interactive dashboard (Streamlit/Power BI/Tableau) for live tracking.
Price → Average selling price per unit

Region → Sales location (USA, UK, Canada)
