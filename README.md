# HR People Analytics Dashboard
Built with Power BI | Sample Dataset | 4-Page Interactive Report

📊 Project Overview
This project is a fully interactive HR People Analytics dashboard built in Power BI. It was designed to simulate a real-world business intelligence solution for an HR team, covering workforce headcount, attrition analysis, demographic breakdowns, and hiring trends.
The dataset was generated to reflect realistic HR data across 500 employees, 7 departments, and 6 job levels — with a 14.8% attrition rate that mirrors industry benchmarks.

📁 Dashboard Pages
PageTitleDescription1Executive OverviewHigh-level KPIs, headcount by department, gender split, attrition table2Attrition AnalysisWho is leaving, why, attrition by tenure band and department3Workforce DemographicsGender distribution, age histogram, salary by level, treemap4Hiring TrendsYTD hires/exits, monthly trends, hires by department and job level

🛠️ Tools & Skills Used

Power BI Desktop — report building, data modeling, DAX
Power Query — data transformation and cleaning
DAX — custom measures and calculated columns
Data Modeling — star schema with fact and dimension tables
CSV — sample dataset ingestion


📐 Data Model

FactEmployees — core employee table (500 rows)
DimDate — custom date table built in DAX using CALENDAR()
Relationships set on HireDate (active) and ExitDate (inactive, activated via USERELATIONSHIP())


🧮 Key DAX Measures
dax-- Attrition Rate
Attrition Rate =
DIVIDE(
    [Attrited Employees],
    [Total Employees],
    0
)

-- Average Tenure
Avg Tenure (Years) =
AVERAGEX(
    FactEmployees,
    VAR ExitOrToday =
        IF(ISBLANK(FactEmployees[ExitDate]), TODAY(), FactEmployees[ExitDate])
    RETURN
        DATEDIFF(FactEmployees[HireDate], ExitOrToday, YEAR)
)

-- Total Hires YTD
Total Hires YTD =
CALCULATE(
    COUNTROWS(FactEmployees),
    USERELATIONSHIP(DimDate[Date], FactEmployees[HireDate]),
    DATESYTD(DimDate[Date])
)

🎨 Design System
RoleColorHexPrimaryNavy Blue#1E3A5FAccentOcean Teal#2E86ABNegativeCoral#E84855PositiveEmerald#44BBA4BackgroundLight Gray#F2F3F4

Font: Segoe UI throughout
Custom Power BI theme JSON included in repo


📂 Files in This Repo
├── HR_Sample_Dataset.csv          # Raw dataset (500 employees)
├── HR_Dashboard_Theme.json        # Custom Power BI theme file
├── HR_PowerBI_Dashboard_Guide.docx # Full build guide (DAX, layout, design)
├── README.md                      # This file

💡 Key Insights from the Data

Sales and Finance have the highest attrition rate at 19%
Marketing has the lowest attrition at 8%
Employees with less than 1 year of tenure are most likely to leave
Engineering has the highest average salary at $105,950
Workforce is 55% Male, 41% Female, 3% Non-binary
