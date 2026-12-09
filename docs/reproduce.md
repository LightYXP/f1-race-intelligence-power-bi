# Reproduction guide

The original editable report is a separate PBIX file. The repository docs explain how to rebuild the main model and visuals if the PBIX is unavailable.

1. Download the historical snapshot of [Formula 1 World Championship (1950–2026)](https://www.kaggle.com/datasets/samuelpombourcq/formula-1-world-championship-1950-2026).
2. Open Power BI Desktop → **Get Data → Folder**; import named CSV tables, promote headers and check data types. Avoid allowing auto-detected relationships to override planned modeling.
3. In Power Query, add `RaceDriverKey = Text.From([raceId]) & "|" & Text.From([driverId])` to `Results`, `Qualifying`, `Lap_times`, `Pit_stops`.
4. Create `RaceEntry` from the DAX reference in `model/`; check `COUNTROWS(RaceEntry) - DISTINCTCOUNT(RaceEntry[RaceDriverKey]) = 0`.
5. Reproduce relationships described in `docs/model-and-dax.md`, using single-direction filter paths wherever practical. Confirm year/race/driver selections propagate.
6. Create each listed calculated column and measure independently in Power BI; `.dax` files are reference definitions, not a deployable model script.
7. Import the dark theme JSON via **View → Themes → Browse**.
8. Create three pages: Race Performance Analysis; Strategy & Pit Stop Review; Season & Competitor Benchmarking.
9. Configure icons and buttons, page-navigation actions, Year/Race/Driver/Team slicers, legend colors and tooltip behavior.
10. Validate with **2025 Bahrain GP**, Piastri/Russell, against `evidence/bahrain-2025-stops.csv`. Do not interpret Safety Car laps as normal pace.
11. On Page 3, clear race-specific filters to analyze the full season; test team–driver slicer interactions and driver transfers.
12. Save a PBIX file and validate that the data source path can be refreshed on another machine.

## Known improvements
The Page 2 example's stop window is specific to Bahrain. Page 3's screenshot has a hardcoded 2025 matrix title even when the 2026 season is selected. A dynamic title should replace it in Power BI Desktop.
