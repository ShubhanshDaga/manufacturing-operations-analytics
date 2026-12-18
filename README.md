# Manufacturing Operations & Quality Intelligence

An original AI-assisted, Power BI-ready business intelligence portfolio project using **synthetic manufacturing shift data**. The deliverables include a filterable browser dashboard, an import-ready CSV and DAX measure definitions for building the equivalent report in Power BI Desktop. This is a learning project, not real company production data, and the prototype is HTML/JavaScript, not a native Power BI .pbix file.

## Business problem

Operations leaders need to identify downtime hotspots, measure production availability and monitor quality across facilities, production lines and shifts. The dataset represents 60 days (July 1 to August 29, 2025), four plants, three lines and two shifts per day.

## Executive results (synthetic example)

| KPI | Result |
|---|---:|
| Shift records | 1,440 |
| Planned production time | 691,200 minutes |
| Downtime | 57,473 minutes (957.88 hours) |
| Availability | 91.69% |
| Units produced | 728,432 |
| Defective units | 20,850 |
| Defect rate | 2.86% |
| Plant with highest downtime | Pune: 16,452 minutes (274.2 hours) |

Pune accounts for approximately 28.63% of all downtime and has the lowest availability (90.48%). This simulated result suggests prioritizing investigation of the Pune plant, especially its CNC line, then comparing shift-level patterns. No actual operational causes or savings have been established.

## Files

- [shift_data.csv](shift_data.csv): 1,440 row dataset with date, plant, line, shift, planned minutes, downtime minutes, units and defects.
- [measures.dax](measures.dax): reusable Power BI DAX measures.
- [dashboard.html](dashboard.html): self-contained interactive dashboard with plant, line and shift filtering, KPI cards, daily trend and comparisons.

## Explore the dashboard

Download the repository (Code > Download ZIP), extract the files, and double-click dashboard.html. No installation or internet connection is needed. All dashboard observations match the CSV. Select a plant, production line or shift; compare the updated KPIs and click Reset filters to return to the overall report.

## Power BI implementation

1. In Power BI Desktop, import shift_data.csv using Text/CSV and name the table Shifts.
2. In Power Query set date to Date, plant/line/shift to Text and the four numerical columns to Whole Number. Check unique date/plant/line/shift combinations, missing values, nonnegative inputs, downtime <= planned time, and defects <= units.
3. Create the measures from measures.dax individually. Format Availability and Defect Rate as percentages, and Downtime Hours as decimal with two places.
4. Create cards for Shift Records, Downtime Hours, Availability, Units Produced and Defect Rate. Add plant, line and shift slicers, a daily availability line chart, downtime bars by plant and production line, and defect-rate bars by line.
5. Compare the unfiltered report to the KPI table above and compare representative filtered views to the browser prototype. Save a native PBIX only after validating the visuals and measures in Power BI Desktop.

### KPI definitions

Availability is (planned minutes - downtime minutes) / planned minutes. Defect rate is defective units / units produced. Ratios are weighted by aggregating the numerators and denominators; do not average row percentages. This is not full overall equipment effectiveness (OEE), because performance rate and ideal cycle time are not specified.

## Skills practiced

Power Query data-type preparation; DAX measures (SUM, DIVIDE, COUNTROWS); data-quality validation; slicers and KPI cards; manufacturing downtime analysis; dashboard design; executive business reporting.

Personal validation in Power BI Desktop remains in progress. No third-party report was copied.
