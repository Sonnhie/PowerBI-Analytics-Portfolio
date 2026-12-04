# Power BI Analytics Portfolio

A personal business intelligence portfolio with four Power BI Desktop projects. Each pairs an interactive report with its source data, DAX reference, and screenshots of the report and model.

## Projects

| Project | What the report answers | Documentation |
| --- | --- | --- |
| [Climate Pulse](ClimateAnalysis/README.md) | How do monthly cold-temperature extremes vary by year and region in the Actuaries Climate Index T10 series? | [Source data, model, and report walkthrough](ClimateAnalysis/Documentation/DOCUMENTATION.md) |
| [Job Market and Salary Analysis](SalaryAnalysis/README.md) | How do advertised salary ranges compare across data job roles, industries, and U.S. states in the supplied postings? | [Source data, model, and KPI definitions](SalaryAnalysis/Documentation/DOCUMENTATION.md) |
| [COVID-19 Cases Analysis](Covid19CasesAnalysis/README.md) | How did reported cases and deaths change by day and county label in the February–March 2023 snapshot? | [Source data, model, and verification](Covid19CasesAnalysis/Documentation/DOCUMENTATION.md) |
| [African Nuclear Power Program Tracker](AfrPowerOSAnalysis/README.md) | Where do the 22 tracked civilian nuclear power programs stand, and which countries report planned capacity or a grid target? | [Source data, model, and dashboard checks](AfrPowerOSAnalysis/Documentation/DOCUMENTATION.md) |

## Repository structure

| Location | Contents |
| --- | --- |
| Project folders | One Power BI Desktop report per project, with a README and a technical walkthrough |
| `Datasets/` | The source workbook or CSV used by the project |
| DAX measurement folders | A readable reference for key report calculations |
| `Documentation/` | Source notes, model relationships, measures, and report walkthroughs |
| Screenshot folders | Report and model captures used in the project documentation |

## View the reports

Read the project documentation to see the report outputs and how to interpret them. For interactive exploration, download this repository and open a project's `.pbix` file in Power BI Desktop. If a refresh asks for the original source path, point the report to the matching file in its `Datasets/` folder.
