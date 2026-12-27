# Mumbai Restaurants & Cafés — Kernel Density Heatmaps

Filtered OpenStreetMap points (BBBike Bombay extract, © OpenStreetMap contributors) to `amenity=restaurant` and `amenity=cafe`, reprojected to UTM zone 43N, and built separate unweighted quartic kernel-density surfaces (500 m search radius, 100 m cells) on **one shared colour scale** so the two are directly comparable.

**Results:** 1,123 restaurants (69.2%) vs 501 cafés (30.8%) of 1,624 selected points. Restaurant density peak 22.58 vs café 11.60 — about 1.95× higher. Both cluster along Mumbai's urban corridor with pockets near Mira-Bhayander, Thane, Kalyan-Dombivli and Navi Mumbai; café hotspots follow similar centres but lighter.

**Limits:** OSM completeness varies and counts are not population-normalised — this maps venue locations, not access or demand. No official municipal boundary was available, so the map shows the extract extent, not a claimed city boundary.

![Mumbai restaurants and cafés KDE](images/mumbai-restaurants-cafes-kde.jpg)
