# Power BI Integration Playbook

This guide explains how to plug the outputs from `global_jira_analysis_v2.ipynb` into Power BI. Run the notebook end-to-end first; it writes a curated core dataset and a set of KPI tables into the `outputs/` directory.

## 1. Generated CSV Files
- `outputs/jira_global_core.csv` – row-level ticket facts with dates, project metadata, country, status, priority, and resolution metrics.
- `outputs/global_kpis.csv` – annual country rollup with ticket counts, resolution rate, and resolution time statistics.
- `outputs/monthly_trend.csv` – month start grain by country with ticket counts, resolved count, median resolution time, and resolution rate.
- `outputs/status_mix.csv`, `outputs/priority_mix.csv`, `outputs/issue_type_mix.csv` – share of tickets by category for each country and year.
- `outputs/top_assignees.csv`, `outputs/top_reporters.csv` – top contributors per year.

> If you regenerate the notebook, files are overwritten so the latest run is always reflected.

## 2. Load Data into Power BI Desktop
1. Open Power BI Desktop and select **Home > Get Data > Text/CSV**.
2. Import `jira_global_core.csv` first (treat it as the primary fact table).
3. Repeat for any supporting tables you need (KPIs, monthly trend, mix tables, top performers).
4. Set all date columns to `Date` type and rate columns to `Decimal` in the Power Query editor before loading.

## 3. Data Model Recommendations
- Keep `jira_global_core` as the central fact table. Use it to build calculated columns or measures (e.g., backlog size, SLA compliance once thresholds are defined).
- Consider building simple dimension tables in Power BI by referencing the fact table and removing duplicates for fields like Project, Country, Priority, or Status.
- Relate monthly or annual KPI tables back to these dimensions on `Country` + `Year` (or `MonthStart`) when needed. Use inactive relationships and DAX measures if you only want relationships activated in specific visuals.

## 4. Suggested Visuals
### Executive Overview
- Cards: Total Tickets, Countries Covered, Projects, Resolved Rate, Average Resolution Days.
- Column chart: Tickets by Country (use `global_kpis`).
- Matrix: Country vs Year using `global_kpis` for quick benchmarking.

### Trend Monitoring
- Line chart: Monthly ticket volume by Country using `monthly_trend` (filter to top 5 countries as in the notebook visual).
- Line/Area chart: Monthly resolution rate overlayed with median resolution time.
- Table: Unresolved tickets (filter `jira_global_core` where `Is_Resolved` is false) with slicers for Country and Priority.

### Workload & Quality
- Bar chart: Priority mix by Country (`priority_mix`).
- Heatmap or clustered column: Status category share by Country (`status_mix`).
- Bar chart: Top assignees (`top_assignees`) with average resolution days as a tooltip measure.
- Bar chart: Top reporters (`top_reporters`) to spot heavy demand centers.

## 5. Interactivity
- Create slicers for Country, Year, Priority, Status Category, and Project key.
- Use bookmarks to provide separate views (executive vs operations).
- Turn on drill-down for Country visuals so stakeholders can move from global to specific project keys.

## 6. Refresh Workflow
- When new CSVs are generated, replace the files in `outputs/` and click **Refresh** in Power BI.
- For scheduled refresh in the Power BI Service, keep the folder path consistent and configure a gateway if the files are on-premises.

## 7. Next Enhancements
- Once SLA thresholds are confirmed, add a measure that flags breaches using `Resolution_Time_Days` and `Awaiting_Approval`.
- Publish monthly trend snapshots to Power BI goals or scorecards for leadership visibility.
- Consider incremental refresh rules if annual files grow significantly.

Need DAX formulas, bookmark layouts, or refresh scripts? Ask and we can extend this guide.
