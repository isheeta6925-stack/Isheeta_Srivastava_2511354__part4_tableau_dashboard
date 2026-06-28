# Chart Selection Justification
## Executive Dashboard — Part 4 Tableau Dashboard

---

## Overview

Every chart in this executive dashboard was selected to answer a specific business question, using the principle of **minimum effective visualization** — the simplest chart type that honestly answers the question and can be read in under 5 seconds by a non-technical executive.

---

## Chart 1 — Sales Trend Over Time (Line Chart)

**Business Question Answered:** How are monthly sales evolving across 2024 and 2025? Are we growing or declining?

**Why This Chart Type:** A line chart is the canonical choice for continuous time-series data. It makes trends, inflection points, and seasonality immediately visible. Bar charts for monthly time series force left-to-right comparison across 24 bars, which is harder to read.

**Fields Used:**
- X-axis: Order Date (Month/Year)
- Y-axis: SUM(Sales)
- Color: Year (2024 vs 2025 as separate lines for easy YoY comparison)

**Design Principle Applied:** The dual-year overlay allows leadership to compare the same month across years — a natural executive habit. Gridlines are kept minimal.

**Mistake Avoided:** Avoided cumulative sales chart (would show only growth by definition, hiding monthly dips). Avoided dual-axis with profit on the same view (creates clutter; profit trend has its own view).

---

## Chart 2 — Regional Performance (Map + Bar Chart Combination)

**Business Question Answered:** Which regions are performing best in sales and profit? Are there geographic patterns?

**Why This Chart Type:** A filled map provides instant geographic context — executives immediately understand which *area* of India is performing well without reading labels. The companion bar chart provides precise values the map cannot show.

**Fields Used:**
- Map: State (geographic role), Color: SUM(Profit) with diverging color palette (red = low, green = high)
- Bar Chart: Region, SUM(Sales), SUM(Profit) as side-by-side bars

**Design Principle Applied:** Color encodes the most important dimension (profit, not sales) because that is the leadership metric. The bar chart ranks regions clearly.

**Mistake Avoided:** Avoided a pie chart for regional share — pies obscure small differences. Avoided using Sales as the map color, which could mislead (high sales ≠ good business if margins are low).

---

## Chart 3 — Category and Sub-Category Profitability (Horizontal Bar Chart / Highlight Table)

**Business Question Answered:** Which product categories and sub-categories drive profit? Which ones destroy it?

**Why This Chart Type:** A horizontal bar chart with profit on the x-axis and sub-categories sorted ascending makes profit drains (negative or near-zero bars on the left) immediately visible. A highlight table (heat map) is used for the category × region cross-view to show interaction effects.

**Fields Used:**
- Y-axis: Sub-Category (sorted by SUM(Profit) ascending)
- X-axis: SUM(Profit)
- Color: Category (Furniture/Office Supplies/Technology) for grouping
- Highlight table: Category (columns), Region (rows), Color: Profit Margin %

**Design Principle Applied:** Sorting ascending immediately draws the eye to problem sub-categories (Tables, Bookcases) on the left. Color by Category reinforces which category the underperformers belong to.

**Mistake Avoided:** Avoided a treemap here — treemaps emphasize size (sales), which would make high-revenue but low-margin Furniture look healthy. A bar chart directly encodes what matters: profit.

---

## Chart 4 — Discount vs Profit (Scatter Plot)

**Business Question Answered:** Is there a relationship between discount level and profitability? Are discounts destroying margins?

**Why This Chart Type:** A scatter plot is the only chart type that directly shows correlation between two continuous variables (Discount % and Profit per order). Each dot is one order — leadership can see the distribution and the trend simultaneously.

**Fields Used:**
- X-axis: Discount
- Y-axis: Profit
- Color: Category (to show which categories are most discounted)
- Reference Line: Y = 0 (to show the loss boundary)
- Trend Line: Linear, to visualize the negative correlation

**Design Principle Applied:** The Y=0 reference line is critical — it turns an abstract scatter into an action-oriented view ("anything below this line is a losing order"). The trend line quantifies the discount penalty.

**Mistake Avoided:** Avoided binning discounts into a bar chart showing average profit — that hides the full distribution and makes the problem look less severe than it is. The scatter shows both the average trend and the worst-case outliers.

---

## Chart 5 — Customer Segment Performance (Side-by-Side Bar Chart)

**Business Question Answered:** Which customer segment generates the most value? Where should we invest in retention and acquisition?

**Why This Chart Type:** A side-by-side bar chart comparing Sales, Profit, and Return Rate across the three segments gives executives a complete scorecard. Three segments × three metrics = 9 bars — manageable and readable.

**Fields Used:**
- X-axis: Customer Segment
- Y-axis: SUM(Sales) or SUM(Profit) (depending on the metric view)
- Color: Metric type
- Secondary view: AVG(Return Flag) as a separate bar for return rate

**Design Principle Applied:** Consistent segment ordering (Consumer, Corporate, Home Office) across all segment-related charts creates cognitive familiarity — executives learn the order and find it faster each time.

**Mistake Avoided:** Avoided stacking the bars (stacked bar would require readers to estimate sub-portions mentally). Side-by-side bars allow direct comparison.

---

## Chart 6 — Shipping Performance (Bar Chart + Annotation)

**Business Question Answered:** How does shipping mode affect delivery time and profit? Are customers experiencing delays?

**Why This Chart Type:** A bar chart comparing average delivery days per ship mode, with profit per mode as a color or secondary bar, communicates both the operational performance and the business impact.

**Fields Used:**
- X-axis: Ship Mode
- Y-axis: AVG(Delivery Days) — primary axis
- Color or secondary bar: AVG(Profit)
- Calculated field: Shipping Delay Bucket (Same Day, Fast, Standard, Slow)

**Design Principle Applied:** Sorted by delivery speed (fastest on left) creates a natural reading direction. The profit overlay answers the "does it matter financially?" question that executives always ask.

**Mistake Avoided:** Avoided a line chart for this — ship modes are discrete categories, not a time series. A line connecting Same Day → First Class → Second Class → Standard Class implies an order/progression that does not exist meaningfully.

---

## Chart 7 — Return Analysis (Bar Chart with Filter)

**Business Question Answered:** Where are returns concentrated — by category, segment, or region? What is the return rate?

**Why This Chart Type:** A stacked or grouped bar chart showing return count and return rate (as a line on dual axis or as color intensity) by category makes the magnitude and rate visible simultaneously.

**Fields Used:**
- X-axis: Category (primary), Sub-Category (drill-down)
- Y-axis: SUM(Return Flag) — count of returns
- Color: Region (to identify geographic return patterns)
- Calculated field: Return Rate = SUM([Return Flag]) / COUNT([Order Id])

**Design Principle Applied:** Absolute count and rate are both shown — high absolute returns in a high-volume category could still be a low rate, and this distinction matters for strategy.

**Mistake Avoided:** Avoided showing only the absolute return count without the rate — this would make high-volume categories look riskier than they are. Rate normalizes for volume.

---

## Dashboard Layout Design Principles

| Principle | Implementation |
|---|---|
| **F-pattern reading** | KPI cards at top-left, primary trend chart top-center, supporting views below |
| **Color consistency** | Technology = Blue, Furniture = Orange, Office Supplies = Green throughout |
| **Minimal clutter** | No gridlines on KPI cards, no borders between charts, white background |
| **Action-oriented titles** | Titles state the insight, not the chart type: "South Region Leads in Profit" not "Regional Sales Chart" |
| **Appropriate sorting** | All bar charts sorted by the primary measure (not alphabetically) |
| **Interactive filters** | Region, Category, Segment, Date Range, Ship Mode — all visible and usable |
