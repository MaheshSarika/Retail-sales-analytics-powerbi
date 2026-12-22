# 📊 Business Sales Analysis Dashboard (Power BI)

An end-to-end Business Intelligence dashboard built in Power BI to analyze **$9.77M in sales** and **13.05K orders** (2004 dataset) across products, countries, and customer demographics.

## 🎯 Business Problem
Retail decision-makers lacked a unified view to track sales performance, tax impact, product category contribution, and customer demographics across multiple countries. Reporting was fragmented, making it difficult to identify:
- Which product categories and sub-categories drive the majority of revenue
- Which countries and customer segments contribute most to sales
- Monthly/quarterly trends and sudden revenue drops
- Customer demographic patterns (Gender, Marital Status, Occupation)

## 💡 Solution
Built a 3-page interactive Power BI report with dynamic slicers (Year, Qtr, Month, Country, Category, Sub-Category, Product Name, Gender, Occupation) providing drill-down capabilities across Sales, Product, and Customer views.

## 📈 Key KPIs (2004 Overall)
| Metric | Value |
|---|---|
| Total Sales | $9.77M |
| Total Tax | $781.67K |
| Sales + Tax | $10.55M |
| Total Orders | 13.05K |
| Total Customers | 11.38K |

## 📄 Dashboard Pages

### Page 1: Sales Analysis (Overview)
- KPI Cards: Total Sales, Total Tax, Sales+Tax, Orders
- Sales Trend & Orders Trend line charts (Jan–Jul 2004)
- Category breakdown: Bikes ($9.16M), Accessories ($407.05K), Clothing ($201.52K)
- Sales by Country clustered bar chart (Australia, Canada, France, Germany, UK, US)

### Page 2: Product Analysis
- Top Products in Country (bar chart)
- Category / Sub-Category matrix with Sales Amount, Tax Amount, Sales+Tax
- Monthly product performance table with conditional arrows (▲/▼)
- Top sub-categories: Mountain Bikes ($38.1M), Road Bikes ($29.2M), Touring Bikes ($24.3M)

### Page 3: Customer Analysis
- Total Customers (11.38K) with Gender & Marital Status splits
- Customer Count Trend (Gender & Marital Status)
- Customer segmentation table (Category, MaritalStatus, Occupation, Gender, Sales)
- Customers by Occupation (Professional: 5,520; Skilled Manual: 4,577; Management: 3,075)
- Top Customers bar chart (Franklin Xu: $8.4K, Willie Xu: $7.1K, etc.)

## 🔍 Key Business Insights
1. **Bikes dominate revenue**: Bikes contribute ~$9.16M (93.7% of total sales), while Clothing ($201.5K) and Components are minimal — heavy category concentration risk.
2. **United States & Australia lead**: US is the top country in almost every month (peaking ~$720K in May 2004), followed by Australia.
3. **Sharp July 2004 drop**: Sales fell from $1.9M (Jun) to $0.0M in July; Orders dropped from 2.2K to 1.0K — requires data validation or root-cause analysis.
4. **Customer balance**: Gender split is nearly equal — Male 49.91% ($4.88M) vs Female 50.09% ($4.89M).
5. **Married customers spend more**: Married 53.27% ($5.21M) vs Single 46.73% ($4.57M).
6. **Professionals are core buyers**: Professional occupation has 5,520 customers and drives the highest sales ($9.3M in top row segment).
7. **Top sub-categories**: Mountain Bikes ($38.1M), Road Bikes ($29.2M), Touring Bikes ($24.3M) — premium bikes are the primary revenue engine.

## 🛠️ Tech Stack & Skills Demonstrated
- **Power BI Desktop**: DAX measures, data modeling, interactive slicers, bookmarks/navigation
- **Power Query**: Data cleaning, transformation, column standardization
- **Data Visualization**: KPI cards, line/bar/combo charts, matrices, donut charts
- **Business Analysis**: KPI definition, trend analysis, customer segmentation

## 📁 Repository Structure
