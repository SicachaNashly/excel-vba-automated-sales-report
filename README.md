# Automated Sales Report in Excel (VBA)

**One-click sales report**: import a CSV, compute KPIs, build PivotTables, draw charts, and view an executive dashboard.

## Features
- CSV ingestion via FileDialog (UTF-8)
- KPIs: revenue, margin, average ticket
- PivotTables by month, category, and channel
- Two charts (line and column) on the Dashboard
- Clean, modular VBA (no locale-dependent formulas)

## Folder structure
excel-vba-automated-sales-report/
├─ sales_report.xlsm
├─ data/
│ └─ sales.csv
├─ outputs/
│ └─ demo.pdf (optional)
└─ assets/
└─ dashboard.png (optional screenshot)

## How to run
1. Open `sales_report.xlsm` (enable macros).
2. Go to the **Dashboard** sheet.
3. Click the **Generate Report** button (or run `RunReport`).
4. Select `data/sales.csv` (English headers: `date, store, product, category, customer_id, channel, quantity, unit_price, unit_cost, city, region`).

## Requirements
- Microsoft Excel (desktop) with macros enabled.

## Notes
- Sample dataset is provided in `data/sales.csv`.
- Charts are created under row 10 to keep the top area for KPIs.
- No personal or sensitive data included.

## Roadmap
- Slicers connected to PivotTables
- Date parameters (e.g., last 30/90 days)
- Optional: email PDF via Outlook

## License
MIT
