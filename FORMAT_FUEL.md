# Fuel station list format (version 1)

Each `USA_XX.csv` file lists the fuel stations in one state. It is a plain text file.

## Header

The file starts with comment lines. Each comment line starts with `#`.

```
# OVERCLOCK fuel stations v1
# region USA.WA, built 2026-11-28, 2649 stations, overlap 1 mi
# Data (c) OpenStreetMap contributors, ODbL. openstreetmap.org/copyright
```

- `region`: the state.
- `built`: the date of the OpenStreetMap data.
- `overlap 1 mi`: the list also holds stations up to 1 mile outside the state line.

## Rows

Each row after the header is one station:

```
latitude,longitude,NAME
45.57867,-122.33726,SHELL
```

- Latitude and longitude are in degrees.
- The name is the station brand or name, in capital letters.
