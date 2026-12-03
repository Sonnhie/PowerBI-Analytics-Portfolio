# Power BI Analytics Portfolio

A personal business intelligence portfolio with two Power BI Desktop projects. Each pairs an interactive report with its source data, DAX reference, and screenshots of the report and model.

## Projects

| Project | What the report answers | Documentation |
| --- | --- | --- |
| [Climate Pulse](ClimateAnalysis/README.md) | How do monthly cold-temperature extremes vary by year and region in the Actuaries Climate Index T10 series? | [Source data, model, and report walkthrough](ClimateAnalysis/DOCUMENTATION.md) |
| [Job Market and Salary Analysis](SalaryAnalysis/README.md) | How do advertised salary ranges compare across data job roles, industries, and U.S. states in the supplied postings? | [Source data, model, and KPI definitions](SalaryAnalysis/DOCUMENTATION.md) |

## Repository structure

| Location | Contents |
| --- | --- |
| [ClimateAnalysis](ClimateAnalysis/) and [SalaryAnalysis](SalaryAnalysis/) | One Power BI Desktop report per project, with a README and a technical walkthrough |
| `Datasets/` | The source workbook or CSV used by the project |
| `Dax-Measurements/` | A readable reference for key report calculations |
| `Screenshots/` | Report and model captures used in the project documentation |

## View the reports

Read the project documentation to see the report outputs and how to interpret them. For interactive exploration, download this repository and open a project's `.pbix` file in Power BI Desktop. If a refresh asks for the original source path, point the report to the matching file in its `Datasets/` folder.
