# Detailed technical feature inventory

This project involves more than chart construction. Below is a record of the completed data and Power BI workflows and a separate list of ideas not yet implemented.

## Data ingestion and preparation
- Imported 15 historical Formula 1 CSV files using **Power BI Get Data → Folder**, creating separate named Power Query queries from the file list.
- Promoted headers and checked ID, date, time and numeric field types; dealt with incorrect default summarization.
- Added **RaceDriverKey** = `raceId | driverId` (with a literal pipe separator) to several fact tables.
- Diagnosed extended relationship autodetection and used Model view to maintain relationships intentionally.

## Modeling and filter direction
- Built a **RaceEntry** bridge, distinct by race and driver; checked a zero duplicate-key count for the test data.
- Related race entries with race, driver, constructor, qualifying, pit-stop and lap-time data using one-to-many relationships.
- Distinguished active relationships from dotted/inactive ones, and corrected problematic relationship cardinality and bidirectional filtering.
- Checked that 2025 Bahrain selections propagated to the relevant lap, qualifying, result and stop tables.
- Designed a **Team → Drivers** dependent slicer using a visual-level availability measure rather than setting every relationship to bidirectional. Its behavior should be verified per page.

## DAX and troubleshooting
- Converted lap milliseconds and pit-stop milliseconds into seconds.
- Created fastest/median recorded lap measures, lap/pit/qualifying/result counts and grid-to-finish change.
- Looked up positions in laps immediately before and after stops and computed neighboring-lap position change.
- Computed median recorded laps from three laps before a stop and three after the stop window.
- Fixed a **Variant data type** calculated-column error by converting values to DOUBLE inside MEDIANX.
- Built a disconnected two-row "Stop Phase" table and SWITCH measure for pre/post slope comparison.
- Diagnosed scatter-chart aggregation and corrected per-stop visual grain and lap aggregation.
- Created qualifying vs classified race finish comparisons, championship progression, GP wins, podium counts and average qualifying position.

## Report and visual design
- **Page 1:** race position progression, lap-by-lap pace, pit-stop scatter, driver comparison matrix.
- **Page 2:** event-level stop log, position change, first-stop pre/post slope chart, focused lap window.
- **Page 3:** qualifying versus race finish, cumulative championship progress, driver/team season comparison, outcome status.
- Custom dark theme, red/teal series, muted panel borders, PNG icons, illustrated open-wheel car, matrix row formatting, custom page navigation.
- Year, race, driver and team selection, contextual tooltips, plot-axis inversion for racing positions, and controlled default summarization.

## Validation and analytical interpretation
- Validated the 2025 Bahrain first- and second-stop records using source data.
- Identified Safety Car-affected second-stop pace windows and kept the first-stop comparison as the demonstration.
- Distinguished **lapped** from **retired** status; lapped drivers are not automatically DNFs.
- Avoided treating surrounding position or lap changes as proof of pit-strategy causality.
- Recognized the data snapshot is historical and the 2026 displayed season is not live.

## Not yet claimed as complete
- Live Formula 1 telemetry ingestion or an interactive browser-hosted dashboard.
- Tyre-adjusted green-flag racing pace metrics.
- Dynamic stop-centered lap windows for any selected stop.
- Constructor-only points across transfers and fully tested dependent slicer interactions.
- Correction of the hardcoded 2025 title shown on Page 3 while year 2026 is selected.
