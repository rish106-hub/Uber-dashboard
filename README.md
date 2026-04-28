# Uber Trip Analysis Dashboard

<p align="left">
  <img src="https://img.shields.io/badge/Focus-Data%20Analytics-111111?style=for-the-badge" alt="Focus Data Analytics" />
  <img src="https://img.shields.io/badge/Tool-Tableau-E97627?style=for-the-badge" alt="Tool Tableau" />
  <img src="https://img.shields.io/badge/Domain-Uber%20Trips-276EF1?style=for-the-badge" alt="Domain Uber Trips" />
  <img src="https://img.shields.io/badge/Status-Portfolio%20Project-12B886?style=for-the-badge" alt="Status Portfolio Project" />
</p>

A dashboard-first deep dive into Uber trip data — built to surface **when to drive, what to drive, and where revenue actually clusters**.

## Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=python" alt="Python" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau" />
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel" />
  <img src="https://img.shields.io/badge/Git-GitHub%20Workflow-181717?style=for-the-badge&logo=github&logoColor=white" alt="Git and GitHub" />
</p>

## What you'll find here

- **An interactive Tableau dashboard** for exploring revenue, demand, category mix, and route concentration
- **Static chart exports** (PNG) so the repo is reviewable even without Tableau
- **A compact metrics snapshot** and "so what?" insights, written for business stakeholders

## Quick preview (what recruiters will scan)

<img width="1260" alt="Dashboard preview" src="./charts/Dashboard01.png" />

## Dataset snapshot

From the `REAL ROUTES` sheet in `UBER_RAW.xlsx` (721 usable trip rows after excluding incomplete exports):

| Metric | Value |
|---|---|
| Total revenue | `R$11,535.34` |
| Average fare / trip | `R$16.00` |
| Average distance | `5.14 km` |
| Average duration | `12.53 min` |

## Key insights (TL;DR)

- **Daytime and early evening dominate** — trip volume and revenue stack up in these windows consistently.
- **`Comfort` category leads** in both trip count and total revenue contribution.
- **Revenue concentrates on repeat routes** — strong neighborhood-based demand clustering visible.
- **Scannable in under 2 minutes** — chart exports make this repo fast to review without opening Tableau.

## Chart gallery

### 1) Hourly revenue vs. trip volume

<img width="1000" alt="Hourly revenue and trips" src="./charts/hourly_revenue_trips.png" />

### 2) Revenue by ride category

<img width="900" alt="Revenue by ride category" src="./charts/revenue_by_category.png" />

### 3) Top routes by revenue

<img width="1000" alt="Top routes by revenue" src="./charts/top_routes_revenue.png" />

## Business questions answered

| Question | Focus |
|---|---|
| When to drive? | Hours combining high revenue with high trip volume |
| What to drive? | Ride categories with strongest earnings contribution |
| Where does value concentrate? | Pickup → dropoff pairs with best returns |
| How consistent are patterns? | Stability across time and neighborhoods |
| Where to optimize? | Distance/duration efficiency without sacrificing revenue |

## Data pipeline (high-level)

1. **Normalize money values** — parse currency strings like `R$47.81` into floats
2. **Convert duration + distance** — string → numeric for aggregation
3. **Standardize route labels** — consistent pickup/dropoff for reliable grouping
4. **Filter dirty rows** — drop duplicates and incomplete exports before visualization

## Tools

| Tool | Role |
|---|---|
| Tableau | Dashboard design + interactive analysis (`UBER dashboard.twb`) |
| Excel | Raw + cleaned workbooks (`UBER_RAW.xlsx`, `UBER_Clean.xlsx`) |
| Python | Static chart export generation (`charts/`) |

## Repo layout

```
├── README.md                  — this page
├── UBER dashboard.twb         — Tableau workbook (interactive)
├── UBER_RAW.xlsx              — source workbook with raw/reference sheets
├── UBER_Clean.xlsx            — cleaned workbook for analysis
└── charts/                    — dashboard screenshot + static chart exports
```

## How to explore

**Fastest path** (2 min): scan the dashboard preview above, then the 3 chart exports.

**Full exploration**:
1. Open `UBER dashboard.twb` in Tableau Desktop to use filters and drill-downs.
2. Cross-reference `UBER_RAW.xlsx` and `UBER_Clean.xlsx` to audit the data pipeline.
3. Run the Python scripts to regenerate chart exports if needed.
