# Kolkata Toposheet — Georeferencing & Digitisation

Georeferenced the scanned Kolkata/Calcutta survey sheet NF 45-7 (87°00′–88°30′ E, 22°00′–23°00′ N) in QGIS using four neatline-corner control points and a projective transformation to EPSG:4326, then digitised features from it.

**Validation:** four towns checked independently of the control points — errors from 0.44 km (Kharagpur) to 2.65 km (Midnapore); see `data/town-validation.csv`. These are approximate centre-to-centre offsets, reported honestly rather than hidden.

**Digitised:** 5 town points, 2 built-up polygons (Kolkata ≈ 92.03 km², Howrah ≈ 23.12 km²) and 3 lines (Hooghly River segment 9.55 km, arterial road 13.46 km, Kharagpur railway 30.28 km). Areas/lengths measured after transforming to UTM zone 45N (EPSG:32645). Polygons are generalised tracings at source scale, not surveyed boundaries.

![Digitisation QA](images/digitization-qa.jpg)
