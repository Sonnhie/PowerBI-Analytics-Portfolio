# Climate Pulse technical documentation

[Project README](README.md) · [Portfolio](../README.md)

## Source data and grain

The report uses the **T10 Monthly** sheet in the Actuaries Climate Index v1.1 workbook. T10 measures changes in the frequency of temperatures below the 10th percentile relative to the 1961–1990 reference period. The values are standardized anomalies. The workbook provides both the original monthly series and a five-year moving average. [Bundled workbook](Datasets/ACI_v1.1_Values_Through_Nov_2025_in_English-2.xlsx) · [Actuaries Climate Index methodology](https://actuariesclimateindex.org/about/) · [November 2025 data release](https://actuariesclimateindex.org/news/quarterly-release-with-data-through-november-2025-released-on-june-25-2026/)

The worksheet stores months across columns and puts the two series in separate blocks. The `FactClimate` table stores one observation per month, region code, and measurement type in the fields `Date`, `Region`, `MeasureType`, and `Value`. Dates use the first day of each month. The 779 months, 15 region codes, and two series yield **23,370 observations**, matching the Power BI data view.

![FactClimate data view with region, measurement type, value, and date columns and a total of 23,370 rows](Screenshots/Screenshot%202026-12-02%20164510.png)

## Semantic model

| Dimension | Relationship to `FactClimate` | Role |
| --- | --- | --- |
| `DimDate` | One-to-many on `Date`, with bidirectional filtering | Year and month grouping and prior-year comparisons |
| `DimMeasurementType` | One-to-many on `MeasureType` | Filters the smoothed and unsmoothed series |
| `DimRegion` | One-to-many on `Region` | Groups values by the workbook's region codes |

![Model view showing the date, measurement type, and region dimensions connected to FactClimate](Screenshots/Screenshot%202026-12-02%20164704.png)

## Report walkthrough

![Climate Pulse report with the Year slicer set to 1972, indicator cards, monthly columns, and lines by region](Screenshots/Screenshot%202026-12-02%20164308.png)

The **Year** slicer sets the time period for the six cards and both charts. The columns compare the two series by calendar month. The lines compare the same series by region code.

| Card | DAX calculation | 1972 screenshot |
| --- | --- | ---: |
| Average Indicator | Average of `FactClimate[Value]` across both series in the selected year | 0.39 |
| Highest Indicator | Maximum `Value` in the selected year | 3.29 |
| Lowest Indicator | Minimum `Value` in the selected year | −1.30 |
| Smoothed Average | Average of the workbook's `Smoothed` values in the selected year | 0.13 |
| Unsmooth Average | Average of the workbook's `Unsmoothed` values in the selected year | 0.66 |
| Previous Year Indicator | Average Indicator for the corresponding dates one year earlier | 0.11 |

[Basic-measures.dax](Dax-Measurements/Basic-measures.dax) also defines `Total Observation` as the fact row count and `YoY Indicator Change` as the current average minus the prior-year average, returning blank when either average is missing.

## Output review

- Recalculating the cards from the 1972 workbook rows and the prior-year card from the 1971 rows reproduces all six displayed values.
- The report includes aggregate geography codes `CAN`, `USA`, and `USC` alongside subregions. The overall card averages all included rows equally, so it represents a report-wide mean across series and overlapping geographies.
- The two charts assign different colors to the same series. Read each legend when comparing the charts.
- The source ends in November 2025, so the 2025 selection covers 11 months.

## Open and verify

1. Open [ClimateAnalysisPulse.pbix](ClimateAnalysisPulse.pbix) in Power BI Desktop.
2. Select **1972** in the **Year** slicer and compare the six cards with the table above.
3. If refresh requires a new file path, open **File → Options and settings → Data source settings**, select the workbook connection, and use **Change Source** to point it at the included workbook. Refresh the report.
4. In **DAX query view**, run the saved summary query or paste [Basic-measures.dax](Dax-Measurements/Basic-measures.dax). The query returns the eight measures for its own filter context.
