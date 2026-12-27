# GIS & Spatial Analytics Projects

A portfolio of GIS projects in **QGIS** by **Sagnik Deb** (M.Sc. Analytics, TISS Mumbai) — georeferencing historic maps, digitising features, joining census data to boundaries, urban-planning buffer analysis, kernel-density heatmaps from OpenStreetMap, and a group study of California wildfire perimeters.

## Projects

| Project | Question | Methods | Headline result |
|---|---|---|---|
| [Kolkata toposheet georeferencing & digitisation](projects/kolkata-toposheet-georeferencing/) | Can a scanned historic map be placed accurately and its features extracted? | Projective georeferencing (EPSG:4326), independent town validation, point/line/polygon digitising, UTM area/length measurement | Validation errors 0.44–2.65 km; Kolkata built-up ≈ 92.0 km², Howrah ≈ 23.1 km² |
| [India census density map](projects/india-census-density-map/) | How does population density vary across states? | Table cleaning, name-normalised join to state boundaries, graduated symbology | 35 of 36 boundary features matched; unmatched feature shown explicitly as no-data |
| [Urban ward planning analysis](projects/urban-ward-planning-analysis/) | Which trees are affected by road widening, and what lies inside fire-safety coverage? | Geometry fixing, ward clipping, 8 m road buffer, 1,000 m fire-station buffer, safe/unsafe zoning | 41 of 72 trees within 8 m of minor roads; 10 of 14 social-infrastructure features in the safe zone |
| [Mumbai restaurants & cafés KDE](projects/mumbai-restaurants-cafes-kde/) | Where do mapped restaurants and cafés cluster in Mumbai? | OSM tag filtering, reprojection to UTM 43N, quartic kernel density (500 m radius, 100 m cells), shared colour scale | 1,123 restaurants vs 501 cafés; restaurant density peak ≈ 1.95× café peak |
| [California wildfire perimeters](projects/california-wildfire-perimeters/) | How did California's wildfire footprint change, 2000–2024? | Annual perimeter layers, temporal playback, accumulated-history overlay, acreage verification | Peak year 2020: 4,257,863 acres (~31× 2019); repeat-fire overlap in Southern California (2003 ∩ 2007) |

## Skills demonstrated

- **Coordinate systems**: EPSG:4326, UTM zones 43N/45N (EPSG:32643/32645), Pseudo-Mercator (EPSG:3857) — including why area must not be measured on a Mercator grid
- **Data preparation**: geometry validation and repair, table cleaning, fuzzy name joins, CRS checking before processing
- **Spatial analysis**: buffers, clipping, overlay/intersection, kernel density estimation, temporal filtering
- **Cartography**: graduated symbology, heatmaps, legends, north arrows, scale bars, QA zoom checks
- **Honest limits**: every project states what the data cannot support (no population normalisation, simplified perimeters, approximate digitising, OSM completeness)

Large source rasters and raw extracts are not stored here; each project folder contains the maps, cleaned tables, QGIS project files and method notes needed to understand and reproduce the work.
