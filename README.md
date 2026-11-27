# HR Analytics: Employee Attrition Analysis

I wanted to find out who leaves a company and why, so I analyzed an HR dataset of 1,470 employees in Python (Pandas, Matplotlib, Seaborn) and then built an interactive Power BI dashboard so the same findings can be explored by department, job role and other filters.

Dataset: [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) on Kaggle. It's a fictional dataset created by IBM data scientists, so the findings show how I approach attrition analysis, not real company data. It's small (about 71 KB), so I've included the CSV in the `data` folder.

## What I did

1. Checked the data: 1,470 rows and 35 columns, no missing values and no duplicate rows.
2. Worked out the overall attrition rate, then compared it across gender, department, age group, job role, overtime, job satisfaction, monthly income and years at the company. For age, income and tenure I grouped the numbers into bands first.
3. Charted each comparison with Matplotlib and Seaborn.
4. Built a Power BI dashboard on the same data.

## What I found

237 of the 1,470 employees left, an overall attrition rate of **16.12%**.

**Overtime is the biggest gap.** 30.53% of employees who work overtime left (127 of 416), compared with 10.44% of those who don't (110 of 1,054). That's about three times as high.

**Younger and newer employees leave most.**
- Ages 18 to 25 have the highest attrition at 35.77% (44 of 123). Ages 36 to 45 have the lowest at 9.19%.
- Employees in their first year (0 to 1 years at the company) leave at 34.88%, while those with 11+ years leave at 8.13%.

**Low pay and low satisfaction go with higher attrition.**
- The lowest income band (monthly income up to 3,000) has 28.61% attrition, against 8.90% for the highest band (above 10,000).
- Employees who rated their job satisfaction as low (1) left at 22.84%, against 11.33% for those who rated it very high (4).

**Some roles and departments are hit harder.**
- Sales has the highest department attrition at 20.63%, then Human Resources (19.05%) and Research & Development (13.84%).
- By job role, Sales Representatives lead at 39.76% (33 of 83), followed by Laboratory Technicians (23.94%) and HR (23.08%). Research Directors (2.50%) and Managers (4.90%) have the lowest.

**Gender makes little difference.** 17.01% for men and 14.80% for women.

## Power BI dashboard

I built a single-page interactive dashboard on the same data, so attrition can be explored without reading any code. The slicers for department, overtime and job satisfaction filter everything on the page.

![Dashboard overview](dashboard/dashboard_overview.png)

- **KPI cards:** Total Employees, Employees Left, Active Employees and Attrition Rate. These are DAX measures, and the same Attrition Rate measure drives every chart.
- **Charts (attrition rate by):** age group, gender, overtime, department, job satisfaction, income group, years at company and job role.
- **Slicers:** department, overtime and job satisfaction.

## What I'd suggest to HR

- Look at overtime first. It has the clearest link to attrition, so reducing overtime or spreading it more evenly is a good place to start.
- Put extra support into the first year. Almost 35% of employees with 0 to 1 years at the company leave.
- Check pay and workload for Sales Representatives and Laboratory Technicians, the two roles with the highest attrition.
- Pay attention to low job satisfaction scores and the lowest income band as early warning signs.

## Limitations

- The dataset is fictional and fairly small, so these results shouldn't be treated as real-world rates.
- Some groups are small. For example, there are only 83 Sales Representatives and 123 employees aged 18 to 25, so their rates can swing a lot.
- This is descriptive analysis. It shows which groups leave more often but doesn't prove why, and groups overlap (for example, younger employees are more likely to be in the lowest income band).
- I didn't build a prediction model here. That would be a natural next step.

## Files

```
hr-attrition-analysis/
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── notebooks/
│   └── HR_Analysis.ipynb
├── dashboard/
│   ├── dashboard_overview.png
│   └── hr_employee_attrition.pbix
└── README.md
```

## How to run it

1. Install Python with pandas, numpy, matplotlib, seaborn and Jupyter.
2. Open `notebooks/HR_Analysis.ipynb`. It reads the CSV from the `data` folder.
3. To open the dashboard, you need Power BI Desktop (free for Windows). Open `hr_employee_attrition.pbix` in the `dashboard` folder. If a data refresh fails, point the data source at the CSV in the `data` folder.

Tools: Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI (DAX)
