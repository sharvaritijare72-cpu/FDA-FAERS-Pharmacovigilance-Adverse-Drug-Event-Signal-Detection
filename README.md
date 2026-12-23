fda-faers-pharmacovigilance-dashboard/
├── README.md
├── assets/
│   ├── page1_safety_overview.png
│   └── page2_signal_detection.png
├── data/
│   ├── faers_postgres_ready.csv      # Cleaned dataset (26,462 rows)
│   └── prr_signals.csv               # Exported PRR signal detection results
├── scripts/
│   ├── clean_faers_data.py           # Python preprocessing & standardization
│   └── faers_queries.sql             # PostgreSQL schema, indexes & PRR query
└── dashboard/
    ├── faers_pharmacovigilance.pbix
    └── faers_theme.json              # Custom Regulatory & Drug Safety palette# FDA-FAERS-Pharmacovigilance-Adverse-Drug-Event-Signal-Detection
End-to-end Pharmacovigilance &amp; Adverse Drug Event Signal Detection pipeline using Python (pandas), PostgreSQL, and Power BI on 26,462 FDA FAERS reports.

# FDA FAERS Pharmacovigilance & Signal Detection Dashboard

An end-to-end clinical data analytics project analyzing **26,462 FDA Adverse Event Reporting System (FAERS)** reports to monitor serious outcomes, fatal rates, therapeutic class distributions, and **Proportional Reporting Ratio (PRR)** safety signals.

## Dashboard Preview
"C:\Users\sharv\Downloads\FDA_Dashboard.pbix"
### Page 1: Safety Overview
![Safety Overview Dashboard](assets/page1_safety_overview.png)<img width="1920" height="1020" alt="safety overview" src="https://github.com/user-attachments/assets/2b5e7cea-9287-426b-a55a-dcac227502a2" />


### Page 2: Signal Detection
![Signal Detection Dashboard](assets/page2_signal_detection.png)<img width="1920" height="1020" alt="signal detection" src="https://github.com/user-attachments/assets/09bd9e2f-26c0-461c-b54c-c400b833e25d" />


---

## Project Objectives
- **Clean & Standardize:** Transform raw `fda_file.csv` (26,462 rows, 30 columns) into an analysis-ready dataset with zero duplicates.
- **Model in PostgreSQL:** Design the `faers_reports` relational table with indexes on `suspect_drug`, `primary_reaction`, and `pharm_class`.
- **Detect Safety Signals:** Calculate **Proportional Reporting Ratio (PRR)** scores (`>= 2.0` threshold) to flag disproportionate drug–reaction pairs.
- **Visualize in Power BI:** Build a 2-page interactive regulatory dashboard with dynamic DAX formatting and clinical drill-downs.

---

## Tech Stack
- **Python (`pandas`):** Data cleaning, standardization, and deduplication (`clean_faers_data.py`)
- **PostgreSQL:** Relational schema modeling, indexing, and PRR signal SQL queries (`faers_queries.sql`)
- **Power BI Desktop:** DAX measures, dynamic conditional formatting, custom JSON theme (`faers_theme.json`), and interactive 2-page reporting
- **Advanced Excel:** Initial profiling and QA validation

---

## Data Pipeline & Architecture
1. **Preprocessing (`scripts/clean_faers_data.py`):** Cleaned raw `fda_file.csv` into `faers_postgres_ready.csv` (26,462 unique reports).
2. **Database Loading (`scripts/faers_queries.sql`):** Loaded data into PostgreSQL table `faers_reports`, indexed key columns (`suspect_drug`, `primary_reaction`, `pharm_class`), and exported PRR calculations to `prr_signals.csv`.
3. **BI Modeling (`dashboard/faers_pharmacovigilance.pbix`):** Built a dedicated `_Measures` table with dynamic KPI color rules:
   - **Total Reports:** `COUNTROWS(faers_reports)`
   - **Serious Case Rate %:** `DIVIDE([Serious Cases], [Total Reports], 0)`
   - **Fatal Rate %:** `DIVIDE(SUM(faers_reports[is_fatal]), [Total Reports], 0)`
   - **Hospitalization Rate %:** `DIVIDE(SUM(faers_reports[is_hospitalized]), [Total Reports], 0)`
   - **Avg Drugs per Report:** `AVERAGE(faers_reports[num_drugs])`

---

## Visual Design System
Styled with a distinct **Regulatory & Drug Safety** color palette (`faers_theme.json`):
- **Deep Slate Charcoal (`#1E293B`)** — Primary headers, bar charts, Male series
- **Royal Indigo (`#4F46E5`)** — Report volume trends, Female series, data bars
- **Signal Amber-Orange (`#EA580C`)** — Elevated risk / PRR `2.0–2.99` alerts
- **Crimson Rose (`#BE123C`)** — Critical fatal risk / PRR `>= 3.0` strong signals
- **Emerald Sage (`#0F766E`)** — Hospitalization KPI & below-threshold signals

---

## How to Run Locally
1. Run `python scripts/clean_faers_data.py` to generate `faers_postgres_ready.csv`.
2. Execute `scripts/faers_queries.sql` in PostgreSQL to create `faers_reports`, build indexes, and export `prr_signals.csv`.
3. Open `dashboard/faers_pharmacovigilance.pbix` in Power BI Desktop and update the data source path if prompted.


