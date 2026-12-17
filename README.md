# OVERCLOCK map data

This repository holds the map data that the OVERCLOCK Field Computer uses: the speed limits and the fuel station lists. There is one file of each kind for each US state and for DC.

Download page: https://overclockdash.com/map-data.html

## Credit and license

Map data (c) OpenStreetMap contributors.

Available under the Open Database License (ODbL 1.0): https://opendatacommons.org/licenses/odbl/1-0/

OpenStreetMap explains the credit and the license at https://www.openstreetmap.org/copyright

We make these files from OpenStreetMap data, so the same license applies to them. You can use them and share them under that license. See [LICENSE.md](LICENSE.md).

## The files

The files are on the [release page](https://github.com/oonert/overclock-map-data/releases/latest), not in the repository itself. Each release holds the files of one build.

| File | What it is |
|---|---|
| `USA_XX.bin` | The speed limits for one state. `XX` is the state code, for example `USA_WA.bin`. |
| `USA_XX.csv` | The fuel station list for one state. |

The build date of a file is the date of the OpenStreetMap data in it. Each file has its build date and the credit in its header.

## Formats

- Speed limits: [FORMAT_SPEED.md](FORMAT_SPEED.md)
- Fuel station lists: [FORMAT_FUEL.md](FORMAT_FUEL.md)

## Safety

The speed limit sign is for information only. The limits come from public map data and can be wrong, out of date or missing. OVERCLOCK does not know school zones, work zones or temporary limits. Always obey the posted signs.
