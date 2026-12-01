# Eaton and Palisades fire vehicle locations

This repository contains the GPS locations of Los Angeles County Fire Department vehicles during the first three days of the January 2025 Eaton and Palisades fires, extracted from records obtained by the Los Angeles Times through a public records act request.

The data were collected by the department's automatic vehicle locator (AVL) system. According to the county, each vehicle carries a Cradlepoint device that transmits its location over cellular networks, with FirstNet as the primary network and Verizon as the backup. The location is updated every 15 seconds whether or not the vehicle is moving. When a vehicle is turned off, the device stops transmitting after a while to save the vehicle's battery, and its location stays the same until it moves again.

The department limited the records to vehicles inside a rectangular "geofence" drawn around each fire. The county provided maps of both boundaries, which are in [documents](documents/).

The county provided the data as a single PDF of roughly 55,000 pages. This repository contains the tables extracted from that PDF so others can use the data without repeating the same extraction. The original file is too large to store in GitHub.

The Times used this data to identify where county fire vehicles stopped during the Eaton fire. Read the investigation: [As west Altadena burned, county fire trucks stayed elsewhere](https://www.latimes.com/california/story/2025-07-23/as-west-altadena-burned-county-fire-trucks-stayed-elsewhere)

## What's in the data

| Fire | Table | Time window (local time) | GPS pings | Units |
| --- | --- | --- | ---: | ---: |
| Eaton | 1 | Jan. 7, 5 p.m. to Jan. 8, 5 p.m. | 597,356 | 197 |
| Eaton | 2 | Jan. 8, 5 p.m. to Jan. 9, 5 p.m. | 522,856 | 160 |
| Eaton | 3 | Jan. 9, 5 p.m. to Jan. 10, 5 p.m. | 298,600 | 113 |
| Palisades | 1 | Jan. 7, 10 a.m. to Jan. 8, 10 a.m. | 550,243 | 149 |
| Palisades | 2 | Jan. 8, 10 a.m. to Jan. 9, 10 a.m. | 481,623 | 151 |
| Palisades | 3 | Jan. 9, 10 a.m. to Jan. 10, 10 a.m. | 463,174 | 177 |

That totals to about 2.9 million GPS pings. The Eaton fire broke out around 6:20 p.m. on Jan. 7 and the Palisades fire around 10:30 a.m. the same day.

### What's not in the data

- Vehicles from the roughly 20 other agencies that responded to the Eaton fire, such as the U.S. Forest Service and the Pasadena Fire Department.
- County vehicles that didn't have a vehicle locator system or whose system wasn't working.
- Some positions may be missing because of disruptions in cell service, according to county officials.

The records also include some test units, such as `ISD_Test`.

## Files

```
eaton/
  table1/  eaton-table-1_pages_00003_to_01002.csv ...
  table2/
  table3/
palisades/
  palisades-table-1_pages_27078_to_28077.csv ...
```

Each table in the PDF covers one 24-hour period for one fire (see the table above). Because the PDF was so large, tables had to be extracted in chunks of up to 1,000 pages. Each CSV is one chunk. The page numbers in a filename are the chunk's position in the PDF, counted from zero.

**Only the first file in each table has a header row.** To combine them, read the first file normally and pass the column names to the rest. For example, in Python:

```python
import glob
import pandas as pd

COLUMNS = [
    "Division", "Battalion", "Unit ID", "Call Sign", "GST ID", "Local Time",
    "Status Info", "Longitude", "Latitude", "Course", "Speed", "City", "State",
    "Street Info",
]

def read_fire(fire):
    frames = []
    for table in ["table1", "table2", "table3"]:
        pattern = f"{fire}/**/{fire}-table-{table[-1]}_*.csv"
        for i, path in enumerate(sorted(glob.glob(pattern, recursive=True))):
            df = pd.read_csv(path, header=0 if i == 0 else None, names=COLUMNS)
            frames.append(df)
    df = pd.concat(frames, ignore_index=True)
    df["Local Time"] = pd.to_datetime(
        df["Local Time"], format="%m/%d/%Y %H:%M:%S", errors="coerce"
    )
    # Drop rows without a valid timestamp: blank rows, page stamps and cover-page text
    df = df.dropna(subset=["Local Time"])
    return df

eaton = read_fire("eaton")
```

## Data dictionary

Each row is one GPS ping from one vehicle.

| Column | Description |
| --- | --- |
| `Division` | Division or group, as listed in the records, such as `DIVISION 3`, `Air & Wildland`, `Reserve`, `LifeGuard` or `EMS`. |
| `Battalion` | Battalion, as listed in the records, such as `BN 04`. |
| `Unit ID` | Unit identifier. See [Unit types](#unit-types) for the department's definitions of the leading letters. |
| `Call Sign` | Call sign. Usually the same as `Unit ID`, but not always. |
| `GST ID` | Numeric ID. Not defined in the records. |
| `Local Time` | Date and time of the ping, formatted `M/D/YYYY H:MM:SS`. |
| `Status Info` | Always `GPS`. |
| `Longitude` | Longitude in decimal degrees. |
| `Latitude` | Latitude in decimal degrees. |
| `Course` | Ranges from 0 to 359. Not specifically defined in the records. |
| `Speed` | Units not stated in the records. |
| `City` | City as listed in the records, such as `PASADENA`, `MALIBU`, `LOS ANGELES` or `LOS ANGELES County`. |
| `State` | State, as listed in the records. |
| `Street Info` | Street location as listed in the records, or `Off Street`. |

### Unit types

The fire department provided these definitions for the letters at the start of a `Unit ID` in response to questions from The Times. Match on the full leading letters: `SU11` is a superintendent, not a utility truck, and `IMT3` is an incident management team, not a truck.

| Prefix | Vehicle |
| --- | --- |
| `E` | Engine company. The department didn't define `E` on its own, but it describes a fire patrol as "a small version of an Engine Company (e.g. E-11)." |
| `Q` | Quint: a 100-foot aerial ladder plus a fire pump, hose and water, staffed with 4 or 5 people. |
| `T` | Truck: like a quint but without a pump, hose or water. Carries ladders and forcible-entry equipment, staffed with 4 or 5 people. |
| `P` | Fire patrol: a smaller version of an engine company with a pump, hose and water, staffed with 2 to 4 people. |
| `LF` | Light force: a truck and an engine company that work together. |
| `S` | Paramedic squad: two firefighter-paramedics with some forcible-entry equipment but no firefighting equipment. |
| `AC` | Assistant fire chief vehicle (Chevy Tahoe). One person, no firefighting equipment. |
| `BC` | Battalion chief vehicle (Chevy Suburban). One person, no firefighting equipment. |
| `SO` | Safety officer (Chevy Tahoe), operated by a fire captain. No firefighting equipment. |
| `SU` | Superintendent truck, operated by a fire captain who supervises a wildland hand crew. No firefighting equipment. |
| `CC` | Camp crew vehicle, carrying up to 14 wildland hand-crew members with tools such as chain saws and shovels. |
| `CN` | Construction operator for heavy equipment, such as bulldozers that cut line along a wildland fire perimeter. |
| `U` | Utility stake-side truck. One person delivering supplies and breathing-air bottles. No firefighting equipment. |
| `R` | Field mechanic's repair truck. One mechanic, no firefighting equipment. |
| `HHR` | Health hazardous materials inspector. One person, not a firefighter. |
| `IMT` | Incident management team. |
| `JHAT` | Joint hazard assessment team. One person, no firefighting equipment. |
| `F` | Generic four-digit number assigned to every department vehicle, such as `F0547`. |
| `LOANER` | Loaner vehicle; the department was unsure who it was assigned to. |

The records also include prefixes that the department didn't define: `AP`, `AREA`, `GIS`, `HMT`, `HSU`, `HT`, `INFO`, `MED` and `WT`.

### Documents

The department provided these files along with its answers to The Times' questions. They're in the [documents](documents/) folder.

| File | Description |
| --- | --- |
| `Eaton-Fire-Boundaries.png` | Map of the geofence used for the Eaton fire records. |
| `Palisades-Fire-Boundaries.png` | Map of the geofence used for the Palisades fire records. |
| `LACoFD Fleet Info sheets.pdf` | Specification sheets for department apparatus, including engines, patrols, quints, squads, water tenders and dozers. |
| `Appendix.pdf` | Diagrams of how department vehicles are marked and identified, by vehicle type. |

## How the data were extracted

The tables were pulled from the PDF with [pdfplumber](https://github.com/jsvine/pdfplumber). The column boundaries were set by hand for each table, and the extraction ran in batches of up to 1,000 pages. The output is released as extracted. Rows have not been cleaned, de-duplicated or filtered.

## Known issues

- **Blank rows.** About 67,000 rows, or about 2%, are completely empty. They're a byproduct of the extraction and can be dropped.
- **Page stamps.** About 44,000 rows are empty except for `Street Info`, which holds `C`, `COLA - 004` or `COLA - 005`. This is text from the stamp on each page of the PDF, not a location.
- **Cover pages.** Two files contain a few rows of scrambled text from cover pages in the PDF: `eaton/table1/eaton-table-1_pages_11488_to_11490.csv` and `eaton/table2/eaton-table-2_pages_21491_to_21546.csv`.
- **Duplicate pings.** Some rows repeat the same unit, time and location.
- **Garbled values.** A handful of cells contain stray text from the extraction, for example the `Unit ID` values `nance CN 41`, `ns HMCX` and `nt CN 106`, which should read `CN 41`, `HMCX` and `CN 106`. About 2,000 rows have a `City` of just `County` and an empty `State`.
- **Test units.** Some rows are for test units, such as `ISD_Test`.

## Credit and license

If you use this data, please credit the Los Angeles Times.

Released under the MIT License. See [LICENSE](LICENSE).