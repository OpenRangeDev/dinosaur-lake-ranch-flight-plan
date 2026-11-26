# Dinosaur Lake Ranch · DJI Air 3S video plan

**Field-review draft, November 25, 2026.** The survey target is the eastern part of parcel 13273, the eastern part of 13318, and parcel 15570. The two owner-reported western exclusions retain their complete CAD rings and original IDs in the reference data. All 13 sorties launch, record and return on the active side of CR 3600. The map reports about 712.23 active acres using spherical area. The planner measures the same active rings at 287.16 ha (about 710 acres) in UTM zone 14N.

**Field package.** Use the [DJI Fly waypoint cards](./dji-fly-cards.csv) together with the [numbered Google Earth pin reference](./pin-reference.kml). The [GIS preview](./preview.geojson) includes flight paths, survey passes, candidate homes, modeled coverage and gaps. The [vendor-neutral mission](./mission.json) carries the geometry, ordered waypoints, camera actions, speed, overlap, terrain reference and return behavior. Priority order is preserved in both the mission and the cards.

## Pilot release and field handoff

**All 13 tasks are on hold pending pilot review.** The modeled camera footprint can extend across the outer ranch boundary on every sortie. Confirm imaging permission, current airspace and Worrell traffic, or revise the affected routes. The pilot may approve, change or reject each task. [Flight safety audit](./astra-audit.md) · [Return-path and weather review](./return-and-weather-review.md)

**Controller preparation.** Recreate the numbered pins in DJI Fly on the controller or phone that will fly the mission. If the task already exists on that device, compare its saved pins, heights and actions with the cards. The controller model and installed task still need confirmation. Use the KML as a visual reference. [DJI waypoint documentation](https://support.dji.com/help/content?customId=en-us03400007343&lang=en&re=US&spaceId=34)

**Field decisions.** At each proposed home, confirm access, an emergency landing area, usable visibility and return clearance. Establish wind and gust limits for that sortie with the actual aircraft, local observations and an upwind validation run. A release wind limit and a return altitude have yet to be set. Change batteries on the ground at an approved home between sorties. After an interruption, review the last usable footage, return corridor, battery and restart pin in DJI Fly before resuming. Follow the time and reserve budget below.

**Terrain and delivery.** The terrain profile samples each normal waypoint leg at intervals of up to 10 m. Distance restarts at each home. Ground values interpolate the supplied bare-earth DEM. Commanded heights interpolate the card values relative to the candidate home. The resulting height above ground describes the planned track and excludes wires, canopy, controller smoothing, launch, final landing and contingency returns. Return the original video files and flight logs grouped by sortie ID, and identify gaps, interrupted recording or changes made on site. [Terrain profile (CSV)](./terrain-profile.csv)

## Coverage and battery use

The planned recording passes cover **270.1 ha, or 94.04% of the active footprint**, under the modeled camera width. The full set totals **37.81 km and 119.4 minutes** including return travel, turn allowances and three minutes per sortie for takeoff, climb, descent and landing. The first four sorties capture an estimated **183.8 unique hectares (64% of the active area) in 60.4 minutes**. These four give the biggest return when daylight or charged packs run short. Review the gaps layer before spending a battery on any edge pickup.

| Priority | DJI Fly task | Candidate takeoff latitude, longitude | Pins | Route km | Minutes | Farthest from home, m | Additional hectares |
|---:|---|---|---:|---:|---:|---:|---:|
| 1 | E-10 | 31.1954468, -98.0697536 | 26 | 5.77 | 15.03 | 457 | 48.05 |
| 2 | E-13 | 31.2028914, -98.0648953 | 26 | 5.74 | 14.97 | 453 | 47.29 |
| 3 | E-11 | 31.2006559, -98.0720212 | 31 | 5.78 | 15.03 | 457 | 44.56 |
| 4 | E-12 | 31.1976978, -98.0627364 | 31 | 5.81 | 15.36 | 455 | 43.87 |
| 5 | E-01 | 31.1919530, -98.0840985 | 10 | 3.59 | 10.45 | 410 | 26.95 |
| 6 | E-08 | 31.1992120, -98.0810822 | 10 | 1.74 | 6.75 | 259 | 13.26 |
| 7 | E-09 | 31.1994429, -98.0769723 | 15 | 2.61 | 9.16 | 350 | 13.70 |
| 8 | E-04 | 31.1942285, -98.0741232 | 9 | 1.95 | 6.87 | 325 | 9.68 |
| 9 | E-03 | 31.1975915, -98.0839065 | 9 | 1.31 | 5.96 | 206 | 7.93 |
| 10 | E-02 | 31.1947972, -98.0841715 | 14 | 1.95 | 7.68 | 284 | 9.73 |
| 11 | E-05 | 31.1934386, -98.0807840 | 4 | 0.59 | 4.10 | 149 | 2.55 |
| 12 | E-06 | 31.1955025, -98.0817115 | 5 | 0.40 | 3.74 | 100 | 1.37 |
| 13 | E-07 | 31.1973752, -98.0824301 | 6 | 0.56 | 4.31 | 103 | 1.11 |

Each sector was tested at 5° sweep-heading intervals with alternating passes up to 112 m apart. The planner took the shortest estimated flight time among candidates within 1.5% of the sector's best coverage score. Time includes straight ingress, recording passes, transfers, return legs and an eight-second maneuver allowance per intermediate sweep endpoint. The sector size limits pilot distance and allows shorter sorties than the terminal's 28–32 minute starting budget. The greedy priority ranks use newly covered area per estimated minute. The result is a local coverage/time optimization under still-air assumptions. Pack wear, wind, climb energy and actual power draw require field measurements.

Start the first sortie with a full pack and log elapsed airborne time, percent consumed and return-leg groundspeed. For later sorties multiply the observed percentage points per minute by the sortie estimate, adjust upward for wind or climbing, and require enough starting charge to land with at least **25%**. Use the higher of the aircraft's live return requirement and the pilot's reserve. Battery count depends on measured consumption and recharge logistics. Each candidate home requires field approval and a fresh home-point check.

## Recreate a task in DJI Fly

1. Confirm **DJI Air 3S**, controller model, aircraft/controller firmware, DJI Fly version, and availability of Waypoint Flight on the crew's actual setup. The named terminal establishes the aircraft and recommends Fly. The controller and installed versions remain unconfirmed. DJI documents manual map pins and saved tasks on this aircraft. External KML route import is unsupported in Fly. The KML in this package is a georeferenced pin-placement reference. [DJI Waypoint Flight guide](https://support.dji.com/help/content?customId=en-us03400007343&lang=en&re=US&spaceId=34)
2. Open a sortie's KML folder over satellite imagery alongside Fly. In Fly's Waypoint Flight map, place the numbered pins in CSV order. The first and last pins are above that sortie's candidate home. Use matching landmarks and bearings. Independently check placement, distances, previewed curves and all mid-leg terrain pins. If pin placement or route preview cannot be reconciled at the required margin, hold that task.
3. Select **wide 24 mm equivalent, 1×, landscape 4K/30, gimbal −90°, heading along the route, speed 9 m/s, hover 0 s**. Enter each CSV height in metres above the actual takeoff datum. Assign Start Recording and Stop Recording only at the two marked pins. Save the task by its E-number. Confirm recording and lens choice on the first pass. [Air 3S specifications](https://www.dji.com/air-3s/specs)
4. Set **Brake**, signal loss **RTH**, and task completion **RTH**. Select the RTH altitude and behavior on site after checking the entire return corridor, terrain, wires, trees and airspace. Normal task heights range from 80 to 122 m relative to the candidate home. The DEM-based height **above ground** varies along each leg. Check the configured height ceiling against the plan. Recalculate and repeat validation if the actual home moves or a ceiling conflicts.
5. Confirm authorized access and visual contact throughout the sector. Inspect approach/departure traffic at nearby Worrell (6TS1), the roadway, obstacles, livestock and people. Refresh airspace, TFRs, NOTAMs and wind for the entire route. Confirm each previewed camera footprint near an exclusion with a short calibration pass inside the active area. [Ranch preflight checklist](../05-preflight-checklist.md) · [FAA operator guidance](https://www.faa.gov/uas/commercial_operators)

## What was checked

- **Horizontal geometry.** All exported flight centerlines run inside the active CAD geometry with a 25 m planning inset. The closest straight route is about **115 m** from a western exclusion. The planner checks ingress, transfers and egress, plus the triangular area swept by straight direct-to-home paths along every planned leg. DJI Fly's smoothing and Smart RTH can change the realized track. Review them against the available margin.
- **Camera.** Survey-area estimates count the union of 140 m wide recording strips clipped to active land. They omit incidental turn footage and double counting. At 100 m AGL the terminal estimated about 157 m nominal width. The narrower model allows for video cropping. With 84° diagonal field of view and the maximum sampled height, the estimated center-to-frame-corner distance is **93 m** at nadir. Both excluded tracts are beyond that modeled reach even through turns along the planned centerlines. Roll, pointing error and curved tracks reduce that margin. Imagery may include other neighboring land along the 25 m outer inset.
- **Terrain.** The [USGS 3DEP elevation service](https://elevation.nationalmap.gov/arcgis/rest/services/3DEPElevation/ImageServer) returned a float elevation raster at 0.0001° spacing. Each leg was sampled at intervals up to 8 m. Additional pins keep linear interpolation within 3 m of the sampled ground profile before rounding heights to whole metres. An independent check of exported waypoints at intervals up to 4 m gave **96.8–103.2 m modeled AGL**. Trees, wires, buildings, flight-controller interpolation and barometer error require separate clearance checks.
- **Export.** The CSV, KML and mission contain **196 pins** across 13 tasks. Each task has one start-record and one stop-record action and returns to its candidate home. Physical controller entry, permissions, launch suitability, obstacle clearance and flight testing remain open.

## Boundary and terrain sources

The boundary inputs came from the [Lampasas CAD parcel query](https://services6.arcgis.com/j94FvPaik4etwHFk/ArcGIS/rest/services/LampasasCADWebService/FeatureServer/0/query?where=prop_id%20IN%20%2813273%2C13318%2C15570%29&outFields=prop_id%2Clegal_acreage&returnGeometry=true&outSR=4326&f=geojson). The two western parts use the same parcel IDs and component-bounds test as the ranch map. The [terrain export](https://elevation.nationalmap.gov/arcgis/rest/services/3DEPElevation/ImageServer/exportImage?bbox=-98.098,31.185,-98.055,31.210&bboxSR=4326&imageSR=4326&size=430,250&format=tiff&pixelType=F32&interpolation=RSP_BilinearInterpolation&adjustAspectRatio=false&f=image) covers the complete planning envelope. Coverage, buffers and distances use EPSG:32614 metres.
