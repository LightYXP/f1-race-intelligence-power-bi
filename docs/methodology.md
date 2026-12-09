# Analysis methodology and definitions

## Scope
Historical Formula 1 race, qualifying, lap-time, pit stop, standings and constructor records are analyzed in Microsoft Power BI. The downloaded CSV snapshot is **not** a live F1 data feed.

## Grain
- **Results:** one driver result per race.
- **Qualifying:** one qualifying record per driver/race where available.
- **Lap_times:** one observation per race/driver/lap.
- **Pit_stops:** one observation per race/driver/stop.
- **Driver_standings:** cumulative points by driver and championship round.
- **RaceEntry:** distinct race-driver key bridging detailed event tables.

## Metrics
- **Lap Time (sec):** `Lap_times[milliseconds] / 1000` with filter-aware aggregation. Invalid or missing values should be excluded.
- **Fastest Recorded Lap:** minimum positive observed lap time; includes context-specific effects.
- **Median Recorded Lap:** median positive recorded lap; not green-flag-adjusted.
- **Pit Stop Duration:** `Pit_stops[milliseconds] / 1000`, a recorded duration rather than guaranteed stationary tyre-change time.
- **Before/After Stop Position:** recorded `Lap_times[position]` at the stop lap minus one/plus one.
- **Position Change Around Stop:** before minus after; negative represents positions lost in the selected neighboring-lap window.
- **Pre-Stop Pace:** three-lap median across stop laps −3 through −1.
- **Post-Stop Pace:** three-lap median across stop laps +2 through +4.
- **Pace Change After Stop:** post-stop minus pre-stop; negative represents shorter recorded lap times.
- **Championship Progression:** cumulative driver standing points at each round, not a sum of standings snapshots.
- **Race Wins/Podiums:** race-result positions of 1 and 1–3 respectively, not necessarily sprint wins.
- **Race Outcome Status:** Finished, Lapped, Retired and other source statuses are distinct; Lapped is not automatically a mechanical failure.

## Important qualifications
Recorded laps include pit transitions, traffic, fuel changes and possible Safety Car/neutralized periods; do not call the numbers clean-air green-flag race pace. The second-stop post windows of 2025 Bahrain are particularly affected. Adjacent-lap position changes cannot establish a causal undercut/overcut advantage. Some years lack detailed lap/pit observations. Team transfers mean a driver full-season tally can include more than one constructor. A Grand Prix-level chart should not be mistaken for a season-wide chart if a hidden Race slicer remains active.

The supplied 2026 screenshot shows a partial historical snapshot (last stored race: 8 Nov 2026), not final/live data.
