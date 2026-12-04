# African Nuclear Power Program Tracker documentation

[Project README](../README.md) · [Portfolio](../../README.md)

## Goal and source

The report answers which program stages are represented in AfrPowerOS and which tracked countries have reported planned capacity or a target year. The source has **22 rows and 11 columns**, with one row per country. The file spans five regions. Its per-country verification dates range from **August 16 to October 5, 2026**. [Bundled CSV](../Datasets/countries.csv) · [AfrPowerOS data dictionary](https://github.com/kawacukennedy/afrpoweros/blob/main/docs/data-model.md)

| Source fields | How the report uses them |
| --- | --- |
| Country, region, and program status | Identify a record, group the programs, and drive the slicers. |
| IAEA milestone phase | Displays the recorded phase from 1 to 3, with a blank for countries without a value in the file. |
| Planned capacity and grid target year | Compare reported plans and count how many countries have values. Capacity is in GW. |
| Confidence and last verified | Show the source maintainer's confidence label and the date the country record was checked. |
| Regulator, implementing agency, and research reactor | Provide country context in the underlying data. |

The source has planned capacity for seven countries, a target year for six, and a phase for eleven. Blank numeric cells indicate that the field has no value in the file. `None` is a program status recorded for Cameroon and DR Congo. The confidence label is a source judgment for the country record. [AfrPowerOS methodology](https://github.com/kawacukennedy/afrpoweros/blob/main/docs/methodology.md)

## Semantic model

![Power BI model with single-direction relationships from DimRegion and DimStatus to countries](../Screenshot/semantic-model.jpg)

| Model table | Purpose |
| --- | --- |
| `countries` | Holds the 22 country records, including capacity, target year, phase, confidence, and full verification dates. |
| `DimRegion` | Supplies the region slicer and hosts all four measures. Its `Region` column filters `countries[Region]` through a one-to-many relationship. |
| `DimStatus` | Supplies the status slicer and chart categories. Its `Program_status` column filters `countries[Program_status]` through a one-to-many relationship. |

## Dashboard

![Unfiltered overview with the three KPI cards, status distribution, planned-capacity chart, and country table](../Screenshot/program-overview.jpg)

The cards count countries in the current selection. The left chart counts countries per program status. The right chart sorts the reported plans by capacity in GW. The details table shows each country's recorded phase, planned capacity, grid target, confidence, and full verification date. It retains records such as Cameroon and DR Congo with blank numeric fields.

![East Africa selected, with five countries, two planned-capacity figures, and three target years](../Screenshot/east-africa.jpg)

## Measures

| Measure | Calculation | All countries |
| --- | --- | ---: |
| `Countries Tracked` | Distinct count of country names | 22 |
| `Countries With Planned Capacity` | Count of nonblank planned capacity values | 7 |
| `Countries with Target` | Count of nonblank grid target years | 6 |
| `Reported Planned GW` | Sum of reported planned capacity for the current selection | 26.4 |

The two coverage cards display zero when no selected country has the relevant figure. The capacity chart uses the reported GW values. The **26.4 GW** total combines plans from seven countries at different stages. Use the country notes when interpreting individual target years or drawing conclusions about commissioning. [DAX reference](../Dax-measurements/AfrPowerOS-Measures.dax) · [Full country notes](https://github.com/kawacukennedy/afrpoweros/blob/main/data/afrpoweros.json)

## Verification

These dashboard values were checked against the bundled CSV. The DAX verification query ran in Power BI Desktop and returned the expected unfiltered counts and capacity total.

| Selection | Countries | With capacity | With target | Reported planned GW |
| --- | ---: | ---: | ---: | ---: |
| All countries | 22 | 7 | 6 | 26.4 |
| East Africa | 5 | 2 | 3 | 10.4 |
| Under Construction | 1 | 1 | 1 | 4.8 |

![DAX query result showing 22 countries, seven with planned capacity, six with a grid target, and 26.4 GW](../Screenshot/dax-verification.jpg)

East Africa shows four Preparing and one Exploring. The capacity bars are **Uganda at 8.4 GW** and **Kenya at 2.0 GW**. The Under Construction record in the CSV is **Egypt**, with **4.8 GW** and a **2028** grid target.

## Open and refresh

1. Open the [PBIX file](../Datasets/African%20Nuclear%20Power%20Program%20Tracker.pbix) in Power BI Desktop.
2. If refresh requires a different file path, use **File → Options and settings → Data source settings → Change Source** and select the [bundled CSV](../Datasets/countries.csv).
3. Paste the [DAX file](../Dax-measurements/AfrPowerOS-Measures.dax) into **DAX query view** and select **Run** to check the unfiltered figures. The query defines the measures for that run and returns one result row.

Data from AfrPowerOS. [Data license and attribution](../Datasets/LICENSE-DATA)
