# Credit Card & Customer Insights Excel Dashboard

An interactive 3-dashboard Excel workbook built to analyze card portfolio trends, customer demographics, and cross-table credit insights using PivotTables, `XLOOKUP`, and dynamic slicers.

## Dashboards
1. **Card Portfolio Dashboard** — Breakdown of cards, brands, types, and limits.
2. **Customer Profile Dashboard** — Analysis of users by age bracket, income distribution by gender, credit score tier, and average income vs. debt.
3. **Combined Insights Dashboard** — Cross-table view joining `cards_data` and `users_data` via `XLOOKUP` on `client_id`:
   - Avg. Limit by Income & Card Type
   - Card Brand Preference by Age
   - Chip Status by Credit Tier
   - Avg. Credit Limit by Credit Tier

## Screenshots
![Card Portfolio Dashboard](screenshots/card_portfolio.png)

![Customer Profile Dashboard](screenshots/customer_profile.png)

![Combined Insights Dashboard](screenshots/combined_insights.png)

## Workbook Structure
- **Dashboards (3):** `Card Portfolio Dashboard`, `Customer Profile Dashboard`, `Combined Insights Dashboard`
- **PivotTables (3):** Dedicated PivotTable sheets powering each dashboard
- **Cleaned Data (2):** `cards_cleaned`, `users_cleaned`
- **Raw Data (2):** `cards_raw`, `users_raw`

## Key Techniques Used
- Data cleaning and calculated helper columns (`age_bracket`, `credit_score_tier`, `income_bracket`)
- Cross-sheet integration with **`XLOOKUP`**
- Multi-table **PivotTables** & **PivotCharts**
- Connected **Slicers** (`gender`, `card_type`, `has_chip`, `card_brand`)

## How to Use
Download `Credit_Card_Customer_Dashboard.xlsx` and open it in Microsoft Excel or WPS Spreadsheets. Use the slicers on the left side of each dashboard tab to filter all four charts simultaneously.

## Author
**Megha Muskan**
- GitHub: [@MeghaMuskan](https://github.com/MeghaMuskan)
- LinkedIn: [Megha Muskan](https://www.linkedin.com/in/megha-muskan-a827552a6/)
