# Countiles

Countiles are U.S. county tiles: every county of the contiguous United States divided into tiles of about 15 × 15 miles (about 24 × 24 km) that add up to the county. They are sub-county units of similar size for reporting climate, soil, and other information at a resolution finer than the county. Because countiles nest within counties and carry the county FIPS code, values computed for countiles can be added up to the county and joined to county statistics.

- `map/countiles.geojson`: the map, 13,149 tiles in 3,109 counties. Each tile has an `id` (county FIPS code and tile number, such as `20055-03`), its county (`county` and the full name, `county_name`, such as Baltimore city), its area, its number of separate parts (for instance, islands), and a center point (`lon`, `lat`) that is always inside the tile.
- `map/countiles.csv`: the same table without the shapes, to join tiles to their county.
- `reference/`: the county boundaries the tiles are cut from (U.S. Census Bureau cartographic boundary file, 2023, 1:500,000).
- `countiles.ipynb`: the notebook that builds the map from the reference counties, step by step. Each rule is a short function with a plain explanation, and running the notebook reproduces version 1.0 of the map exactly.
- `docs/`: an interactive page to look at the map.
- `summaries/countiles_climate_soil.csv`: climate and soil values for every countile of version 1.0, joined by `id`. Each value is the mean of the 800-m pixels whose centers fall inside the countile: annual precipitation (`ppt_mm`, mm) and annual mean air temperature (`tmean_c`, °C) from the PRISM 1991–2020 normals (PRISM Climate Group, Oregon State University), and clay (`clay_pct`, %) and sand (`sand_pct`, %) content at 0–25 cm from the ISSR-800 soil grids (Walkinshaw, O'Geen, and Beaudette, California Soil Resource Lab, UC Davis).

A tile can be as large as 20 × 20 miles and as small as 10 × 10 miles, and tile boundaries inside a county run north-south or east-west. Counties too small to divide are a single tile.

Tile ids belong to the 2023 county boundaries and do not change within version 1. A map built from other county boundaries will be released as a new major version. Tiles nest within the generalized 1:500,000 county boundaries, whose coordinates are rounded to five decimals (about 1 m) before tiling. In this file Connecticut is divided into its nine planning regions, not its eight former counties. Older county statistics may also use codes that changed before 2023: Shannon County, SD (46113) became Oglala Lakota County (46102) in 2015, Bedford city, VA (51515) joined Bedford County (51019) in 2013, and Broomfield County, CO (08014) was formed in 2001 from parts of four counties.
