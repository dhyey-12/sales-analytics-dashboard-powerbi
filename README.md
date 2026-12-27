# Sales Analytics Dashboard (Power BI)

A 3-page Power BI sales dashboard with a custom glassmorphism UI.

## Screenshots
<img width="1917" height="1077" alt="Dashboard" src="https://github.com/user-attachments/assets/b2d3f275-2795-4f90-a315-e81aed3e30df" />
<img width="1917" height="1077" alt="Trends" src="https://github.com/user-attachments/assets/4289b471-ee35-48cb-9e0a-4b0e00130035" />
<img width="1917" height="1077" alt="Data" src="https://github.com/user-attachments/assets/4ba8f663-bf0f-411c-8cf7-f6d93145602b" />




## Features
- KPI cards with trend lines and month-over-month growth
- Sales trends, cumulative sales and a monthly performance table
- Profit by sub-category, sales by weekday and discount impact
- Sidebar page navigation, with month and year slicers

## Data model
Star schema: 1 fact table (FactSales) and 7 dimension tables
(date, product, sub-category, category, customer, city, state).

## Tools
Power BI, DAX, HTML/SVG (inside DAX measures), Figma

## DAX
All measures are in the `dax` folder.

## Notes
Built on a sample dataset.
