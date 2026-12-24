# HR Employee Attrition Dashboard

A Power BI dashboard that shows which employees leave the company and why.

**Tool:** Power BI
**Data:** [IBM HR Analytics data](https://github.com/IBM/employee-attrition-aif360/tree/master/data) (1,470 employees)

## Files

| File | What it is |
|---|---|
| `hr_attrition.csv` | The dataset |
| `HR_Attrition_Dashboard.pbit` | The Power BI dashboard |

## Dashboard pages

1. **Overview:** employees, employees who left, attrition rate, and attrition by department, age group, marital status and job role.
2. **Why Employees Leave:** attrition by overtime, business travel, job satisfaction, income and years at the company.

Red bars show groups with attrition above the company average.

![Overview page](images/1.png)
![Why employees leave page](images/2.png)

## Key findings

- **16.1%** of employees left the company (237 of 1,470).
- Employees who work **overtime** leave 3 times more often (30.5% vs 10.4%).
- **Young employees (18-25)** have the highest attrition rate (35.8%).
- **Sales Representatives** leave the most (39.8%) of all job roles.
- Employees in their **first 2 years** leave the most (29.8%).

## How to open

1. Open `HR_Attrition_Dashboard.pbit` in Power BI Desktop.
2. When asked, paste the full path of `hr_attrition.csv` and click **Load**.
