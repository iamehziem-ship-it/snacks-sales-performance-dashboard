# Snacks Sales Performance Dashboard

A Power BI sales-performance analysis exploring revenue, recorded profit, product demand, regional performance, brand contribution, and customer satisfaction across a snack business dataset.

> **Published analysis:** [Beyond the Snack Shelf: What My Power BI Dashboard Revealed About Sales Performance](https://medium.com/@iamehziem/beyond-the-snack-shelf-what-my-power-bi-dashboard-revealed-about-sales-performance-e934d61fc2eb)

![Snacks Sales Performance Dashboard](images/dashboard-screenshot.jpg)

## Project overview

This project asks a practical commercial question: **Where should a snack business focus its attention to grow sales?** The analysis uses Power BI to examine how products, brands, and regions contribute to revenue, while also considering sales volume, profitability, and customer satisfaction.

The published dataset contains 200 records covering eight categories, ten recorded brands, and five regions. It reports 56,195 units sold, £277,652.03 in revenue, £111,065.62 in recorded profit, an approximately 40% recorded profit margin, and an average selling price of 4.94 per unit.

## Key findings

- **Category performance:** Nuts led revenue at £51,084.92, while Fruit Snacks led volume with 8,448 units. Chocolate ranked second in revenue at £44,566.56.
- **Regional performance:** West led revenue at £68,284.11 and 13,232 units. West, East, and North together contributed approximately 67% of revenue.
- **Brand performance:** Oreo led recorded brand revenue at £32,874.08, followed closely by Pepperidge Farm at £32,523.96 and Ritz at £31,982.43.
- **Customer satisfaction:** Low-satisfaction records represented 20,195 units and £100,746.81 in revenue. North had the highest share of units associated with low satisfaction at 47.3%.
- **Profitability:** Recorded profit was calculated as selling price less unit cost. Promotion decisions should therefore be evaluated against profit as well as revenue.
- **Monthly variation:** January generated 33,958.21 in revenue compared with 11,827.98 in May, creating a useful starting point for investigating availability, campaigns, and comparable trading periods.

## Recommended priorities

1. Protect availability for leading revenue and volume categories.
2. Investigate product mix, distribution, and account coverage in South and Central.
3. Run small, measurable brand or product promotion tests and scale those that improve profit.
4. Validate the satisfaction segments and turn customer feedback into targeted improvements.
5. Keep dashboard titles aligned with the selected measure and make active filters visible.

## Methods and tools

The analysis was built with Microsoft Excel, Power BI, Power Query, and DAX. The workflow included importing the Excel dataset, preparing data types and month ordering in Power Query, and creating measures for revenue, recorded profit, units sold, average selling price, and margin.

## Repository contents

- [`REPORT.md`](REPORT.md) — expanded project report based on the published article.
- [`images/dashboard-screenshot.jpg`](images/dashboard-screenshot.jpg) — dashboard visual published with the article.

The published article does not provide the underlying Excel dataset or the `.pbix` Power BI file, so this repository documents and presents the analysis rather than claiming to contain a fully reproducible source model.

## Source and attribution

The report and dashboard visual are authored by **Eze Ehziem** and were originally published in the linked Medium article. Please retain the source link and attribution when reusing the visual or findings.
