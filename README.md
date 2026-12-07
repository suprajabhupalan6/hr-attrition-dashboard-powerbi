# hr-attrition-dashboard-powerbi
HR attrition analysis dashboard in Power BI using the IBM HR dataset
# HR Attrition Analytics Dashboard (Power BI)

I built this Power BI dashboard to find out **who is leaving a company and why**, using a public HR dataset. It is an end-to-end beginner project covering data cleaning, DAX measures and dashboard design.

## Business Problem
Losing employees is expensive: hiring, training and lost productivity add up. I wanted to answer three questions an HR team would ask:
1. What is the overall attrition rate?
2. Which departments, roles and age groups lose the most people?
3. Which factors (overtime, pay, tenure, satisfaction) are linked to people leaving?

## Dataset
- **IBM HR Analytics Employee Attrition & Performance** (1,470 employees, 35 columns)
- Source: [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset). It is a fictional dataset created by IBM data scientists, so it contains no real employee data.
- The CSV is included in the `data/` folder.

## Tools Used
Power BI Desktop · Power Query · DAX

## What I Did
1. **Cleaned the data in Power Query:** checked data types, missing values and duplicates, and removed columns with the same value in every row (EmployeeCount, StandardHours, Over18).
2. **Created new columns:** Attrition Flag, Age Group, Income Band, Tenure Band, and readable labels for rating columns (e.g. Job Satisfaction 1-4 → Low to Very High).
3. **Wrote DAX measures:** Total Employees, Attrition Count, Attrition Rate, Retention Rate, Avg Monthly Income, Avg Tenure, and overtime comparison measures.
4. **Designed a 2-page dashboard:** an executive overview and a page on the drivers of attrition.

## Dashboard Preview

### Page 1: Executive Overview
![Executive Overview](screenshots/page1_executive_overview.png)

### Page 2: Drivers of Attrition
![Drivers of Attrition](screenshots/page2_drivers_of_attrition.png)

## Key Findings
- The overall attrition rate is **16.1%** (237 of 1,470 employees).
- Employees who work **overtime** leave at about **30.5%**, compared with **10.4%** for those who don't. This is the clearest driver.
- Employees in their first **0-2 years** leave at **29.8%**, much higher than any longer-tenure group.
- **Sales Representatives** have the highest attrition of any job role at **39.8%**.
- Employees earning **under 3K per month** leave at **28.6%**, versus **8.9%** for those earning 10K or more.

## Recommendations
- Review overtime policies and workloads in teams where overtime is common.
- Improve onboarding and mentoring during the first two years.
- Revisit pay for the lowest-income roles.
- Look closely at the Sales Representative role (workload, targets and pay).

## Project Structure
```
├── data/          Raw dataset (CSV)
├── report/        Power BI file (.pbix)
├── screenshots/   Dashboard images
└── docs/          PDF export of the dashboard
```

## How to Open the Dashboard
1. Download `report/HR_Attrition_Dashboard.pbix`.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).

## What I Learned
- Cleaning and preparing data in Power Query
- Writing DAX measures with `CALCULATE` and `DIVIDE`
- Choosing the right chart for each question and keeping a dashboard clean
- Turning charts into written insights and recommendations

## About Me
Supraja Bhupalan
[LinkedIn](https://www.linkedin.com/in/supraja-bhupalan-94a36236b/) · [GitHub](https://github.com/suprajabhupalan6)
