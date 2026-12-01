# Executive Sales & Profitability Overview (Tableau Dashboard)

🔗 **[Interact with the Live Dashboard on Tableau Public]([YOUR_TABLEAU_PUBLIC_SHARE_URL](https://public.tableau.com:9443/views/retail-sales-tableau-dashboard/ExecutiveSalesProfitabilityOverview?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))**

![Executive Sales & Profitability Overview](dashboard_preview.png)

---

## 📌 Project Overview
This interactive Tableau dashboard analyzes multi-year retail performance using the **Sample - Superstore** dataset (`$2.33M` in total revenue and `$292K` in total profit). Built for executive stakeholders, the dashboard consolidates top-line KPIs, monthly category revenue trajectories, regional profit performance, and top-performing SKUs into a single dynamic view.

## 🎯 Business Objectives
* **Track Top-Line Performance:** Monitor aggregate revenue (`$2,326,534`) and net profit (`$292,297`) at a glance.
* **Identify Seasonality & Growth Drivers:** Compare monthly revenue trends across *Technology*, *Furniture*, and *Office Supplies* to pinpoint seasonal demand spikes.
* **Evaluate Regional Profitability:** Rank geographic regions by net profit to identify high-margin territories versus underperforming markets.
* **Surface Core Revenue Assets:** Isolate the top 10 revenue-generating products to guide inventory and promotional prioritization.

## 💡 Key Insights
* **Regional Profit Disparity:** The **West** region leads company profitability (`~$108K`), followed closely by the **East** (`~$92K`), whereas the **Central** region lags significantly behind (`~$40K`), signaling an opportunity to audit regional discounting and shipping costs.
* **Technology Drives Peak Revenue:** While all three product categories follow strong Q4 seasonal surges (November–December), **Technology** consistently accounts for the sharpest single-month revenue spikes (peaking near `$50K` in late 2026).
* **High-Ticket Product Concentration:** The *Canon imageCLASS 2200 Advanced Copier* is the clear #1 revenue generator (`>$61K`), generating more than double the revenue of the #2 ranked product (*Fellowes PB500 Electric Punch Binding Machine*).

## 🛠️ Tools & Tableau Techniques Used
* **Tool:** Tableau Public 2026.3
* **Visualizations:** Executive KPI summary cards, continuous multi-series monthly line chart, diverging-color regional bar chart, and Top-N filtered horizontal product ranking.
* **Interactivity:** Cross-chart **Dashboard Filter Actions** (*Use as Filter*) allowing users to click any region, category, or product to dynamically slice the entire dashboard.
* **Data Hygiene & Design:** Custom currency formatting, descending visual hierarchy sorting, decluttered axis/field headers, and responsive dashboard sizing.

## 📂 Repository Contents
* `README.md` — Project documentation, business context, and analytical takeaways.
* `dashboard_preview.png` — High-resolution static preview of the final dashboard.
* `Superstore_Executive_Dashboard.twbx` — Packaged Tableau workbook containing the data extract and dashboard worksheets.

## 🚀 How to View or Reproduce
1. **Online (Recommended):** Click the **[Tableau Public Live Link]([YOUR_TABLEAU_PUBLIC_SHARE_URL](https://public.tableau.com:9443/views/retail-sales-tableau-dashboard/ExecutiveSalesProfitabilityOverview?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))** above to explore the interactive filters directly in your browser.
2. **Locally:** Download `Superstore_Executive_Dashboard.twbx` from this repository and open it using **Tableau Public** or **Tableau Desktop**.
