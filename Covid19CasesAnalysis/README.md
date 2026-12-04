# COVID-19 Cases Analysis

This Power BI report explores changes in reported COVID-19 cases and deaths by day and county label. It uses **97,701 records** covering **February 22 through March 23, 2023**. The source stores cumulative counts for each reporting area. The report calculates daily changes by subtracting the previous day's count. [The New York Times data archive](https://github.com/nytimes/covid-19-data)

![COVID-19 Cases Analysis in Power BI with February selected, four KPI cards, county charts, and daily case and death charts](Screenshots/report-february.jpg)

## Explore the report

Open the PBIX in Power BI Desktop and use the **Date** slicer to switch between February and March. Each of the four charts uses a Top 5 county-name filter ranked by daily net cases. The documentation explains the scope of those charts and why the two cumulative cards overstate the totals.

- [Power BI report](Covid19CasesAnalysis.pbix)
- [Technical documentation and screenshots](Documentation/DOCUMENTATION.md)
- [DAX measures and verification query](Dax-Measurements/Covid19-Measures.dax)
- [Bundled source CSV](Datasets/us-counties-recent.csv)

## Data attribution

Data from The New York Times, based on reports from state and local health agencies. [Source file](https://github.com/nytimes/covid-19-data/blob/master/us-counties-recent.csv) · [License and attribution](https://github.com/nytimes/covid-19-data#license-and-attribution)
