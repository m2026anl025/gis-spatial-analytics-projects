# India State Population Density Map

Cleaned a state-level census table (removed thousands separators, parsed percentage fields, trimmed and case-normalised state names) and joined it to India state boundaries in QGIS, then mapped population density (persons/km²) with five equal-count graduated classes.

35 table rows matched 36 boundary features; the one unmatched feature (Daman and Diu) is shown in grey as no-data rather than silently dropped or zero-filled.

![India state density](images/india-state-density.jpg)

Files: cleaned table in `data/`, QGIS project `india-density-map.qgz`.
