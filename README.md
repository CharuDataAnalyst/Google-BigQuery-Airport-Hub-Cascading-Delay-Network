# Global Airport Infrastructure Equity Dashboard

A data analytics solution that evaluates global airport infrastructure, connectivity, and regional accessibility by integrating aviation, economic, and demographic datasets into an interactive business intelligence dashboard.


![Client Profitability Dashboard](https://github.com/CharuDataAnalyst/Global-Airport-Infrastructure-Equity-Dashboard/blob/main/overview.png)



---

## Why This Project?

Airports are critical to economic growth, tourism, and emergency response, yet infrastructure investment is uneven across countries. Decision-makers need a centralized view to identify underserved regions, compare airport capacity, and prioritize future investments using reliable data.

---

## Project Highlights

| Metric | Value |
|--------|------:|
| Public Datasets Integrated | 4 |
| Total Records Processed | 3,400+ |
| Countries Analyzed | 240+ |
| Airports Analyzed | 3,000+ |
| Dashboard Pages | 5 |
| SQL Queries | 25+ |
| Business KPIs | 18+ |

---

## Solution Summary

By integrating **OurAirports**, **OpenFlights Airport Database**, **World Bank Development Indicators**, and **Natural Earth Country Metadata**, the dashboard answers key infrastructure planning questions:

- Which countries have the highest number of operational airports?
- Which airports have the longest runways suitable for wide-body aircraft?
- Which countries are underserved based on airport-to-population ratio?
- Which regions have the lowest airport accessibility despite large land areas?
- Which airport types (Large, Medium, Small, Heliport) dominate globally?
- Which countries show the largest infrastructure gap compared with GDP and population?
- Which continents have the highest airport density?
- Where should governments prioritize future airport investments?
- Which countries have strong airport infrastructure but low connectivity?
- How does airport distribution vary across income groups and regions?


---

## Technology

| Category | Tool |
|----------|------|
| Database | SQL |
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Power BI |
| Data Preparation | Excel, Power Query |
| Version Control | Git, GitHub |
| IDE | VS Code, Jupyter Notebook |

---

## Data Sources

| Dataset | Provider |
|---------|----------|
| OurAirports Database | OurAirports |
| OpenFlights Airport Database | OpenFlights |
| World Development Indicators | World Bank |
| Natural Earth Country Metadata | Natural Earth |

---

## SQL Operations

```sql
SELECT
    country,
    COUNT(airport_id) AS total_airports,
    AVG(runway_length_ft) AS avg_runway_length,
    RANK() OVER(ORDER BY COUNT(airport_id) DESC) AS airport_rank
FROM airport_data
GROUP BY country;
```

SQL techniques used:

- INNER JOIN / LEFT JOIN
- Common Table Expressions (CTEs)
- Window Functions
- Aggregate Functions
- CASE Statements
- GROUP BY & HAVING
- Ranking Functions
- Date Functions
- Subqueries

---

## Data Pipeline

```text
OurAirports
OpenFlights
World Bank
Natural Earth
        │
        ▼
 Excel Cleaning
        │
        ▼
 SQL Integration & Validation
        │
        ▼
 Python Analysis
        │
        ▼
 Power BI Data Model
        │
        ▼
 Executive Dashboard
```



