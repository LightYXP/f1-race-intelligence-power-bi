# Relational model and DAX guide

## Core tables
Dimensions include `Circuits`, `Races`, `Drivers`, `Constructors`, `Status`; facts include `Results`, `Qualifying`, `Lap_times`, `Pit_stops`, `Driver_standings`, and additional historical results tables.

`RaceEntry` provides a unique race-driver composite key for detailed lap/stop/qualifying facts.

### Relationship directions
- `Circuits[circuitId]` (1) → `Races[circuitId]` (*)
- `Races[raceId]`, `Drivers[driverId]`, `Constructors[constructorId]` (1) → `RaceEntry` (*)
- `RaceEntry[RaceDriverKey]` (1) → `Lap_times`, `Pit_stops`, `Qualifying` (*)
- `Races`, `Drivers`, `Constructors` → `Results` for result reporting.
- `Races` and `Drivers` → `Driver_standings` for season standings.
- `Status[statusId]` (1) → `Results[statusId]` (*)

Some redundant direct connections were made inactive (dotted lines) to avoid ambiguous filter paths. This summary is a project reference, not a full exported model definition; validate each active flag and direction in the editable PBIX.

## Related files
- [Power Query race-driver key](../model/PowerQuery_RaceDriverKey.m)
- [RaceEntry DAX](../model/RaceEntry.dax)
- [Calculated columns](../model/CalculatedColumns.dax)
- [Measures](../model/Measures.dax)
- [Stop Phase table](../model/StopPhase.dax)

## Dependent Team→Drivers slicer
An optional availability measure evaluates whether each driver has RaceEntry rows within selected team/year context and filters the Drivers slicer at the visual level. This avoids enabling bidirectional filtering throughout the data model; it must be tested in the report for correct season and team transfer behavior.

## Presentation model notes
The [model relationship screenshot](../screenshots/data-model-relationships.png) has been uploaded. Solid lines denote active relationships; dotted lines inactive relationships. Solid lines denote active relationships; dotted lines inactive relationships.
