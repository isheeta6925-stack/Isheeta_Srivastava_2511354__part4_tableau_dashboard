# Business Insights — Executive Dashboard
## Dataset: dashboard_sales_data.xlsx | Period: Jan 2024 – Dec 2025

---

### Calculated Fields Used in Tableau

| Calculated Field | Formula (Tableau syntax) |
|---|---|
| Profit Margin | `SUM([Profit]) / SUM([Sales])` |
| Cost | `SUM([Sales]) - SUM([Profit])` |
| Average Order Value | `SUM([Sales]) / COUNT([Order Id])` |
| Return Rate | `SUM([Return Flag]) / COUNT([Order Id])` |
| Shipping Delay Bucket | `IF [Delivery Days] = 0 THEN "Same Day" ELSEIF [Delivery Days] <= 2 THEN "Fast (1-2 days)" ELSEIF [Delivery Days] <= 4 THEN "Standard (3-4 days)" ELSE "Slow (5+ days)" END` |

---

## Insight 1 — Sales Trend: Q1 Peaks, Mid-Year Dip

**Observation:** Monthly sales follow a recurring pattern — January and September are consistently strong months in both 2024 and 2025, while April–May and July–August show notable dips.

**Data Evidence:**
- January 2024: ₹94.5 Lakhs | January 2025: ₹84.6 Lakhs
- September 2024: ₹104.9 Lakhs | September 2025: ₹80.3 Lakhs
- May 2024 was the weakest month at ₹74.6 Lakhs

**Business Interpretation:** Seasonal demand — likely linked to financial year starts and festive/procurement cycles in the Indian retail market. Mid-year months may reflect budget freezes.

**Recommended Action:** Pre-position inventory and run targeted promotions in April, May, and August to flatten the seasonal dip and protect revenue.

---

## Insight 2 — Regional Performance: South Leads, West Trails

**Observation:** The South region generates the highest sales (₹6.47 Cr) and profit (₹99.9 Lakhs), while the West region has the lowest profit (₹74 Lakhs) despite comparable sales volume to East.

**Data Evidence:**
- South: Sales ₹6.47 Cr, Profit ₹99.9 L (Margin ~15.4%)
- North: Sales ₹5.46 Cr, Profit ₹83.1 L
- East: Sales ₹4.89 Cr, Profit ₹75.9 L
- West: Sales ₹4.89 Cr, Profit ₹74 L (lowest margin ~15.1%)

**Business Interpretation:** South region customers — concentrated in Hyderabad, Bengaluru, Chennai — appear to purchase higher-margin product categories. West shows a margin problem despite volume.

**Recommended Action:** Audit West region order mix. Investigate whether high discounting or low-margin product sales are compressing margins. Apply South region's category strategy to West.

---

## Insight 3 — Category Profitability: Technology Dominates, Furniture Underperforms

**Observation:** Technology contributes 70.8% of total profit while representing only 70.9% of total sales. Furniture has a disproportionately poor profit ratio relative to its sales.

**Data Evidence:**
- Technology: Sales ₹15.39 Cr, Profit ₹2.80 Cr (Margin ~18.2%)
- Furniture: Sales ₹5.16 Cr, Profit ₹35.6 Lakhs (Margin ~6.9%)
- Office Supplies: Sales ₹1.15 Cr, Profit ₹17.1 Lakhs (Margin ~14.8%)

**Business Interpretation:** Furniture's low margins suggest excessive discounting, high return rates (88 returns — highest across categories), or cost-heavy delivery for bulky items.

**Recommended Action:** Conduct a Furniture category audit. Review discount policies and shipping costs for Tables and Bookcases, which show negative profit in multiple orders.

---

## Insight 4 — Sub-Category Deep Dive: Tables and Bookcases Are Profit Drains

**Observation:** Within Furniture, Tables and Bookcases generate significant sales but thin profits. Multiple individual orders in these sub-categories record negative profit.

**Data Evidence:**
- Tables: Sales ₹1.29 Cr, Profit ₹7.3 Lakhs (Margin ~5.7%)
- Bookcases: Sales ₹1.25 Cr, Profit ₹7.1 Lakhs (Margin ~5.7%)
- Copiers (Technology): Sales ₹4.06 Cr, Profit ₹73.1 Lakhs (Margin ~18%)

**Business Interpretation:** Heavy discounting (30–35%) on Tables and Bookcases is eroding margins to negative territory. These are volume plays that lose money per unit.

**Recommended Action:** Cap discounts on Tables and Bookcases at 15%. Consider bundling them with high-margin accessories to protect overall order profitability.

---

## Insight 5 — Customer Segment: Home Office Is the Most Valuable Segment

**Observation:** Home Office generates the highest total sales (₹7.45 Cr) and profit (₹1.16 Cr), outperforming both Corporate and Consumer segments.

**Data Evidence:**
- Home Office: Sales ₹7.45 Cr, Profit ₹1.16 Cr
- Consumer: Sales ₹7.19 Cr, Profit ₹1.10 Cr
- Corporate: Sales ₹7.06 Cr, Profit ₹1.07 Cr

**Business Interpretation:** Home Office customers — likely small business owners and freelancers — buy premium products with less price sensitivity. They may be underserved in targeted marketing.

**Recommended Action:** Develop a dedicated Home Office loyalty programme or subscription offering. Prioritize Home Office in campaign channel targeting.

---

## Insight 6 — Discount Impact: Discounts Above 20% Destroy Profit

**Observation:** Average profit drops sharply as discount levels rise. Orders with 31–35% discounts produce an average *loss* of ₹1,601.

**Data Evidence:**
- 0% discount: Avg Profit ₹13,203
- 1–10% discount: Avg Profit ₹10,010
- 11–20% discount: Avg Profit ₹6,336
- 21–30% discount: Avg Profit ₹3,181
- 31–35% discount: Avg Profit **–₹1,601** (loss)

**Business Interpretation:** The current discount structure is not calibrated to margin floors. Deep discounts (>20%) are being offered without protecting profitability, suggesting sales targets may be driving loss-making orders.

**Recommended Action:** Enforce a maximum discount policy of 20% on all non-clearance orders. Require management approval for discounts above 15% on Furniture.

---

## Insight 7 — Shipping Performance: Standard Class Creates Delays

**Observation:** Standard Class accounts for the majority of orders and averages 4.7 delivery days, making it the slowest shipping mode. Same Day and First Class are fast but see lower volume.

**Data Evidence:**
- Same Day: Avg 0.4 days, Avg Profit ₹9,102
- First Class: Avg 1.8 days, Avg Profit ₹7,364
- Second Class: Avg 2.7 days, Avg Profit ₹8,261
- Standard Class: Avg 4.7 days, Avg Profit ₹7,839

**Business Interpretation:** Despite being the cheapest option, Standard Class doesn't have dramatically lower profit per order — suggesting the cost savings are not substantial. Customer satisfaction risk from delays may outweigh the shipping cost benefit.

**Recommended Action:** Offer First Class or Second Class as the default shipping for orders above ₹50,000. Monitor customer rating scores correlated with delivery days.

---

## Insight 8 — Return Pattern: Furniture Returns Are a Business Risk

**Observation:** Furniture has the highest absolute returns (88 returns), which is disproportionate to its 24% share of total orders. The return rate for Furniture is approximately 5.4%.

**Data Evidence:**
- Furniture returns: 88 (46% of all returns)
- Office Supplies returns: 61 (32%)
- Technology returns: 42 (22%)
- Overall return rate: 4.5% (191 out of 4,200 orders)

**Business Interpretation:** High Furniture returns compound the already-low margins in that category. Each return represents a double loss — lost revenue and reverse logistics cost. The pattern may indicate product quality issues, sizing/description mismatches, or impulse purchases.

**Recommended Action:** Implement a pre-shipment quality check and improve product description accuracy for Furniture items. Consider a restocking fee for returns on large Furniture items like Tables and Bookcases.

---

## Summary of Key Metrics

| KPI | Value |
|---|---|
| Total Sales | ₹21.70 Crore |
| Total Profit | ₹3.33 Crore |
| Overall Profit Margin | 15.3% |
| Total Orders | 4,200 |
| Return Rate | 4.5% |
| Avg Order Value | ₹51,671 |
| Best Region | South |
| Best Category | Technology |
| Best Segment | Home Office |
