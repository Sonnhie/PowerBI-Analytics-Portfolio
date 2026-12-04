# African Nuclear Power Program Tracker

This Power BI report compares civilian nuclear power programs across **22 countries in five African regions** covered by AfrPowerOS. It shows each country's program status and highlights where the dataset records planned capacity or a grid-connection target.

![Power BI dashboard showing 22 tracked countries, seven with planned capacity, six with a grid target, and charts by status and country](Screenshot/program-overview.jpg)

## Findings

- **11 countries are Exploring** and **7 are Preparing**. Of the remaining four, one is Under Construction, one is Operating, and two have a status of None.
- **Seven countries report planned capacity.** The largest figures in the file are Uganda at **8.4 GW**, South Africa at **5.2 GW**, and Egypt at **4.8 GW**.
- **Six countries have a grid target year.** The year can refer to an initial unit. For example, Uganda's **2031** target applies to the first unit, and **8.4 GW** refers to the full planned plant. [AfrPowerOS country notes](https://github.com/kawacukennedy/afrpoweros/blob/main/data/afrpoweros.json)

## Project files

- [Power BI report](Datasets/African%20Nuclear%20Power%20Program%20Tracker.pbix)
- [Technical documentation](Documentation/DOCUMENTATION.md)
- [DAX measures and verification query](Dax-measurements/AfrPowerOS-Measures.dax)
- [Country data](Datasets/countries.csv)
- [Report and model screenshots](Screenshot/)

Open the report in Power BI Desktop and use the **Region** and **Program_status** slicers. The KPI cards and charts respond to the selection.

## Data attribution

Data from **AfrPowerOS — African Nuclear & Energy Infrastructure Intelligence**, licensed under **CC BY 4.0**. [Source repository](https://github.com/kawacukennedy/afrpoweros) · [Dataset license](Datasets/LICENSE-DATA)
