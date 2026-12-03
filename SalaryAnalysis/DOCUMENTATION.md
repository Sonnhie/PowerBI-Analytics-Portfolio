# Job Market and Salary Analysis technical documentation

[Project README](README.md) · [Portfolio](../README.md)

## Source data and grain

The source CSV contains **672 records** with fields such as job title, salary estimate, company, location, industry, and sector. The captured model reports **582 rows** in `Cleaned_salary_data`, with one row counted per posting. The model has separate minimum and maximum salary columns, a role category, and a state abbreviation. Consult the report's Power Query steps for the exact transformation rules. [Raw job postings CSV](Datasets/Uncleaned_DS_jobs.csv)

## Semantic model

Five dimensions filter `Cleaned_salary_data` through one-to-many relationships.

| Dimension | Fact column | Purpose |
| --- | --- | --- |
| `DimRole` | `Role Type` | Job role slicer and salary range comparison |
| `DimSector` | `Sector` | Sector breakdowns |
| `DimState` | `States Abbreviation` | State breakdowns |
| `DimCompanyName` | `Company Name` | Company grouping |
| `DimCompanySize` | `Size` | Company size grouping |

![Power BI model view showing five dimensions connected to Cleaned_salary_data and the model measure list](Screenshots/image02.png)

## Report walkthrough

![Salary report with 582 postings, 372 hiring companies, and salary comparisons by role, sector, and state](Screenshots/image01.png)

The **Job Role** slicer offers Data Analyst, Data Engineer, Data Scientist, Machine Learning Engineer, and Others. The role chart compares the mean lower and upper bounds of salary ranges. The sector and state charts use the **Average estimated salary** measure to compare mean upper bounds.

| Card | DAX calculation | Screenshot |
| --- | --- | ---: |
| Average estimated salary | Average of `Max. Salary` | $147,398.63 |
| Highest Estimated Salary | Larger of the averages of `Min. Salary` and `Max. Salary` | $147,398.63 |
| Median Estimated Salary | Median of `Max. Salary` | $132,000.00 |
| Total Job Postings | Row count of `Cleaned_salary_data` | 582 |
| Total Hiring Company | Distinct count of `Company Name` | 372 |

## Output review

![DAX query view showing the measure formulas and a one-row result with 582 postings and a median upper estimate of 132000](Screenshots/image03.png)

- The two $147,398.63 cards agree because the average upper bound is the larger of the two averages. The **Highest Estimated Salary** label can suggest a maximum for a single posting, so use the calculation above when interpreting it.
- Delaware has the highest mean upper salary estimate in the screenshot. The state chart displays averages without posting counts, which limits what the ranking can say about the state job markets.
- The [standalone DAX notes](Dax-Measurements/01.%20KPI-Cards.dax) repeat `Total Job Postings`, use different formulas for some grouped measures, and omit `Total Hiring Company` and `Total Job posting by Role`. Use the measures in the Power BI model and the captured query when checking the dashboard's definitions.

## Open and verify

1. Open [Job market analysis measures.pbix](Job%20market%20analysis%20measures.pbix) in Power BI Desktop.
2. Clear the **Job Role** selection to compare the dashboard with the screenshot. Select a role to inspect its results.
3. If refresh requires a new file path, open **File → Options and settings → Data source settings**, select the CSV connection, and use **Change Source** to point it at the included CSV. Refresh the report.
4. To check the overall KPI values, run this query in **DAX query view** against the report's existing model measures.

```dax
EVALUATE
ROW(
    "Average estimated salary", [Average estimated salary],
    "Highest Estimated Salary", [Highest Estimated Salary],
    "Median Estimated Salary", [Median Estimated Salary],
    "Total Job Postings", [Total Job Postings],
    "Total Hiring Company", [Total Hiring Company]
)
```
