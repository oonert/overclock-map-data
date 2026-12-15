# Speed limits file format (OCSL version 1)

Each `USA_XX.bin` file holds the speed limits for one state.

## Which roads

- OpenStreetMap `highway=motorway`, `trunk` and `primary`. No `*_link` ramps.
- The road must carry a route number that matches
  `^(I|US|SR|[A-Z]{2})[ -]?\d+[A-Z]?$` (I 5, US 97, SR 14, OR 217).
  County routes (CR, CO) are left out.
- A segment with no `maxspeed` is kept only if it has a route number.
- A bare number in `maxspeed` on a US road is mph.
- OpenStreetMap `highway=secondary` is also kept, with or without a route
  number. An unnumbered road has an empty route name.

## Which state a segment goes in

OVERCLOCK's state map decides, so the file the clock opens always
matches the state the clock thinks it is in. Each segment is sampled every
100 m, and at offsets of +/-0.003 deg latitude and +/-0.004 deg longitude
from each sample. A segment goes into every state that any sample lands in,
so a road on a border is in both files.

## Layout (little-endian)

Header, 128 bytes:

| Offset | Type | Field |
|---|---|---|
| 0 | char[4] | "OCSL" |
| 4 | u16 | version, 1 |
| 6 | u16 | header size, 128 |
| 8 | i32 | south edge, 1e-5 deg |
| 12 | i32 | west edge, 1e-5 deg |
| 16 | u16 | tile size, 1e-5 deg (5000 = 0.05 deg) |
| 18 | u16 | rows |
| 20 | u16 | cols |
| 22 | u16 | route name count |
| 24 | u32 | index offset (128) |
| 28 | u32 | route names offset |
| 32 | u32 | records offset |
| 36 | u32 | record count |
| 40 | char[12] | date built |
| 52 | char[76] | credit text |

Index: rows x cols entries, 6 bytes each: u32 offset (from the records
offset), u16 record count. Row 0 is the south row.

Route names: 8 bytes each, NUL padded ("I 5", "US 97").

Record, 24 bytes:

| Offset | Type | Field |
|---|---|---|
| 0 | i32 x 4 | lat0, lon0, lat1, lon1 (1e-5 deg) |
| 16 | u8 | limit in the drawn direction (mph, 0 = none) |
| 17 | u8 | limit the other way (mph, 0 = none) |
| 18 | u8 | flags: bit 0 one-way, bits 1-2 road class (0 motorway, 1 trunk, 2 primary, 3 secondary). The clock reads bit 0 only |
| 19 | u8 | spare |
| 20 | u16 | route name index |
| 22 | u16 | spare |

A segment is written into every tile it passes within 0.0004 deg (about
40 m) of, so a point near a tile edge still finds it in its own tile.
