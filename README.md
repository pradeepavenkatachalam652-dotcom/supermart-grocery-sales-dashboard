# Supermart Grocery Sales Dashboard

**Student:** Pradeepa Venkatachalam | **Tool used:** Excel

## 1. Project overview
This dashboard analyzes grocery retail sales, profit, discounting, category performance, and regional/city trends for Supermart. It helps retail managers and merchandising teams monitor revenue and profit growth over time while spotting high-performing categories, cities, and regions.

## 2. Dataset
- **Rows and columns:** 9,994 order records across 11 columns (`Order ID`, `Customer Name`, `Category`, `Sub Category`, `City`, `Order Date`, `Region`, `Sales`, `Discount`, `Profit`, and `State`).
- **Date range:** January 3, 2015 to December 30, 2018 (48 monthly periods across 2015–2018).
- **Dashboard coverage:** Overall sales and profit KPIs, profit margin %, yearly/monthly sales and profit trends, category and sub-category performance, and regional/city sales and profit breakdowns.

## 3. Data preparation
- **Checks done:** Verified the dataset for missing values (0 nulls across all 11 columns), duplicate rows (0 exact duplicate rows and 9,994 unique `Order ID`s), valid date parsing across `Order Date`, and consistent numeric/text fields before building PivotTables and charts.
- **Fields created:** Extracted year and month-year periods (`YYYY-MM`) from `Order Date` for time-series analysis, and calculated profit margin percentage (`Profit / Sales`) and revenue/profit shares across categories, regions, and cities.
- **How cancelled and returned orders were treated:** The dataset contains no separate order-status, cancellation, or return column, so all 9,994 recorded transactions were retained as-is in the analysis.

## 4. KPI definitions
- **Total Sales** = Sum of `Sales` across all records (`1,49,56,982` / `₹1.50 Cr` overall)
- **Total Profit** = Sum of `Profit` across all records (`37,47,121.20` / `₹37.47 Lakh` overall)
- **Total Orders** = Count of order records (`9,994` orders)
- **Profit Margin %** = `(Total Profit / Total Sales) * 100` (`25.05%` overall)
- **Average Discount** = Mean of `Discount` across orders (`22.68%` overall)

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. **Steady multi-year growth from 2015 to 2018:** Annual sales rose from `29,75,599` in 2015 (`7,52,529.11` profit) to `31,31,959` in 2016 (`7,97,192.99` profit), `38,71,912` in 2017 (`9,53,216.22` profit), and `49,77,512` in 2018 (`12,44,182.88` profit), peaking in September 2018 (`7,05,680` sales and `1,76,698.83` profit across 459 orders).
2. **Categories are balanced around ~14%–15% share with ~25% profit margin:** `Eggs, Meat & Fish` leads sales at `22,67,401` (`15.16%` share, `5,67,357.22` profit), closely followed by `Snacks` (`22,37,546` / `14.96%`), `Food Grains` (`21,15,272` / `14.14%`), `Bakery` (`21,12,281` / `14.12%`), `Fruits & Veggies` (`21,00,727` / `14.05%`), `Beverages` (`20,85,313` / `13.94%`), and `Oil & Masala` (`20,38,442` / `13.63%`), with every category maintaining roughly `24.4%`–`25.6%` profit margin.
3. **Top sub-categories are led by beverages and baked goods:** `Health Drinks` (`10,51,439` / `7.03%` of sales) and `Soft Drinks` (`10,33,874` / `6.91%`) top the sub-category rankings, followed by `Cookies` (`7,68,213`), `Breads & Buns` (`7,42,586`), and `Noodles` (`7,35,435`).
4. **West, East, and Central drive most of the revenue, with tight city clustering:** `West` (`47,98,743` / `32.08%` of sales), `East` (`42,48,368` / `28.40%`), and `Central` (`34,68,156` / `23.19%`) generate `83.67%` of total sales, while `South` contributes `24,40,461` (`16.32%`) and `North` has a single record (`1,254`). Among cities, `Kanyakumari` (`7,06,764`), `Vellore` (`6,76,550`), `Bodi` (`6,67,177`), `Tirunelveli` (`6,59,812`), and `Perambalur` (`6,59,738`) sit at the top within a narrow band.

## 7. Recommendations
1. **Scale inventory for peak seasonal demand and top categories:** Increase stock availability for fast-moving lines like `Eggs, Meat & Fish`, `Snacks`, `Health Drinks`, and `Soft Drinks` ahead of peak months such as late summer/autumn and September.
2. **Focus promotional and assortment effort on high-volume regions:** Prioritize merchandising, stock replenishment, and targeted promotions in `West`, `East`, and `Central`, while testing targeted campaigns in `South` to lift volume without eroding the ~`25%` margin.
3. **Monitor discounting so margins stay healthy:** Keep track of discount levels (`22.68%` average) across sub-categories so promotional discounts do not compress net profit margins.

## 8. How to use the dashboard
- Use the slicers and filters on the dashboard (such as category, sub-category, region, city, or year/month) to slice the KPIs, trend charts, and breakdown visuals dynamically.

## 9. Limitations
- The dataset covers 2015–2018 (`9,994` rows) and does not include unit cost/COGS separately from `Sales` and `Profit`, order status/returns, or customer acquisition cost, limiting deeper margin or churn diagnostics.
```[cite: 3, 4, 5, 6, 8]

---

### Quick Reminders Before Uploading
* Save this file as **`README.md`** (with **All Files (*.*)** in Notepad so it does not save as `.txt`) at the root of your `supermart-grocery-sales-dashboard` folder[cite: 3, 6].
* Confirm your repository has `README.md`, `dashboard/` (your Excel dashboard file), `data/` (your untouched original CSV), and `screenshots/` (`dashboard.png` and `dashboard.pdf`) at the root, set to **Public**, and test the URL in an incognito window before submitting[cite: 3, 6, 7].