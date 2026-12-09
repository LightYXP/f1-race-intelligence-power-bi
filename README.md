# F1 Race Intelligence
### Race Performance, Strategy & Season Benchmarking | Power BI Portfolio Project

An interactive **Microsoft Power BI Desktop** project examining historical Formula 1 race performance, pit-stop execution, championship progression and driver comparisons. It combines event-level race data with season-level reporting across **three dashboard pages and 12 core visuals**.

**Tools:** Power BI Desktop · Power Query · DAX · Relational Data Modeling · CSV

> **Data note:** This is an independent historical-data analytics project, not an official Formula 1 product or a live telemetry system. The local dataset snapshot was last verified through **8 November 2026**; its 2026 championship figures are not necessarily final.

## Dashboard preview

### 1. Race Performance Analysis
![Race Performance Analysis](screenshots/page-1-race-performance.png)

Investigate a selected Grand Prix through:
- Race position progression by lap
- Lap-by-lap recorded race pace
- Individual pit-stop timing events
- Driver comparison matrix: fastest and median recorded lap, grid-to-finish change and pit-stop records

### 2. Strategy & Pit Stop Review
![Strategy and Pit Stop Review](screenshots/page-2-strategy-pit-stops.png)

Explore:
- Pit-stop event log, including lap, duration and positions around each stop
- Position change between the recorded lap before and after a stop
- First-stop pre/post recorded pace using three-lap medians
- A focused lap-time window, initially configured for the 2025 Bahrain Grand Prix

The before/after metrics describe observations, **not causal evidence** of an undercut, overcut or tyre-performance advantage.

### 3. Season & Competitor Benchmarking
![Season and Competitor Benchmarking](screenshots/page-3-season-benchmarking.png)

Compare:
- Qualifying position versus classified race finish
- Cumulative championship points by round
- Driver season performance: points, wins, podiums and average qualifying position
- Recorded outcome status, including Finished, Lapped and Retired

The season comparison may use full-season driver records across team changes; it is not necessarily a constructor-only comparison.

## Data model

![Power BI relationship model](screenshots/data-model-relationships.png)

Historical race, driver, constructor, circuit, result, qualifying, lap-time, pit-stop and standings tables are connected through a relational model.

A **RaceEntry** bridge provides a unique composite race/driver key for detailed event records. The project checks for duplicate bridge keys and uses carefully managed relationship directions to reduce ambiguous filter paths.

Key implementation details include:
- Power Query type handling and a race-driver composite key
- DAX calculated columns and measures
- Event-level pit-stop analysis and median-lap calculations
- A disconnected Stop Phase table used for a pre/post comparison visual
- Page navigation, slicers and a consistent dark motorsport theme

See the [model and DAX guide](docs/model-and-dax.md) and the [technical feature inventory](docs/feature-inventory.md).

## Data source

[Formula 1 World Championship (1950–2026) — Kaggle dataset](https://www.kaggle.com/datasets/samuelpombourcq/formula-1-world-championship-1950-2026)

The project uses a downloaded snapshot of **15 historical CSV files**, including races, results, lap times, pit stops, qualifying, standings, drivers and constructors. Historical coverage differs by table; detailed lap and pit-stop observations are not available for every season.

Source CSV files are **not redistributed** in this repository. See [data details](data/README.md).

## Open the Power BI report

1. Download the [editable Power BI report](powerbi/F1_Race_Performance_Strategy.pbix).
2. Open the PBIX in **Microsoft Power BI Desktop**.
3. Explore the **Race**, **Strategy** and **Season** navigation pages and available filters.
4. If refreshing, download the historical CSVs from the dataset source and update the local Folder/data-source paths in Power Query as necessary.

The PBIX has been uploaded to GitHub; refreshing on a different computer and a full Power BI Desktop open/interaction test should be independently verified.

For a manual reconstruction path, see the [reproduction guide](docs/reproduce.md).

## Example validation: 2025 Bahrain GP

Selected pit-stop observations cross-checked against the source snapshot:

| Driver | Stop | Lap | Recorded duration | Position before → after |
|---|---:|---:|---:|---|
| George Russell | 1 | 13 | 24.044 s | 2 → 6 |
| Oscar Piastri | 1 | 14 | 24.498 s | 1 → 3 |
| George Russell | 2 | 32 | 24.100 s | 2 → 2 |
| Oscar Piastri | 2 | 32 | 24.900 s | 1 → 1 |

The first-stop comparison showed approximately 1.03 seconds lower three-lap recorded medians after the stops for both selected drivers. This **does not prove** a tyre-related performance improvement. Second-stop windows were influenced by unusually slow neutralized laps.

Read the [validation notes](docs/validation.md) and [metric definitions and caveats](docs/methodology.md).

## Repository structure

| Location | Contents |
|---|---|
| [powerbi/](powerbi/) | Editable PBIX and report notes |
| [screenshots/](screenshots/) | Three report pages and model diagram |
| [docs/](docs/) | Methodology, model, reproduction, validation and feature inventory |
| [model/](model/) | DAX and Power Query reference definitions |
| [theme/](theme/) | Power BI theme JSON |
| [evidence/](evidence/) | Bahrain validation records |
| [data/](data/) | Data-source notes |

## Known limitations and possible improvements

- This is a **historical snapshot**, not live race data; 2026 records may be incomplete.
- Recorded lap times can include pit transitions, traffic and neutralized periods; they are not tyre-adjusted or clean-air pace metrics.
- The focused pit-stop lap window is not yet dynamic for every race and selected stop.
- Team-to-driver slicer behavior and driver transfers require additional cross-page testing.
- The Page 3 matrix currently has a hardcoded **2025** title even when another season is selected; a dynamic title is planned.
- A complete PBIX opening, refresh and interaction test on another computer is still recommended.

## Documentation

- [Features implemented](docs/feature-inventory.md)
- [Methodology and definitions](docs/methodology.md)
- [Data model and DAX](docs/model-and-dax.md)
- [Reproduction guide](docs/reproduce.md)
- [Validation evidence](docs/validation.md)

---

*Independent portfolio project developed with Microsoft Power BI. Formula 1 names and related marks belong to their respective owners.*
