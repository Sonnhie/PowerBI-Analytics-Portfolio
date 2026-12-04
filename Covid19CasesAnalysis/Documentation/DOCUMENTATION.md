# COVID-19 Cases Analysis documentation

[Project README](../README.md) · [Portfolio](../../README.md)

## Source data

The New York Times county-level snapshot contains **97,701 rows** across **30 dates**, from **February 22 through March 23, 2023**. A row represents one reporting area on one date. It includes `date`, `county`, `state`, `fips`, `cases`, and `deaths`. Cases and deaths are cumulative reported counts. Reporting corrections can produce negative day-to-day changes. The file has 2,340 rows with a blank death count. [Bundled CSV](../Datasets/us-counties-recent.csv) · [The New York Times methodology](https://github.com/nytimes/covid-19-data#methodology)

## Report walkthrough

![Saved Power BI report with February selected and daily case and death charts by county and day](../Screenshots/report-february.jpg)

| Visual | How to read it |
| --- | --- |
| Date slicer | Selects a month in `DimDate[Month name]`. February covers February 22–28, and March covers March 1–23. |
| KPI cards | Display two cumulative measures and two averages of daily net changes. The saved cumulative card bindings overstate totals. See the review below. |
| Daily net cases and deaths by county | With February selected, the bars show changes on February 28. Both charts use the five county labels ranked highest by `Daily Net Case`. The death chart sorts that group by `Daily Net Death`. |
| Daily net cases and deaths by day | Show the two daily net measures across the days shown on the X-axis. Both charts carry the same Top 5 filter definition, so read them as filtered trends. |

## Semantic model

![Power BI model showing DimDate and DimGeography connected to FactCovidDaily and Covid19-History disconnected](../Screenshots/semantic-model.jpg)

| Table | Role |
| --- | --- |
| `FactCovidDaily` | Stores the dated case and death snapshots and hosts the report's measures. |
| `DimDate` | Filters the fact table through an active one-to-many relationship on `date`. It supplies the reporting dates and the month slicer. |
| `DimGeography` | Filters the fact table through an active one-to-many relationship on `county`. The dimension exposes `county`, `state`, and `fips`. |
| `Covid19-History` | Disconnected source table used by the saved `CumulativeCases` and `CumulativeDeath` cards. |

Both active relationships filter from the dimension into `FactCovidDaily`.

## DAX measures

The [DAX file](../Dax-Measurements/Covid19-Measures.dax) records all ten model measures and includes a query that returns March 22 and March 23 in DAX query view. [Microsoft DAX query measure syntax](https://learn.microsoft.com/en-us/dax/measure-statement-dax)

| Measure | Calculation |
| --- | --- |
| `Total Cumulative Cases` and `Total Cumulative Death` | Take the latest date in the current selection and sum the corresponding fact column for that date. |
| `Previous Day Case` and `Previous Day Death` | Evaluate the corresponding fact-based cumulative measure with the date context shifted one day earlier. |
| `Daily Net Case` and `Daily Net Death` | Subtract the previous-day count from the current count. Return blank if either count is missing. |
| `Average Cases Per Day` and `Average Death per day` | Use `AVERAGEX` to evaluate the daily net measure once per date and average the available changes. |
| `CumulativeCases` and `CumulativeDeath` | Sum counts from `Covid19-History`. The date filters in the formulas cannot reach that disconnected table. |

![Daily Net Case formula in Power BI showing the previous-day subtraction and blank checks](../Screenshots/daily-net-case-dax.jpg)

## Validation and review

### Checks against the source CSV

The DAX verification query matched the bundled CSV for both dates across all reporting areas. Each daily change compares the displayed date with its preceding calendar day.

| Date | Cumulative cases | Cumulative deaths | Daily net cases | Daily net deaths |
| --- | ---: | ---: | ---: | ---: |
| March 22, 2023 | 103,864,942 | 1,134,914 | 51,812 | 736 |
| March 23, 2023 | 103,910,087 | 1,135,344 | 45,145 | 430 |

![Power BI DAX query results showing cumulative totals and daily changes for March 22 and March 23](../Screenshots/dax-validation-results.jpg)

- The February view has six comparable day-to-day changes across its seven dates. The source averages are **20,998.67 cases per day** and **411.17 deaths per day**, displayed as **21K** and **411** on the cards.
- In the February county charts, Los Angeles shows **935 net cases** and **15 net deaths** on February 28. Both match the differences between the February 27 and February 28 source rows.

### Findings in the saved report

1. **Cumulative card bindings.** The saved cards display **3,104,006,437 cases** and **33,912,273 deaths**. Those are sums of the repeated cumulative snapshots across all 30 dates. Use `Total Cumulative Cases` and `Total Cumulative Death` on the cards for figures as of the latest selected date.
2. **Daily chart axes.** Both trend charts use the day-of-month level of the date hierarchy. Use plain `DimDate[date]` so February 23 and March 23 occupy separate points when both months are visible.
3. **County identity.** The relationship joins on county name alone, and the CSV contains eight reporting areas named Orange. Use a five-digit FIPS code where available and a state-qualified reporting-area key where FIPS is blank.
4. **Chart scope.** The saved Top 5 filter ranks all four charts by net cases. Label the death chart as showing deaths for the five case-ranked labels. To show an overall trend, clear the Top 5 filter on the two date charts.

## Open, refresh, and verify

1. Open the [Power BI report](../Covid19CasesAnalysis.pbix) in Power BI Desktop.
2. If refresh requests a local path, go to **File → Options and settings → Data source settings → Change Source** and select the [bundled CSV](../Datasets/us-counties-recent.csv).
3. In **DAX query view**, paste and run the [DAX file](../Dax-Measurements/Covid19-Measures.dax). Compare the two rows with the validation table above.

Data from The New York Times, based on reports from state and local health agencies. [Source archive and usage terms](https://github.com/nytimes/covid-19-data#license-and-attribution)
