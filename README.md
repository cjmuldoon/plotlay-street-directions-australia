# Which way do Australia's cities face?

The streets within 1 km of eight Australian city centres, as a rose of street length by compass bearing, and how close each layout is to a grid. **Live version, with a map of every city's streets:** [getplotlay.com/showcase/street-directions-australia](https://www.getplotlay.com/showcase/street-directions-australia/)

![Roses of street directions for eight city centres](visuals/roses_16x9.png)

**Adelaide's centre is the closest to a perfect grid**: 94% of its street length runs north-south or east-west, the plan Colonel William Light drew in 1837, and its entropy is 0.16 on a scale from 0 (a perfect grid) to 1 (every direction alike). **Melbourne's Hoddle Grid is the next most ordered** (0.40), but turned: 78% of its length is on a grid set 20° west of north. **Canberra's centre spreads furthest round the compass** (0.89), the circles and radiating avenues of Walter Burley Griffin and Marion Mahony Griffin's plan, just ahead of Sydney's and Brisbane's.

Streets from OpenStreetMap, fetched 2026-11-14. Measured in [Plotlay](https://www.getplotlay.com) with its Street directions tool (Analysis, + Street directions, or the connector's `street_directions`).

[![Open in Plotlay](https://img.shields.io/badge/Open_in-Plotlay-1d4f91)](https://app.plotlay.io/?example=street-directions-australia&as=client)

## The method

Geoff Boeing's, from his OSMnx library and his 2019 paper, *Urban spatial order: street network orientation, configuration, and entropy* (Applied Network Science 4, 67, doi:10.1007/s41109-019-0189-1), which compared 100 cities this way:

- **Streets**: OpenStreetMap ways for vehicles (highway motorway to residential, living streets and their links, as OSMnx's drive network counts them; no service roads, footpaths or private roads).
- **The area**: a circle 1 km round each centre (Victoria Square, Bourke and Elizabeth streets, Town Hall, King George Square, Forrest Place, Franklin Square, Smith Street Mall, City Hill). The same size everywhere, so no city is measured over more suburbs than another; official areas named for a city centre range from under 3 km² to over 30 km².
- **Bearings**: each straight piece of a street gives a compass bearing, weighted by its length, and counts both ways (a street running north also runs south), in 36 bins of 10° centred on north.
- **Entropy**: the Shannon entropy H of the bins' shares. A perfect grid fills four bins (H = ln 4); streets running every way alike fill all 36 (H = ln 36). Normalised: (H − ln 4) / (ln 36 − ln 4). Boeing's orientation order is 1 minus its square.
- **On its grid**: the share of street length in the four bins of the city's own grid, its rotation found in 10° steps.

Plotlay weights by length and follows curved streets piece by piece; OSMnx by default counts each street between junctions once, from end to end. The ranking is the same idea, and the numbers sit close, with small differences.

## The answer

| City | Centre | Street km | Entropy (0 grid, 1 every way) | Orientation order | On its grid | On N, S, E, W |
|---|---|---:|---:|---:|---:|---:|
| Adelaide | Victoria Square | 60.5 | 0.16 | 0.97 | 94% (north) | 94% |
| Melbourne | Bourke and Elizabeth streets | 64.5 | 0.40 | 0.84 | 78% (20° west of north) | 2% |
| Darwin | Smith Street Mall | 27.0 | 0.64 | 0.58 | 57% (40° east of north) | 3% |
| Perth | Forrest Place | 55.7 | 0.65 | 0.58 | 42% (20° east of north) | 5% |
| Hobart | Franklin Square | 39.7 | 0.77 | 0.40 | 47% (40° east of north) | 7% |
| Brisbane | King George Square | 45.8 | 0.86 | 0.27 | 38% (40° west of north) | 4% |
| Sydney | Town Hall | 57.8 | 0.86 | 0.27 | 34% (10° east of north) | 16% |
| Canberra | City Hill | 41.0 | 0.89 | 0.21 | 29% (10° east of north) | 8% |

## Further out: within 5 km

| City | Entropy within 1 km | Within 5 km |
|---|---:|---:|
| Adelaide | 0.16 | 0.60 |
| Melbourne | 0.40 | 0.78 |
| Darwin | 0.64 | 0.93 |
| Perth | 0.65 | 0.89 |
| Hobart | 0.77 | 0.99 |
| Brisbane | 0.86 | 0.88 |
| Sydney | 0.86 | 0.96 |
| Canberra | 0.89 | 0.97 |

## Read it carefully

- **A 1 km circle is a choice.** A wider circle takes in suburbs on other grids; a narrower one only a few blocks. Hobart and Darwin have water inside their circles, so less street.
- **A grid turned 5° from the bins splits across two of them** and reads less ordered than one square to the bins. This is part of the method.
- **Divided roads count twice**: OpenStreetMap maps each carriageway as its own way.
- **OpenStreetMap is edited by volunteers** and changes daily; the files here are what it held on the day.
- **Entropy says how the streets line up, nothing more**: not how walkable, safe or pleasant a place is.

## What is here

- `data/tables/directions_1km.csv`: one row per city and 10° bin: `area`, `bearing` (the bin's centre), `length_m` (both ways counted), `share_pct`. The table Plotlay's rose charts read.
- `data/tables/summary_1km.csv`: one row per city with the numbers above. `places.csv`: the centres.
- `data/streets/<city>-1km.geojson`: the OpenStreetMap ways fetched round each centre, with their id, class and name, and the query.
- `python/street_directions.ipynb`: measures the streets again in its own code and checks every bin against Plotlay's table.
- `powerbi/`: a Power BI Project (`.pbip`), see `powerbi/OPEN-ME.md`.
- `visuals/`: the charts, made in Plotlay.

## Sources and licences

- Streets: © OpenStreetMap contributors, available under the [Open Database Licence](https://www.openstreetmap.org/copyright). Fetched with the Overpass API.
- Method: Boeing, G. (2019), Urban spatial order: street network orientation, configuration, and entropy, Applied Network Science 4, 67. OSMnx is Geoff Boeing's open-source library.

The data in `data/` is made from OpenStreetMap and is licensed under the Open Database Licence 1.0 (`LICENSE-DATA`). The charts in `visuals/` are produced works under CC BY 4.0, crediting OpenStreetMap. The code is MIT (`LICENSE`). See `NOTICE`.
