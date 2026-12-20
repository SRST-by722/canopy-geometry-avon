# Avon building sources

This branch contains the editable ordinary buildings for [CANOPY Geometry · Avon](https://github.com/CANOPY-WORLD/canopy-geometry-avon). Each file under `buildings/b_x_y/scene.js` returns one district in the public [CANOPY Geometry Demo](https://github.com/CANOPY-WORLD/canopy-geometry-demo) house vocabulary. The data includes Bristol, Bath, the Cam and Wellow valleys and the wider Bristol Avon catchment. It also includes an adjoining extension around Avonmouth, Portishead, the lower Severn and both bridge corridors.

## Coordinates and edits

The grid is British National Grid (EPSG:27700). For tile indices x, y, add the tile centre (376500 + 1000x, 166500 + 1000y) to a footprint vertex to recover BNG easting and northing in metres. The group translation is relative to (380000, 170000). Heights are metres above Ordnance Datum Newlyn. A base can be a buried plinth or the floor of a supported building. The first ring is the exterior and later rings are courtyards. Every ring is open at the end. Keep the full plan in its centroid tile, including parts outside that square.

There are 626,351 building groups with 628,243 profiles in 2,455 modules. Source records are partitioned at genuine plan overlaps. The same source may contribute more than one polygon. Roof forms, grades, elevations, finishes, windows, shops, chimneys and plant are model estimates. Only individual tops identified by the matching site's evidence records as `datum` directly retain a screened two-survey interior observation. Raw surface returns can include vegetation, equipment and structures above the building. The separate evidence tables are keyed to the exact module digest and profile order.

After editing, regenerate the affected evidence, search, district data and pins in the web tree. Its `tools/pack_buildings.py` verifies module lengths and SHA-256 values before packing. The site and this branch share no deployment settings.

## Interpreting the Bristol roof sections

The 12 mapped Bristol footprints with separate tower sections use the same group and house commands as other buildings. Their internal part boundaries follow estimated height breaks in Environment Agency surfaces and point returns. Thin uprights and pinnacles may have too little inset area for a raster comparison. Their heights are estimates. The web branch holds observations by group and profile ID. When editing, retain the full footprint and update support indices if the number or order of parts changes.

## Reading buildings on slopes

The base is the lower edge of a continuous plinth. On a hillside the visible starts of the window bays follow the floor grade. For a local vertex (x, y) and `floorGrade` equal to [u, v, a, b], the inferred reference level is `base + (x − u) × a + (y − v) × b`. It need not be the surveyed height of a doorway or interior floor.

The hillside pass changed that plane on 747 profiles in 304 cells. It kept all plan rings, building IDs, bases, roofs, appearance parameters and survey classes. The web catalogue supplies support levels separately for intentionally raised structures. The grade table in the web tree reports the residuals against its terrain triangles, including the remaining departures over 2 m.

## Checking roof forms against two surveys

An earlier pass refitted 287 estimated roofs in 208 squares. For 114 profiles the form and direction are unchanged. For 173 profiles the fitted shape or direction changes. The fitting checks two Environment Agency surface grids, neighbouring roof levels, wall clearances and the position of existing chimneys. The site lists each change in `docs/roof-surveys.csv`. The survey data used for fitting also inform the comparisons. These checks do not establish the true form of every roof. That pass retained all 12,256 direct levels and all previous plan rings.

## Plans located after the first building survey

An earlier update in 61 squares added 111 additional Microsoft outlines from Overture. A position from OS Open UPRN was required inside each plan. No property numbers are published. Each of the six plans crossing a grid line remains wholly in its centroid square. The 111 groups contain 114 profiles because both dated surfaces support separate roof levels on three plans.

Only one new flat profile uses an unchanged interior level from two surveys. Thirty-six more profiles use inferred heights fitted to the available surface data. The other 77 use estimates from similar plans or, for the 33 outlines at Little Wood Park, a local estimate of 4.2 m. Historical coverage can predate a structure, include tree crowns or depict a previous building. All new roof details and window layouts are illustrative. For individual observations see the corresponding website's `docs/mapped-plans.csv` and building evidence.

## Stepped flat roofs in 60 squares

The same 80 mapped outlines now carry 168 flat sections. No exterior plan, courtyard or group identifier changed. Each plan has one ground plane. Its separate profiles inherit the wall finish, storey spacing and street openings. Internal cuts have no windows or storefronts. Eleven estimated shop heights were reduced below the lower eaves.

The split is inferred. National and archived Environment Agency surveys support a change of level in the same part of the outline. The two planes were fitted from registered pixels and the area of every external boundary was checked against the prior model. All 168 tops remain estimates. The website records both the fixed-mask comparison and each new profile in its stepped roof tables.

## Parallel pitches and lower wings

Fourteen mapped buildings in eleven squares have 102 roof profiles. Some long halls carry several parallel ridges, with separate roofs over lower wings. Each building remains in one source group and keeps its exterior and its existing floor plane. Each face uses the public flat, skillion or gabled primitive. A steep slope may need several coplanar strips to respect the house rise limit. Edges between sections receive no openings. The cladding, covering and storey parameters are inherited estimates.

These are inferred profiles. Station positions and elevations were estimated from Environment Agency survey returns. Four low spans retain large discrepancies under high returns. One 8.44 m² corner continues a neighbouring slope with only one interior return on each date. The matching web release includes whole-plan and profile checks in `docs/pitched-plans.csv` and `docs/pitched-heights.csv`. The existing stepped roof tables describe an earlier, separate set of buildings.

## Port and lower Severn extension

The adjoining 241 squares add 30,981 building groups and 30,995 profiles in 140 modules. A centroid owns the whole building, even where the wall crosses a tile boundary. The remaining squares include tidal flats, unmapped land, a bridge portal and parts of buildings centred elsewhere. The extension is outside the red line.

The extension uses the same house grammar. Geofabrik regional extracts include Wales. OS OpenMap Local and Overture Buildings supplement mapped plans. Heights are compared with registered survey samples on both dates where available. The two observation pools keep flight dates at least 180 days apart. Some comparisons use 2 m data. Welsh Government terrain and historic Natural Resources Wales surveys supplement the Environment Agency coverage.

Of 28,742 profiles with at least five interior returns in each comparison, the median of the larger absolute top discrepancy is 0.333 m and 3,621 exceed 2 m. These are consistency checks against survey inputs. Only 670 tops retain a screened interior level unchanged. Building use, cladding, eaves, openings, plant and any reconstructed roof are estimates. Mapped construction can postdate both surveys. Ambiguous plans, terrain slope and mixed vegetation also affect comparisons.

The visible floor plane was adjusted on 347 extension profiles. Twenty-five still depart from some wall contact by more than 2 m. A buried plinth underlies each ordinary wall. Fourteen existing plinths continue farther down into the new neighbouring terrain. Their visible grades, plan vertices and roof levels are retained. The site carries the exact comparison ledgers and the visibility rule for superseded edge patches.

## Data and attribution

The derived building database in these modules is available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Original contributors and source terms are listed below.

- © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). [Geofabrik extracts for England](https://download.geofabrik.de/europe/united-kingdom/england.html) for Bristol, Dorset, Gloucestershire, Somerset and Wiltshire were retrieved on 15 December 2026. OSM ways, relations and building parts include mapped and repaired outlines.
- [Overture Maps Foundation](https://overturemaps.org/) Buildings, release 2026-11-18.0, under ODbL 1.0. Includes Microsoft ML Buildings and OpenStreetMap contributors. See [Overture attribution](https://docs.overturemaps.org/attribution/). Predicted outlines require local checks.
- Contains OS data © Crown copyright and database right 2026. [OS OpenMap Local](https://www.ordnancesurvey.co.uk/products/os-open-map-local) and [OS Open UPRN](https://www.ordnancesurvey.co.uk/products/os-open-uprn) from December 2026, OS OpenData, available under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- Contains Environment Agency information © Environment Agency copyright and/or database right 2022 and 2026. The [1 m composite terrain](https://www.data.gov.uk/dataset/01b3ee39-da3f-47b6-83da-dc98e73a461f/lidar-composite-dtm-2022-1m), [national and historical LiDAR](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme-licence-info) informed model elevations, roof shapes and tower subdivisions. Available under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- [Geofabrik Wales](https://download.geofabrik.de/europe/united-kingdom/wales.html) uses the same OpenStreetMap licence.
- Contains Welsh Government information. [Welsh Government LiDAR](https://datamap.gov.wales/layers/geonode%3Awelsh_government_lidar_tile_catalogue_2020_2023) and the [Natural Resources Wales LiDAR archive](https://datamap.gov.wales/layers/geonode%3Anrw_lidar_tile_catalogue_archive) are available under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Contains Natural Resources Wales information © Natural Resources Wales and Database Right. All rights Reserved.
