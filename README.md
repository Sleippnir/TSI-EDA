
# Global JIRA Analysis Notebook

## Workflow Overview

This notebook provides a comprehensive, multi-country JIRA analysis pipeline. It loads, standardizes, and analyzes JIRA data from multiple CSV files, supporting advanced analytics and executive dashboards.

### Workflow Steps

1. **Centralized Data Loading**
   - Loads all CSV files from the `data` subdirectory and its subdirectories (not from the root).
   - Standardizes all files to the schema of the reference JIRA file (`sample/TSI GSS JIRA - June 2025.csv`).
   - Combines all data into a single `global_df` dataframe.

2. **Phase 1: Data Discovery**
   - Scans and profiles all loaded files.
   - Visualizes file distribution, schema consistency, and data quality.

3. **Phase 2: Geographic Analysis**
   - Segments data by country and project.
   - Benchmarks country/project performance and data quality.

4. **Phase 3: Global KPI Framework**
   - Calculates standardized KPIs for each country/project.
   - Provides cross-country comparisons and benchmarking.

5. **Phase 4: Advanced Analytics**
   - Performs predictive modeling, anomaly detection, and trend analysis using `global_df`.
   - Includes metrics such as ticket backlog, average age of open tickets, reopen rate, assignee workload distribution, and priority distribution.
   - All analytics are based on the unified schema.
   - Placeholders for SLA compliance, escalation rate, and first response time if columns are added.

6. **Phase 5: Executive Dashboards**
   - Generates strategic insights, portfolio management views, and decision-support visualizations for leadership.
   - Expanded dashboard includes all best-practice metrics and visualizations.

7. **Power BI Integration**
   - See `powerbi.md` for instructions on exporting data and building interactive dashboards in Power BI.

## Usage Instructions

1. **Prepare Data**
   - Place all JIRA CSV files in the `data` subdirectory (or its subdirectories).
   - Place the reference schema file in `sample/TSI GSS JIRA - June 2025.csv`.

2. **Run the Notebook**
   - Open `global_jira_analysis.ipynb` in VS Code or Jupyter.
   - Execute all cells in order.
   - Review outputs and visualizations for each phase and dashboard.

3. **Add/Update Data**
   - Add new CSVs to the `data` folder and re-run the notebook to refresh analysis.

## Requirements

See `requirements.txt` for required Python packages.


## Notes
- All analysis is performed using the unified schema for consistency.
- Only files in the `data` subdirectory are loaded; environment or unrelated CSVs are ignored.
- For troubleshooting, check the first cell for data loading errors.
- For Power BI dashboard creation, see `powerbi.md`.

## Future Features & Enhancements

Consider adding these advanced analytics and features as your data and needs evolve:

- **Customer Satisfaction/Feedback Analysis**: Integrate customer ratings or feedback on ticket resolutions.
- **SLA Compliance Tracking**: Implement actual SLA calculations if you have SLA targets and timestamps.
- **Automation Rate**: Track tickets resolved by automation vs. manual effort.
- **Self-Service/Deflection Rate**: Measure tickets resolved via self-service or deflected before reaching the team.
- **Comment/Collaboration Metrics**: Analyze number and quality of comments per ticket to assess collaboration.
- **Root Cause Analysis**: Categorize and visualize common root causes for issues.
- **Forecasting/Capacity Planning**: Use time series forecasting to predict future ticket volume and resource needs.
- **Custom Segmentation**: Segment tickets by custom fields (e.g., product, region, customer type) for targeted insights.
- **Change/Release Impact**: Correlate ticket spikes with product releases or major changes.
