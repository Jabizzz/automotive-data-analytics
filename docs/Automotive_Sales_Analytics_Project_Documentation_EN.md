# Automotive Sales Analytics
## Project Documentation

**Version 2.0 | Project Scope and Direction Updated**  
**Company:** Volkswagen Group  
**Analysis Period:** 2021–2025

### 1. Project Overview

This project analyzes the sales and financial performance of Volkswagen Group using publicly available company data.

The project focuses on transforming historical business data into meaningful performance metrics, identifying trends, comparing regional sales performance, and evaluating financial results.

The analysis is developed step by step, beginning with data preparation and exploratory analysis in Microsoft Excel, followed by SQL-based analysis and interactive business intelligence dashboards in Power BI.

### 2. Main Objective

The main objective is to demonstrate practical data analytics skills and the ability to use business data to support evidence-based decision-making.

The project aims to:
- Evaluate Volkswagen Group's sales performance over time.
- Compare domestic and international vehicle sales.
- Analyze revenue, costs, and operating profitability.
- Identify significant changes in business performance.
- Develop business insights and recommendations supported by available data.

### 3. Business Context

Volkswagen Group operates in the global automotive industry.

This project examines the company's historical performance from 2021 to 2025, with particular attention to two dimensions:

- **Sales Performance:** Vehicle sales, production, regional distribution, and annual growth.
- **Financial Performance:** Sales revenue, cost of sales, gross profit, operating result, and profitability margins.

Germany is treated as the domestic market for the regional comparison, while sales outside Germany are grouped under the category "Abroad".

The project uses reported company data and does not attempt to represent the entire automotive industry.

### 4. Key Business Questions

**Sales and Regional Performance**
- How did Volkswagen Group's total vehicle sales change between 2021 and 2025?
- How does vehicle sales performance differ between Germany and international markets?
- How has the share of Germany in total vehicle sales changed?
- Are changes in sales volume consistent with changes in production?

**Financial Performance**
- How did sales revenue and operating result change over the analysis period?
- How did gross profit and gross profit margin evolve?
- What happened to operating result margin?
- Which financial indicators contributed most to the deterioration in operating performance in 2025?

**Business Investigation**
- What additional information is needed to explain changes in sales and profitability?
- Could changes in product mix, production costs, energy prices, or marketing expenses help explain observed trends?
- What additional data would be required to evaluate opportunities for domestic and international market growth?

### 5. Data Sources and Structure

The project uses publicly available Volkswagen Group data, including the company's annual reports and Five-Year Review data.

The initial Excel workbook contains the following analytical datasets:

**Volume_Data_Clean**
- Year
- Metric
- Region
- Value
- Unit

Metrics include vehicle sales, production, and yearly average employees.

**KPI_Analysis**
- Total Sales
- Germany Sales
- Abroad Sales
- Germany Sales Share
- Abroad Sales Share
- Total Production
- Production–Sales Gap
- Annual Sales Growth
- Germany Sales Growth

**Financial_Data_Clean**
- Year
- Metric
- Value
- Unit

Financial metrics include sales revenue, cost of sales, gross profit, operating result, distribution expenses, administrative expenses, net other operating result, and personnel expenses.

**Financial_Analysis**

This sheet calculates and compares key financial indicators, including:
- Revenue
- Operating Result
- Operating Result Margin
- Gross Profit
- Gross Profit Margin
- Cost of Sales
- Cost of Sales per Vehicle (a proxy indicator)

### 6. Tools and Technologies

- **Microsoft Excel:** Data preparation, cleaning, KPI calculations, exploratory analysis, and preliminary charts.
- **SQL Server:** Data storage, querying, aggregation, and further business analysis.
- **Power BI:** Data modeling, measures, and interactive management dashboards.
- **Git and GitHub:** Version control, documentation, and publication of the portfolio project.
- **Python:** Potential future use for advanced analysis, if required by the project.

### 7. Project Workflow

1. **Business Problem Definition:** Define the company, analysis period, business questions, and analytical scope.
2. **Data Collection and Preparation:** Obtain publicly available data, organize datasets, and check data consistency.
3. **Exploratory Analysis in Excel:** Calculate KPIs, examine trends, compare regional performance, and analyze financial results.
4. **SQL Server Analysis:** Import structured datasets and answer business questions using SQL.
5. **Power BI Dashboard:** Develop a data model, measures, visualizations, and interactive reports.
6. **Documentation and Publication:** Document analytical methods, findings, limitations, and publish the project on GitHub.

### 8. Expected Deliverables

- Cleaned and structured Volkswagen Group datasets.
- An Excel workbook containing sales and financial analysis.
- SQL scripts for business analysis.
- An interactive Power BI dashboard.
- Project documentation and business insights.
- A public GitHub portfolio repository.

### 9. Key Performance Indicators (KPIs)

**Sales KPIs**
- Total Vehicle Sales
- Germany Vehicle Sales
- Abroad Vehicle Sales
- Germany Sales Share
- Abroad Sales Share
- Annual Sales Growth
- Production–Sales Gap

**Financial KPIs**
- Sales Revenue
- Gross Profit
- Gross Profit Margin
- Operating Result
- Operating Result Margin
- Cost of Sales
- Cost of Sales per Vehicle (proxy indicator)

### 10. Project Principles and Assumptions

- The analysis is based on publicly available Volkswagen Group data.
- Financial and operational metrics must retain their original definitions and units.
- Germany and Abroad are treated as separate sales regions.
- Global vehicle sales are calculated by adding Germany and Abroad sales.
- Sales volume, revenue, production, and profitability are different measures and must not be interpreted interchangeably.
- A negative Production–Sales Gap indicates that sales exceeded production; it does not independently establish the reason for the difference or prove an inventory change.
- Cost of Sales per Vehicle is an approximate analytical indicator calculated using production volume as the denominator. It should not be interpreted as the actual manufacturing cost of an individual vehicle.
- Correlation and observed trends do not, by themselves, establish causation.
- Business hypotheses must be distinguished from findings directly supported by the available data.
- Project scope, analytical decisions, and documentation will be updated as development progresses.

### 11. Current Project Status

**Completed**
- Selected Volkswagen Group as the subject of analysis.
- Defined the analysis period as 2021–2025.
- Collected and structured vehicle sales, production, employee, and financial data.
- Prepared the initial Excel analytical workbook.
- Calculated sales and regional performance KPIs.
- Calculated financial performance indicators and profitability margins.
- Created preliminary sales and financial visualizations.
- Published the Excel workbook and project updates to GitHub.

**In Progress**
- Expanding regional sales analysis and business interpretation.
- Documenting findings and analytical limitations.

**Planned**
- SQL Server analysis.
- Power BI data model and interactive dashboard.
- Final business insights and recommendations.

### 12. Further Data Requirements

The current dataset supports historical sales and financial performance analysis. However, it does not provide enough detail to confirm the causes of changes in sales or profitability.

Further investigation may require:
- Sales by vehicle model and product segment.
- Sales by payment method and financing arrangements.
- Customer leads and lead-to-sale conversion rates.
- Marketing and advertising expenditure.
- Raw material, energy, and labor costs.
- Production and sales costs by vehicle model.
- More detailed regional financial performance.

These additional datasets would help evaluate business hypotheses more reliably.