# Urban Ward Planning Analysis

Spatial analysis of a city ward from 13 supplied layers (buildings, plots, roads, rail, open spaces, water, trees, schools, hospital, fire/police stations, ward boundary), all in UTM zone 43N (EPSG:32643).

**Work done:** checked every layer's CRS and geometry (fixed one invalid building footprint and one invalid plot), clipped buildings/plots to the ward, mapped building height and land use, and ran two planning analyses:

- **Road widening:** 8 m buffer around minor roads → **41 of 72 trees** fall inside the widening zone.
- **Fire safety:** 1,000 m buffer around the fire station, ward split into safe/unsafe zones → **10 of 14** social-infrastructure features (5 schools, 1 hospital, 1 fire station, 3 police stations) lie in the safe zone. Schools split 5 government / 4 private.

Building-height units were not identified in the source, so the map does not label them as metres.

![Base map](images/base-map.jpg)
![Building height and land use](images/building-height-land-use.jpg)
![Trees within 8 m of minor roads](images/trees-within-8m-minor-roads.jpg)
![Social infrastructure](images/social-infrastructure.jpg)
![Fire safety zones](images/fire-safety-zones.jpg)
