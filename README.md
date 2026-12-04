# US Accidents Analytics (Power BI)

Graduation project: data cleaning, star-schema modeling and an interactive
Power BI dashboard built on the US Accidents dataset (Kaggle, ~7.7M records,
Feb 2016 - Mar 2023).

- Repository: [ADD GITHUB LINK]
- Deployed report: [ADD POWER BI SERVICE LINK]
- Team: [ADD NAMES] - Supervisor: [ADD NAME]

## Model overview

One fact table (`Fact_Accidents`, one row per accident) and five dimensions:
`Dim_Date`, `Dim_Time`, `Dim_Location`, `Dim_Weather`, `Dim_Road`.
All relationships are one-to-many, single direction (dimension to fact).

## System requirements

| Item | Requirement |
|---|---|
| OS | Windows 10 / 11, 64-bit (Power BI Desktop is Windows only) |
| Software | Power BI Desktop (current version); Git (optional) |
| Memory | 8 GB minimum (use RowLimit), 16 GB recommended for the full data |
| Disk | Several GB free (the raw CSV is large) |
| Network | Needed to download the dataset and to use Power BI Service |
| Accounts | Free Power BI account to publish; license needed to share |

## Installation steps

1. Install Power BI Desktop (Microsoft Store or the Microsoft download page).
2. Clone the repository: `git clone [ADD GITHUB LINK]`
3. Download the dataset from Kaggle ("US Accidents (2016 - 2023)") and
   place `US_Accidents_March23.csv` in the `data/` folder.
4. Open `report/US_Accidents.pbit` (template) in Power BI Desktop.
5. When asked, enter the parameters (see Configuration) and click Load.
6. Wait for the refresh to finish, then run the checks in `tests/test_cases.md`.

## Configuration

| Parameter | Meaning | Example |
|---|---|---|
| `FilePath` | Full path of the dataset file | `C:\...\data\US_Accidents_March23.csv` |
| `RowLimit` | Rows to load while developing; leave empty for all rows | `100000` |

Other settings: turn off Auto date/time (Options > Data Load) and set the
privacy level to Ignore if Power Query shows a formula firewall message.

## Execution guide

Local: open the `.pbit` or `.pbix`, refresh (Home > Refresh), use the three
pages (Overview, Time & Weather, Location & Road) and the filter panel.
Deployed: open the report link above in a browser or the Power BI mobile app.

## Repository structure

    README.md
    data/            (empty - raw data is not committed)
    src/powerquery/  (M queries and functions)
    src/dax/         (measures.dax)
    src/checks/      (validation queries)
    report/          (.pbit template, .pbip project if used)
    docs/            (design document, screenshots)
    tests/           (test_cases.md)

## API documentation

The project has no custom API. Optional refresh automation uses the Power BI
REST API (`POST .../datasets/{datasetId}/refreshes`). See docs/ for details.

## Executable files and deployment

| Artifact | Type | Location |
|---|---|---|
| US_Accidents.pbix | Power BI report (packaged application) | [ADD LINK] |
| US_Accidents.pbit | Template without data | report/ |
| Published report | Web report | [ADD POWER BI SERVICE LINK] |

## Credits

Dataset: Moosavi, S., Samavatian, M. H., Parthasarathy, S., Ramnath, R.
"A Countrywide Traffic Accident Dataset" (2019). Check the license on the
Kaggle dataset page before redistributing any data.
