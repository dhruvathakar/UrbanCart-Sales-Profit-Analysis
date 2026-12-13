# UrbanCart Sales & Profit Analysis

A Power BI dashboard built on the Superstore Sales dataset (9,994 orders).
Client scenario: UrbanCart's sales are growing, but profit is not.

![Dashboard](dashboard.png)

## Tools
Google Sheets (data checks, pivot tables), Power BI Desktop (dashboard)

## Data Checks
No duplicate rows, no blank cells, order dates read correctly.

## Key Numbers
- Total Sales: 2.30M
- Total Profit: 286.40K
- Profit Margin: 12.47%

## What I Found
1. **Overall:** UrbanCart sold 2.3M and kept 286K as profit. That is about 12 cents on every dollar.
2. **Furniture is the weak spot.** It earns only 2.5 cents per dollar, while Technology and Office Supplies earn about 17 cents. Tables and Bookcases lose money.
3. **Big discounts cause losses.** Orders with 0-20% discount make a profit. Every order with 30% or more discount loses money (about 135K in total).
4. **Some states lose money.** Texas, Ohio, Pennsylvania and Illinois lose the most, and they also give the biggest discounts.
5. **Central region is the weakest.** It keeps only about 8 cents per dollar, mainly because of Texas and Illinois.

## What I Recommend
1. Limit discounts to 20%.
2. Check prices and discounts on Tables and Bookcases.
3. Review the discount policy in Texas, Illinois, Ohio and Pennsylvania.

## Limitations
This analysis shows patterns, not proven causes. Shipping and product costs may also differ by state. I did not test whether discounts increased sales.

## Files
- UrbanCart_Sales_Dashboard.pbix: Power BI dashboard
- UrbanCart_Sales_Dashboard.pdf: dashboard export
- dashboard.png: dashboard screenshot
