# Automotive Sales Analytics
## Project Documentation

**Version 3.0 | Power BI Dashboard Completed**  
**Company:** Volkswagen Group  
**Analysis Period:** 2021–2025

### 1. Project Overview

This project analyzes the sales and financial performance of Volkswagen Group using publicly available company data.

The project focuses on transforming historical business data into meaningful performance metrics, examining trends, comparing regional sales performance, and evaluating financial results.

The analysis was conducted using Microsoft Excel for data preparation and KPI calculations, followed by the development of an interactive Power BI dashboard for business performance monitoring.

### 2. Main Objective

The main objective is to demonstrate practical data analytics and business intelligence skills through a real-world company case study.

The project aims to:

- Evaluate Volkswagen Group's sales performance over time.
- Compare domestic and international vehicle sales.
- Analyze revenue and operating profitability.
- Examine changes in business performance across years.
- Present key performance indicators through an interactive dashboard.

### 3. Business Context

Volkswagen Group operates in the global automotive industry.

This project examines the company's historical performance from 2021 to 2025, with particular attention to two dimensions:

- **Sales Performance:** Vehicle sales, regional distribution, and annual growth.
- **Financial Performance:** Sales revenue, cost of sales, gross profit, operating result, and profitability margins.

Germany is treated as the domestic market for the regional comparison, while sales outside Germany are grouped under the category "Abroad".

The project uses reported company data and does not attempt to represent the entire automotive industry.

### 4. Key Business Questions

**Sales and Regional Performance**

- How did Volkswagen Group's total vehicle sales change between 2021 and 2025?
- How does vehicle sales performance differ between Germany and international markets?
- How has the share of international sales in total vehicle sales changed?
- How did annual vehicle sales growth develop over the analysis period?

**Financial Performance**

- How did sales revenue change between 2021 and 2025?
- How did operating result and operating result margin evolve?
- Were changes in revenue accompanied by similar changes in vehicle sales?
- What additional information would be required to explain changes in operating performance?

**Business Investigation**

- Could changes in product mix, production costs, energy prices, or marketing expenses help explain observed trends?
- What additional data would be required to evaluate opportunities for domestic and international market growth?

### 5. Data Sources and Structure

The project uses publicly available Volkswagen Group information, including company annual reports and Five-Year Review data.

The Excel workbook contains structured sales and financial datasets.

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
- Cost of Sales per Vehicle (proxy indicator)

### 6. Tools and Technologies

- **Microsoft Excel:** Data preparation, cleaning, KPI calculations, exploratory analysis, and preliminary visualizations.
- **Microsoft Power BI:** Data modeling, DAX measures, interactive visualizations, and dashboard development.
- **Git and GitHub:** Version control, project documentation, and portfolio publication.

SQL Server and Python are potential extensions for future analytical development and are not presented as tools used in the completed version of this project.

### 7. Project Workflow

1. **Business Problem Definition:** Defined the company, analysis period, business questions, and analytical scope.
2. **Data Collection and Preparation:** Collected publicly available data, organized datasets, and checked data consistency.
3. **Exploratory Analysis in Excel:** Calculated KPIs, examined trends, compared regional performance, and analyzed financial indicators.
4. **Power BI Development:** Built the data model, created measures, and developed an interactive dashboard.
5. **Validation:** Checked calculations and reviewed KPI values and visualizations.
6. **Documentation and Publication:** Prepared project documentation and published the deliverables on GitHub.

### 8. Project Deliverables

The completed project includes:

- A structured Excel workbook containing sales and financial data analysis.
- KPI calculations and preliminary visualizations.
- An interactive Power BI dashboard.
- A Power BI report file (.pbix).
- Dashboard preview in PNG format.
- Dashboard report in PDF format.
- Project documentation and a public GitHub repository.

### 9. Key Performance Indicators (KPIs)

**Sales KPIs**

- Total Vehicle Sales
- Germany Vehicle Sales
- Abroad Vehicle Sales
- Germany Sales Share
- Abroad Sales Share
- Annual Sales Growth

**Financial KPIs**

- Sales Revenue
- Operating Result
- Operating Result Margin

The dashboard focuses on the main sales and financial indicators selected for the current project scope.

### 10. Project Principles and Assumptions

- The analysis is based on publicly available Volkswagen Group data.
- Financial and operational metrics retain their original definitions and units.
- Germany and Abroad are treated as separate sales regions.
- Total vehicle sales are calculated by adding Germany and Abroad sales.
- Sales volume, revenue, production, and profitability are different measures and must not be interpreted interchangeably.
- A negative Production–Sales Gap indicates that sales exceeded production; it does not independently establish the reason for the difference or prove an inventory change.
- Cost of Sales per Vehicle is an approximate analytical indicator and should not be interpreted as the actual manufacturing cost of an individual vehicle.
- Correlation and observed trends do not, by themselves, establish causation.
- Business hypotheses must be distinguished from findings directly supported by the available data.

### 11. Current Project Status

**Completed**

- Selected Volkswagen Group as the subject of analysis.
- Defined the analysis period as 2021–2025.
- Collected and structured vehicle sales, production, employee, and financial data.
- Prepared the Excel analytical workbook.
- Calculated and validated sales and financial KPIs.
- Developed sales and financial visualizations.
- Created the Power BI data model and interactive dashboard.
- Tested dashboard filters and reviewed visual outputs.
- Exported dashboard previews in PNG and PDF formats.
- Published project files and documentation to GitHub.

**Potential Future Extensions**

- SQL Server-based business analysis.
- Python-based exploratory and statistical analysis.
- More detailed business investigations using additional datasets.
- Further dashboard enhancements and analytical recommendations.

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