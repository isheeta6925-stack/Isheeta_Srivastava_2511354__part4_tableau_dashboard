# Part 4: Tableau Executive Dashboard & Data Storytelling

## Business Problem Summary

A retail leadership team requires an executive-level Tableau dashboard to monitor and act on business performance across sales, profitability, customer segments, product categories, shipping operations, discount impact, and return patterns.

The dataset covers **4,200 orders** placed between **January 2024 and December 2025** across four regions in India, three product categories, and three customer segments. Total business value across this period is **₹21.70 Crore in sales** and **₹3.33 Crore in profit** (15.3% overall margin).

The core business problem is that while the business is profitable overall, **Furniture is a loss-driver**, **discount policy lacks a floor**, and **regional performance is uneven** — creating both risks and untapped opportunities that leadership needs to see in one place.

---

## Dataset Description

**File:** `data/dashboard_sales_data.xlsx`
**Source:** Course-provided dataset
**Rows:** 4,200 orders
**Period:** January 2024 – December 2025

### Field Reference

| Field | Type | Description |
|---|---|---|
| order_id | String | Unique order identifier |
| order_date | Date | Date order was placed |
| ship_date | Date | Date order was shipped |
| customer_id | String | Unique customer identifier |
| customer_segment | String | Consumer / Corporate / Home Office |
| region | String | North / South / East / West |
| state | String | Indian state |
| city | String | City |
| category | String | Furniture / Office Supplies / Technology |
| sub_category | String | Product sub-category (13 unique values) |
| product_name | String | Product name |
| ship_mode | String | Same Day / First Class / Second Class / Standard Class |
| sales | Float | Order sales revenue (₹) |
| quantity | Integer | Units ordered |
| discount | Float | Discount fraction (0 to 0.35) |
| profit | Float | Net profit (₹) — can be negative |
| return_flag | Integer | 1 = returned, 0 = not returned |
| delivery_days | Integer | Days between order date and ship date |
| customer_rating | Float | Customer satisfaction rating (1–5) |
| campaign_channel | String | Organic / Social / Referral / Paid / Email / (blank) |

---

## Tableau Workbook Description

**File:** `tableau/executive_dashboard.twbx`

The packaged workbook contains:
- **1 Executive Dashboard** with 5+ charts, 3 KPI cards, 3+ interactive filters, and 1 action filter
- **7 Supporting Sheets** (one per required view)

### Sheets in the Workbook

| Sheet Name | View Type | Business Question |
|---|---|---|
| Sales Trend | Line Chart | How are monthly sales trending across 2024–2025? |
| Regional Performance | Map + Bar Chart | Which regions perform best in sales and profit? |
| Category Profitability | Horizontal Bar Chart | Which categories and sub-categories drive or destroy profit? |
| Customer Segment | Side-by-Side Bar | Which segment is most valuable? |
| Shipping Performance | Bar Chart | How does ship mode affect delivery time and profit? |
| Discount vs Profit | Scatter Plot | How does discounting correlate with profit? |
| Return Analysis | Bar Chart | Where are returns concentrated? |

---

## Calculated Fields Created

All five required calculated fields are implemented in Tableau:

### 1. Profit Margin
```
SUM([Profit]) / SUM([Sales])
```
Measures what percentage of revenue converts to profit. Used in KPI card and highlight table.

### 2. Cost
```
SUM([Sales]) - SUM([Profit])
```
Represents total cost of goods and operations. Used in cost vs revenue comparison views.

### 3. Average Order Value
```
SUM([Sales]) / COUNT([Order Id])
```
Average revenue per transaction. Used in KPI card and segment comparison.

### 4. Return Rate
```
SUM([Return Flag]) / COUNT([Order Id])
```
Percentage of orders that were returned. Used in return analysis view and KPI card.

### 5. Shipping Delay Bucket
```
IF [Delivery Days] = 0 THEN "Same Day"
ELSEIF [Delivery Days] <= 2 THEN "Fast (1-2 days)"
ELSEIF [Delivery Days] <= 4 THEN "Standard (3-4 days)"
ELSE "Slow (5+ days)"
END
```
Categorizes delivery speed for operational performance analysis.

---

## Dashboard Components

### KPI Cards (3 minimum — 4 included)
1. **Total Sales** — ₹21.70 Crore (all-time)
2. **Overall Profit Margin** — 15.3%
3. **Return Rate** — 4.5%
4. **Average Order Value** — ₹51,671

### Charts (5 minimum — 7 included)
1. Sales Trend Line Chart (monthly, 2024 vs 2025 overlay)
2. Regional Performance Map + Bar Chart
3. Category/Sub-Category Profitability Bar Chart
4. Customer Segment Comparison Bar Chart
5. Discount vs Profit Scatter Plot
6. Shipping Performance Bar Chart
7. Return Analysis Bar Chart

---

## Filters and Interactions Used

### Interactive Filters (3 minimum — 5 included)
1. **Region** — Filter to North / South / East / West
2. **Category** — Filter to Furniture / Office Supplies / Technology
3. **Customer Segment** — Filter to Consumer / Corporate / Home Office
4. **Date Range** — Slider for order_date range
5. **Ship Mode** — Filter to all four ship modes

### Actions
1. **Filter Action** — Clicking a region on the map filters all other charts to that region
2. **Highlight Action** — Hovering on a category bar highlights that category across all views

---

## Key Business Insights

1. **South region leads in profitability** — ₹99.9 Lakhs profit, highest of all four regions
2. **Technology drives 70%+ of total profit** at an 18.2% margin
3. **Furniture margins are critically low** at ~6.9%, dragged down by Tables and Bookcases
4. **Discounts above 20% generate average losses** — 31–35% discount orders lose ₹1,601 on average
5. **Home Office is the most profitable customer segment** — ₹1.16 Crore profit
6. **Furniture accounts for 46% of all returns** despite being one of three categories
7. **Same Day shipping yields highest average profit** (₹9,102 per order)
8. **Seasonal dips in April–May and July–August** represent consistent revenue risk

---

## Dashboard Story Summary

The executive dashboard tells this story:

> *The business is healthy at 15.3% margin but unevenly profitable. Technology is the profit engine — fund it. Furniture is the margin drain — fix the discounting. Home Office customers are the most valuable segment — build loyalty. The South region is the playbook for success — replicate it in the West.*

Full narrative available in: `outputs/dashboard_story.md`

---

## Assumptions and Limitations

### Assumptions
1. `delivery_days` represents the number of days from `order_date` to `ship_date` (not to delivery). Actual customer delivery may be 1–2 days longer depending on carrier.
2. `profit` in the dataset is net profit after product cost. It is assumed to NOT include shipping cost or overhead allocation.
3. `return_flag = 1` means the order was returned regardless of reason. No return reason segmentation is possible with this dataset.
4. Exchange rate is assumed to be static (all values in Indian Rupees ₹).
5. Campaign channel nulls (~some records) are treated as "Unknown" in channel analysis.

### Limitations
1. No customer demographics — cannot segment by age, income, or business size.
2. No return reason codes — cannot distinguish quality issues from logistics failures.
3. Shipping cost not included — true profitability by ship mode cannot be verified.
4. Product lifecycle not tracked — cannot identify whether returns are correlated with new vs. legacy products.
5. Tableau file requires Tableau Desktop (version 2021.1+) or Tableau Public to open.

---

## Screenshots Included

| Screenshot File | Contents |
|---|---|
| `screenshots/full_dashboard.png` | Complete executive dashboard with all KPI cards, charts, and filters |
| `screenshots/sales_trend_view.png` | Monthly sales trend line chart (2024 vs 2025) |
| `screenshots/regional_performance_view.png` | Regional map and bar chart showing sales and profit by region |
| `screenshots/category_profitability_view.png` | Category and sub-category profitability bar charts |
| `screenshots/filter_interaction_view.png` | Dashboard with filters applied (e.g., South region selected, Technology category) |

---

## Repository Structure

```
part4_tableau_dashboard/
├── data/
│   └── dashboard_sales_data.xlsx        ← Source dataset
├── tableau/
│   └── executive_dashboard.twbx         ← Tableau packaged workbook
├── outputs/
│   ├── dashboard_story.md               ← Executive narrative
│   ├── business_insights.md             ← 8 detailed business insights
│   └── chart_selection_justification.md ← Chart design rationale
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
└── README.md                            ← This file
```

---

## Tools Used

- **Tableau Desktop / Tableau Public** — Dashboard creation, calculated fields, interactive filters
- **Microsoft Excel** — Initial data inspection
- **Python (pandas)** — Exploratory data analysis and validation of aggregations
