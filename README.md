# HR Employee Attrition Analysis

SQL-based analysis of employee workforce, salary, job roles, and attrition patterns using PostgreSQL.

## Objective
To identify key drivers of employee attrition across 1,470 employees by joining Employee Attrition and Department data, and provide data-driven insights to improve HR retention.

## Dataset
- **HR-Employee-Attrition.csv** - 1,470 employees, employee details, salary, overtime, attrition
- **Department.csv** - Department, Location, Manager details
- Joined on `EmployeeNumber` - 1,470 matching records, no missing data

## Key Analysis
- Workforce Overview and Departmental Distribution
- Salary and Job Role Analysis
- Employee Attrition Analysis
- Advanced SQL Analysis - CTEs, Window Functions, Subqueries, RANK()
- Employee, Manager, and Location Analysis using JOINs

## Key Findings
- Attrition rate is 16.12%, with 237 out of 1,470 employees leaving the company.
- Sales department shows the highest attrition at 20.62%, with Sales Representative role highest at 39.75%.
- Overtime is the key driver - attrition is 30.52% with overtime compared to 10.43% without overtime.
- Employees who left earned lower average monthly income (4,787) than employees who stayed (6,832).
- Early tenure attrition is high - 29.82% within 0-2 years compared to 11.96% after 2 years.

## Business Recommendations
- Reduce overtime in Sales through better workload distribution and shift planning.
- Revise pay and incentives for low-paid roles like Sales Representative and Laboratory Technician.
- Strengthen onboarding and mentoring to retain employees in their first 2 years.
- Provide clear growth and promotion paths for young and single employees.
- Improve job satisfaction through regular feedback and reduced travel load.

## SQL Concepts Used
- Aggregate Functions
- GROUP BY & HAVING
- Subqueries
- CTEs
- JOINs
- Window Functions
- RANK() & DENSE_RANK()

## Project Files
- `HR_Employee_Attrition.sql`
- `HR-Employee-Attrition.csv`
- `Department.csv`

## Conclusion
The analysis shows attrition is mainly driven by overtime, low pay, and early tenure, especially in Sales. Controlling overtime, revising pay for low-paid roles, and supporting new employees can help improve retention and support data-driven HR decisions.
