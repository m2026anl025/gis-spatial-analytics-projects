# California Wildfires — Fire Boundaries & Annual Acreage, 2000–2024

Group project mapping California wildfire perimeters in QGIS: annual fire boundaries (2001–2024) with temporal playback, an accumulated-history overlay, and verified annual acreage (2000–2024). Open `presentation.html` in a browser for the interactive presentation.

**Findings:** 2020 was the peak year at **4,257,863 acres** — about 31× the 2019 total (137,126 acres) — with large northern patches driving the difference. In Southern California, the same ground falls inside both the 2003 and 2007 perimeters: evidence of repeat fire. Peak-year extent and repeat-fire places answer different planning questions.

**My contribution:** presenting the overlap analysis and its exposure limits — what repeat-fire mapping can guide (choosing places for closer review) and what it cannot (population exposure, building damage, or future fire prediction without building/population data).

**Method notes:** project CRS EPSG:3857 for display, with supplied acreage values used for comparisons because Mercator distorts area; one annual record contains many disconnected shapes, so row counts are not fire counts; 2000 has acreage but no perimeter, so playback starts 2001.
