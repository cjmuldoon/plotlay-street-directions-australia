# The data

All of it made from OpenStreetMap (© OpenStreetMap contributors), under the Open Database Licence 1.0.

| File | What |
|---|---|
| `tables/directions_1km.csv` | `area` (the city), `bearing` (the 10° bin's centre, 0 north, 90 east), `length_m` (street length in the bin, each street counted both ways, so a city's bins add up to twice its street length), `share_pct` (of the city's bins) |
| `tables/summary_1km.csv` | `city`, `centre`, `lat`, `lng`, `radius_m`, `street_km`, `entropy_nats`, `entropy_normalised` (0 a perfect grid, 1 every way alike), `orientation_order` (1 minus its square), `grid_share` and `grid_bearing_deg` (the four bins of the city's own grid), `cardinal_share` (north, south, east and west) |
| `tables/places.csv` | The centres measured from |
| `streets/<city>-1km.geojson` | The ways OpenStreetMap returned for the box round each centre, with `osm_id`, `highway`, `name`, `oneway`; `fetched` and `query` at the top |
| `tables/directions_5km.csv`, `summary_5km.csv` | The same within 5 km (the street files are not included: about 70 MB) |
