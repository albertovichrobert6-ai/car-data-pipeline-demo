# Car Data Pipeline Demo

Client-ready demo repository showing the output of a multi-market car data pipeline test run completed on April 4, 2026.

This package is artifact-first: it is meant to help a client review the data deliverables, source-level breakdowns, and downloaded vehicle photos from the run, rather than the implementation code of the pipeline itself.

<p align="center">
  <img src="LATEST/photos/China/CarID_che168_57963352/CarID_che168_57963352_001.webp" width="32%" alt="China vehicle preview" />
  <img src="LATEST/photos/Germany/CarID_mobilede_432574494/CarID_mobilede_432574494_002.jpg" width="32%" alt="Germany vehicle preview" />
  <img src="LATEST/photos/Japan/CarID_carsensor_AU6462565863/CarID_carsensor_AU6462565863_001.jpg" width="32%" alt="Japan vehicle preview" />
</p>

## Snapshot

| Item | Value |
| --- | --- |
| Repository purpose | Demo of pipeline results for client review |
| Test run ID | `run_test_20260404_115707` |
| Snapshot date | April 4, 2026 |
| Final normalized records | 18 vehicles |
| Normalized schema | 24 columns |
| Source workbooks | 4 country files |
| Downloaded photos | 401 files across 18 mapped folders |
| Main review file | [`LATEST/final_all_sources.xlsx`](LATEST/final_all_sources.xlsx) |

## Market Coverage

| Market | Records | Photos | Source | Notes |
| --- | ---: | ---: | --- | --- |
| China | 1 | 24 | `che168` | Photos and source workbook included |
| Germany | 9 | 194 | `mobilede` | Largest photo set in this run |
| Japan | 8 | 183 | `carsensor` | Photos and source workbook included |
| Korea | 0 | 0 | Source workbook only | File retained for completeness in this snapshot |

## What This Demonstrates

- Multi-source automotive listing extraction across four market feeds.
- Schema normalization into one consolidated workbook with a shared 24-column layout.
- Currency-enriched pricing fields in `KRW`, `CNY`, `EUR`, and `RUB`, alongside the original source currency.
- Direct row-to-photo mapping through the `PhotoFolderName` field.
- Archived run output preserved for traceability and QA comparison.

## Files For Client Review

- [`LATEST/final_all_sources.xlsx`](LATEST/final_all_sources.xlsx): primary deliverable with the unified dataset.
- [`LATEST/sources/China/rows.xlsx`](LATEST/sources/China/rows.xlsx): source-level output for China.
- [`LATEST/sources/Germany/rows.xlsx`](LATEST/sources/Germany/rows.xlsx): source-level output for Germany.
- [`LATEST/sources/Japan/rows.xlsx`](LATEST/sources/Japan/rows.xlsx): source-level output for Japan.
- [`LATEST/sources/Korea/rows.xlsx`](LATEST/sources/Korea/rows.xlsx): source-level output for Korea, included even though this run returned zero rows.
- [`LATEST/photos/`](LATEST/photos): downloaded image assets grouped by market and vehicle folder.
- [`archive/run_test_20260404_115707/`](archive/run_test_20260404_115707): frozen archive copy of the same run for reference.

## Data Model Highlights

The consolidated workbook includes normalized fields such as:

- `Source`, `GlobalCarID`, `CarID`
- `Brand`, `Model`, `Body`, `EnergyType`
- `Year`, `Mileage (km)`, `Engine`, `Gearbox`, `Drive`
- `BodyColor`, `Location`
- `Price (KRW)`, `Price (CNY)`, `Price (EUR)`, `Price (RUB)`, `Currency`
- `Link`, `PhotoFolderName`
- `Displacement_L`, `RegistrationDate`, `ReleaseDate`

This makes it easy to review both the market-specific raw capture and the cross-market normalized output in one place.

## Review Workflow

1. Open [`LATEST/final_all_sources.xlsx`](LATEST/final_all_sources.xlsx) to review the unified results.
2. Use the `Source`, `Link`, and `PhotoFolderName` columns to trace each row back to its origin and image set.
3. Open the country-specific workbooks under [`LATEST/sources/`](LATEST/sources/) for source QA.
4. Open the corresponding folders under [`LATEST/photos/`](LATEST/photos/) to verify image collection quality.
5. Use [`archive/run_test_20260404_115707/`](archive/run_test_20260404_115707/) as the immutable run snapshot.

## Repository Layout

```text
.
|-- LATEST/
|   |-- final_all_sources.xlsx
|   |-- sources/
|   |   |-- China/rows.xlsx
|   |   |-- Germany/rows.xlsx
|   |   |-- Japan/rows.xlsx
|   |   `-- Korea/rows.xlsx
|   `-- photos/
|       |-- China/
|       |-- Germany/
|       `-- Japan/
|-- archive/
|   `-- run_test_20260404_115707/
|       |-- final_all_sources.xlsx
|       `-- sources/
|-- LICENSE
`-- README.md
```
