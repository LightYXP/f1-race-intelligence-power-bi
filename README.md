# F1 Race Intelligence | Power BI

**An interactive three-page Formula 1 analytics project built in Power BI Desktop.**  
Race performance • Pit-stop strategy • Season and competitor benchmarking

> **Publication note:** The source code and documentation are published here. The original editable Power BI report (`.pbix`), images and data-model screenshots require binary upload and may not yet be in this repository. Do not mistake the documentation for an uploaded working report.

## Project overview

This portfolio project transforms a historical Formula 1 dataset into an analyst-style report with a custom dark motorsport theme. The report combines race/driver/constructor data with lap-time, pit-stop, qualifying, standings and outcome records.

| Page | Main analyses |
|---|---|
| **1 — Race Performance Analysis** | Race position progression; lap-by-lap pace; pit-stop lap versus duration; driver performance matrix |
| **2 — Strategy & Pit Stop Review** | Stop event log; positions around stops; first-stop pre/post median pace; focused lap-time window |
| **3 — Season & Competitor Benchmarking** | Qualifying versus race finish scatter; cumulative championship standings; season driver comparisons; race-outcome status |

## Implementation

- **Power BI Desktop:** report authoring, visuals, slicers, tooltips and custom navigation buttons.
- **Power Query:** folder-based import of 15 CSVs, header/type checks and composite `RaceDriverKey` columns.
- **Data modeling:** race, circuit, driver, team and status dimensions; a deduplicated `RaceEntry` bridge; one-to-many and active/inactive relationships.
- **DAX:** recorded lap metrics, stop duration, adjacent-lap positions, median windows, season points, qualifying/finish comparisons and dashboard KPIs.
- **Interaction design:** Year, Grand Prix, Driver and Team filters, dependent driver choices, page-navigation icons, contextual tooltips.
- **Visual identity:** dark UI with red/teal comparison colors, chart icons, illustrated car header, and styled matrices.

## Key findings and validation example — Bahrain 2025

For **2025 Bahrain Grand Prix**, the data shows these recorded pit stops for Piastri and Russell:

| Driver | Stop | Lap | Recorded stop duration | Position before / after |
|---|---:|---:|---:|---|
| Russell | 1 | 13 | 24.044 s | 2 → 6 |
| Piastri | 1 | 14 | 24.498 s | 1 → 3 |
| Russell | 2 | 32 | 24.100 s | 2 → 2 |
| Piastri | 2 | 32 | 24.900 s | 1 → 1 |

Three-lap recorded medians around the **first stop** fell by approximately **1.03 seconds** for both drivers in the chosen windows. This does **not** prove a tyre-related gain: fuel, traffic and track conditions also change. The post-second-stop windows coincide with unusually slow neutralized laps and should not be interpreted as representative clean racing pace.

## Data source

[Formula 1 World Championship (1950–2026) — Kaggle](https://www.kaggle.com/datasets/samuelpombourcq/formula-1-world-championship-1950-2026), in a **downloaded historical snapshot**, not a live feed.

- 15 source CSV tables, including races, drivers, constructors, qualifying, results, standings, lap times, pit stops and statuses.
- The supplied snapshot's latest stored race date was **8 November 2026**. The 2026 view in the screenshots is therefore not guaranteed to represent final 2026 standings.
- Source CSVs are **not redistributed** in this public repository pending license verification.

## Repository contents

- [Methodology and limitations](docs/methodology.md)
- [Features and technical work](docs/feature-inventory.md)
- [Data model and DAX guide](docs/model-and-dax.md)
- [Reproduction guide](docs/reproduce.md)
- [Source validation](docs/validation.md)
- [DAX reference definitions](model/)
- [Power BI theme](theme/F1_Race_Intelligence_Theme.json)
- [Editable report upload status](powerbi/README.md)

## Important analytical limitations

1. **Recorded lap times** may include pit-in/out laps, Safety Car periods, traffic and changing fuel loads; they are not automatically clean green-flag pace.
2. **Pit-stop duration** does not necessarily equal stationary tyre-change time or counterfactual time lost versus staying on track.
3. **Position before minus position after** describes a neighboring-lap observation, not a causal pit-strategy effect.
4. **Championship points in standings tables are cumulative:** use the value at a round rather than summing past round totals.
5. A driver marked **Lapped** is not necessarily a reliability failure.
6. Full-season driver results must not be presented as constructor-only results when a driver changed teams.
7. The Bahrain pit-stop window is a focused demonstration, not yet a dynamic selection for every race.
8. The Page 3 matrix screenshot has a hardcoded **2025** title while the displayed season is **2026**; this is a known label to correct in the report file.

## Attribution

Personal educational/portfolio project. Unofficial; not affiliated with Formula One, the FIA or any racing team. All original marks remain with their respective owners. Source dataset is attributed to its linked publisher.

GitHub: [LightYXP](https://github.com/LightYXP)
