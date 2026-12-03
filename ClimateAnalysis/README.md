# Climate Pulse

Climate Pulse is a Power BI report for exploring the monthly T10 series, the cold-temperature component of the Actuaries Climate Index. Select a year to compare the original monthly values with their five-year smoothed counterpart by month and region. The source workbook covers January 1961 through November 2025.

![Climate Pulse dashboard with 1972 selected, six indicator cards, a monthly bar chart, and a regional line chart](Screenshots/Screenshot%202026-12-02%20164308.png)

The 1972 view shows an unsmoothed average of **0.66** and a smoothed average of **0.13**. The cards and charts use standardized anomaly units.

## Project files

- [Power BI report](ClimateAnalysisPulse.pbix)
- [Actuaries Climate Index v1.1 source workbook](Datasets/ACI_v1.1_Values_Through_Nov_2025_in_English-2.xlsx)
- [DAX measures and summary query](Dax-Measurements/Basic-measures.dax)
- [Technical documentation and screenshots](DOCUMENTATION.md)

Open the report in Power BI Desktop and use the **Year** dropdown. See the technical documentation for model relationships, metric definitions, and the refresh steps.
