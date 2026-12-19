# HR Analytics Dashboard

An interactive Microsoft Excel dashboard built on the IBM HR Analytics Employee Attrition dataset (1,470 employees, 2015–2022).

Most Excel HR projects stop at basic headcount and attrition percentages. I wanted this one to go a step further and answer the questions an HR lead or finance team actually asks: how much is turnover costing us, which current employees are most likely to leave next, is there a pay gap within the same role and level, and what is the ROI of a retention budget?



## What's Inside the Workbook

The workbook (`HR_Analytics_Dashboard.xlsx`) has 11 sheets—7 visual pages with left-sidebar navigation and 4 backend data/calculation sheets:

1. **Home** — Project overview, dataset summary, and quick-jump cards to every dashboard.
2. **HR Dashboard** — Main overview with KPI cards, 2015–2022 attrition trend, department split, workforce composition (department x gender), and a top job roles table.
3. **Attrition Analysis** — Breakdown of turnover by department, age group, gender, job role, overtime, and tenure.
4. **Workforce Analysis** — Headcount distribution across departments, gender, age bands, education levels, job roles, and years at company.
5. **Salary & Performance** — Monthly income by department and role, salary bands, job satisfaction, performance ratings, and active vs. exited pay gaps.
6. **Decision Lab** — Financial turnover cost model, a 0–100 flight-risk scoring model for active staff, controlled pay-equity check (same role and level), a Top 10 high-risk watchlist, and an editable What-If Retention ROI simulator.
7. **Insights** — Summary of the main findings and prioritized retention actions.
8. **HR_Data** — Original untouched dataset (1,470 rows x 37 columns).
9. **Data_Cleaning** — Cleaned Excel Table (`tbl_HR_Clean`) with 0 nulls, 0 duplicates, 3 constant columns removed (`EmployeeCount`, `Over18`, `StandardHours`), and formula-driven helper columns for bands, replacement cost, compa-ratio, and flight risk.
10. **Pivot_Analysis** — Dynamic summary tables driven by `SUBTOTAL` + `SUMPRODUCT` so every chart and KPI responds live when slicers are clicked.
11. **KPI_Calculations** — Formula reference sheet documenting every KPI, its definition, and both full-dataset and slicer-filtered values.

## Key Findings from the Data

- **Overall turnover:** 237 out of 1,470 employees left (**16.1%** attrition rate).
- **Overtime is the biggest driver:** Staff working overtime leave at **30.5%** (127/416) compared to **10.4%** (110/1,054) for non-overtime staff—nearly 3x higher.
- **High-risk roles:** Sales Representatives (**39.8%**, 33/83) and Laboratory Technicians (**23.9%**, 62/259) account for a disproportionate share of exits.
- **Early-tenure drop-off:** Employees with 0–2 years at the company have a **29.8%** exit rate (102/342), making up 43% of all attrition.
- **Pay gap between active and exited staff:** Leavers earned an average of **$4,787/month** vs **$6,833/month** for active employees. The Under $3k band sees **28.6%** attrition vs **3.8%** in the $15k+ band.
- **Turnover cost & flight risk (Decision Lab):** Using SHRM tiered replacement multipliers (0.5x to 2.0x annual salary by job level), historical exits represent an estimated **$12.05M** in replacement cost (**79.7%** regrettable attrition). On the active workforce, the rule-based flight-risk model flags **54 High-Risk employees** (**$4.88M** in immediate cost exposure; backtested at 59.1% exit rate vs 5.0% for Low Risk).
- **Controlled pay equity:** Comparing employees strictly against peers in the same `JobRole` and `JobLevel`, overall gender compa-ratios are nearly balanced (Female **0.995** vs Male **1.004**), though **283 active employees** sit below a 0.85 compa-ratio.

## Screenshots

### Attrition Analysis


### Retention Decision Lab


### Workforce & Compensation Views
| Workforce Analysis | Salary & Performance |
| :---: | :---: |
|  |  |

## Repository Structure

```text
├── HR_Analytics_Dashboard.xlsx        # Main interactive Excel workbook
├── Raw_Dataset/
│   ├── HR_Analytics_Raw.csv
│   └── HR_Analytics_Original_Source.xlsx
├── Cleaned_Dataset/
│   └── HR_Analytics_Cleaned.csv
├── Screenshots/
│   ├── 01_Home.png
│   ├── 02_HR_Dashboard.png
│   ├── 03_Attrition_Analysis.png
│   ├── 04_Workforce_Analysis.png
│   ├── 05_Salary_Performance.png
│   ├── 06_Decision_Lab.png
│   └── 07_Insights.png

```

## How to Use

1. Download `HR_Analytics_Dashboard.xlsx` and open it in **Microsoft Excel (Desktop)**. Excel Web and Google Sheets do not render all native Table Slicers cleanly.
2. Click any button on the **Department, Gender, OverTime, or Education** slicers at the top of any analytical sheet—all 20 slicers share the same caches, so filtering on one tab updates every dashboard automatically.
3. On the **Decision Lab** tab, edit the 4 blue input cells in the **What-If Retention ROI Simulator** (bonus per employee, expected save rate, replacement cost scale, and target coverage) to test different retention budgets.

## Author

**Kalpesh Kolte**  

