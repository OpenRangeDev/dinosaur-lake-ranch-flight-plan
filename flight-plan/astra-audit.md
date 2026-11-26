# Dinosaur Lake Ranch flight safety audit

**Disposition on November 25, 2026 — HOLD all 13 sorties for field and controller verification.** All 183 saved straight legs and all straight returns to the intended home stay inside the active CAD polygon. The modeled camera clears both western exclusions. During recording, however, the 93 m envelope extends beyond the external boundary on **every sortie**. E-02 has the least camera margin to excluded land, E-07 has the least aircraft margin to the outer boundary, and E-04 comes closest to Worrell Airport. This desktop review establishes geometry for the saved files. The remote pilot still needs evidence for the aircraft’s actual trajectory, obstacle clearance, traffic separation and imaging authority.

## Decisions before release

| Priority | Hold point | Evidence needed to release |
|---|---|---|
| 1 | Crewed traffic at Worrell 6TS1, especially E-04 and first-priority E-10 | Confirm runway use and local traffic with current aeronautical information and, where practicable, the strip operator. Check the flight-time airspace briefing. Establish who watches the approaches, how the pilot will yield and where the aircraft can land clear of people. Hold whenever traffic cannot be seen and avoided. |
| 2 | Permission and camera spill on all 13 sorties | Confirm active boundaries, the two western exclusions, home-site access and the agreed scope of imaging. If all recorded imagery must stay on active land, the saved plan fails that test. Resolve off-property capture before recording. At E-02 and E-01, independently bound combined placement, flight-track, camera and boundary error against approximately 22 m of remaining exclusion margin. |
| 3 | Actual DJI Fly task and return behavior | Check the saved controller task against the numbered cards, including terrain pins, units, actual home, curved route, camera actions, height limit, signal loss and task end. Verify the complete return and landing corridor for the selected mode. The mission leaves controller and RTH altitude unspecified. A moved home requires a fresh geometry and height check. |
| 4 | Obstacles, visibility and energy | Walk the launch and recovery sites. Identify wires, canopy, structures, people, road traffic and livestock along normal and contingency paths. Demonstrate continuous visual line of sight from each approved station, particularly E-11 at 457.4 m. Verify usable battery and the planned 25% landing reserve under actual conditions. |

## Horizontal containment and camera

I parsed the saved CSV in sortie and waypoint order. I independently split the two multipart CAD parcels by west/east position, retained all rings and dissolved the three active parts in WGS84 / UTM zone 14N (EPSG:32614). The active union is one valid polygon without holes, **287.1593 ha**. The western parts are **18.5206 ha** (13273) and **38.9729 ha** (13318). Their union is disjoint from active land, with a minimum gap of **12.189 m**. All five component geometries also match the corresponding mission polygons. A fresh county query returned the same three parcel geometries and acreage attributes as the snapshot. CAD is an appraisal reference. The owner-reported changes, road right-of-way and authority at each launch still need documentary or field confirmation. [Saved CAD](inputs/cad.geojson) · [Lampasas CAD parcel service](https://services6.arcgis.com/j94FvPaik4etwHFk/ArcGIS/rest/services/LampasasCADWebService/FeatureServer/0)

For each consecutive pair of pins I tested the entire segment, including ingress, transfers and egress. I also tested the convex hull of its two ends and that sortie’s home. This triangle, or line in the collinear case, contains **every straight return from every point along the leg**. All 183 segments and 183 hulls passed active-area containment and were disjoint from each exclusion. For these saved routes, the minimum outer-edge and exclusion distances for each sortie were the same for its track and its return hulls. Those results apply to the specified home and straight paths.

| Limiting case | Closest saved geometry | Centerline or return margin | Margin after 93 m camera reach |
|---|---|---:|---:|
| Western 13318 | E-02 pin 13, stop recording | 114.917 m | **+21.917 m** |
| Western 13273 | E-02 pin 13 | 130.282 m | **+37.282 m** |
| Second-closest approach to western 13318 | E-01 pin 6, during recording | 114.995 m | +21.995 m |
| External active edge | E-07 pin 5, stop recording | 24.994 m inside | **−68.006 m** |
| CR 3600 mapped centerline | E-02 | 108.777 m | +15.777 m to road centerline |

The nominal 25 m and 115 m insets are rounded design values. Six sorties measure just under 25 m and two just under 115 m on exported geometry. Millimetres here distinguish the file results and carry no claim of survey accuracy. The road comparison used both county features named CR 3600. Its centerline gives no clearance to a surveyed right-of-way edge or an occupied vehicle. [CAD road centerline query](https://services6.arcgis.com/j94FvPaik4etwHFk/ArcGIS/rest/services/LampasasCADWebService/FeatureServer/6/query?where=NAME%3D%27CR%203600%27&outFields=NAME&returnGeometry=true&outSR=4326&f=geojson)

The camera stays on between a single start and stop per task, including transfers and turns. I buffered the **144 recording-on legs** with round 93 m envelopes and measured their union outside active land at **32.86 ha**. This is land within possible radial reach. Actual frames depend on camera orientation and terrain. Even the narrower flat-ended 140 m coverage strips extend across **4.44 unique ha** outside active land before clipping. Clipping a GIS layer does not restrict acquisition. At the highest modeled AGL, an 84° diagonal field at nadir gives about **93.06 m** to a corner on level ground. Video crop, slopes beneath the image, tilt, wind and controller smoothing limit that estimate. [DJI Air 3S camera specifications](https://www.dji.com/air-3s/specs)

## Sortie results in saved priority order

Edge and exclusion columns are minimum horizontal aircraft distances. Camera margin is the nearest exclusion distance less 93 m. Airport distances use the Worrell airport reference point (ARP). AGL uses the full raster-cell calculation below. New hectares count each piece of active land once, when first covered in this order.

| Sortie | Pins | Outer edge m | Exclusion m | Camera margin m | ARP NM | Modeled AGL m | Max home radius m | New ha |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| E-10 | 26 | 69.8 | 1150.5 | 1057.5 | 0.85 | 96.7–102.8 | 456.7 | 48.05 |
| E-13 | 26 | 25.0 | 1767.8 | 1674.8 | 1.33 | 97.1–102.6 | 453.1 | 47.29 |
| E-11 | 31 | 57.3 | 1043.7 | 950.7 | 1.16 | 96.9–102.9 | 457.4 | 44.56 |
| E-12 | 31 | 25.0 | 1885.2 | 1792.2 | 1.08 | 97.8–103.4 | 454.7 | 43.87 |
| E-01 | 10 | 25.0 | 115.0 | 22.0 | 0.92 | 99.0–102.8 | 410.2 | 26.95 |
| E-08 | 10 | 53.1 | 319.4 | 226.4 | 1.26 | 97.9–102.4 | 259.3 | 13.26 |
| E-09 | 15 | 25.0 | 709.4 | 616.4 | 1.12 | 97.9–102.7 | 350.1 | 13.70 |
| E-04 | 9 | 25.0 | 1043.8 | 950.8 | 0.80 | 97.1–102.2 | 325.4 | 9.68 |
| E-03 | 9 | 25.0 | 153.0 | 60.0 | 1.21 | 98.5–101.9 | 206.3 | 7.93 |
| E-02 | 14 | 89.1 | 114.9 | 21.9 | 1.09 | 98.2–102.6 | 284.0 | 9.73 |
| E-05 | 4 | 25.0 | 521.5 | 428.5 | 0.93 | 99.3–100.9 | 148.6 | 2.55 |
| E-06 | 5 | 36.3 | 396.0 | 303.0 | 1.09 | 97.7–102.3 | 100.5 | 1.37 |
| E-07 | 6 | 25.0 | 333.0 | 240.0 | 1.21 | 98.7–102.7 | 102.5 | 1.11 |

## Height datum, terrain and file agreement

DJI Fly waypoint heights are **metres above that sortie’s actual takeoff point**. For the audit, aircraft elevation along a leg equals candidate-home DEM elevation plus the linearly interpolated CSV height. Subtracting the DEM under the aircraft gives modeled AGL. All 196 pin heights equal the rounded value of 100 m plus local ground minus home ground. The largest rounding residual is **0.495 m**. Stored home and pin ground elevations agree with the raster to **0.045 m** and **0.050 m** respectively. The 13 home elevations span **299.58–340.62 m** on the DEM. First and last pins are 100 m above each home. Climb from the ground and descent to touchdown require their own clearance. [Saved DEM](inputs/usgs-ground.tif) · [DJI waypoint height reference](https://repair.dji.com/help/content?customId=01700007343&lang=en&spaceId=17)

The single-band float32 GeoTIFF has 430 × 250 pixels in horizontal EPSG:4326 at 0.0001° spacing (about 9.5 × 11.1 m). All tested cells were valid. The TIFF contains no explicit vertical CRS or band-unit tag. USGS identifies this service as bare earth and normally specifies metres and NAVD88 for CONUS seamless DEMs. Treat NAVD88 as source-supported, with file-level vertical metadata unverified. A common vertical offset cancels in the home-to-ground difference. Local elevation errors, changes since acquisition, antenna/barometer reference, trees, wires and buildings remain. [USGS 3DEP service](https://elevation.nationalmap.gov/arcgis/rest/services/3DEPElevation/ImageServer) · [USGS vertical reference](https://pubs.usgs.gov/tm/11b9/tm11B9.pdf)

The package’s 4 m sampling claim reproduces at **96.80–103.23 m AGL**. I then split each projected segment wherever it crossed a DEM row or column and evaluated both one-sided height limits for each constant-cell interval. Across **4,907 intervals**, the envelope widens to **96.685 m on E-10 pins 4–5** and **103.351 m on E-12 pins 11–12**. These are extrema for straight horizontal legs, linear vertical interpolation and the stored cell values. Commands range from **80 to 122 m above home**. A 120 m controller cap would conflict with **E-10 pin 7 (121 m)** and **E-13 pin 21 (122 m)**. Controller height limits and the usual 400 ft (121.92 m) Part 107 AGL limit use different reference surfaces. No return height is encoded. [FAA Part 107 guidance](https://www.faa.gov/uas/commercial_operators) · [Separate return and weather review](return-and-weather-review.md)

**Format agreement.** All 13 sortie IDs and their order, all 196 consecutive pin numbers, latitudes, longitudes, relative heights and camera actions agree across CSV, JSON and the KML point descriptions. All 13 KML route lines reproduce the ordered coordinates exactly. Each task closes on its candidate home with one start and one later stop. The KML coordinates are two-dimensional with no altitude mode. Heights and actions are descriptive text. Mission JSON holds the global camera, speed and behavior settings. The simpler preview routes agree with the saved CSV tracks within **0.007 m** horizontally. The flight-plan members in the existing operator ZIP matched the corresponding source files byte for byte. [CSV cards](dji-fly-cards.csv) · [Mission JSON](mission.json) · [KML pins](pin-reference.kml) · [GIS preview](preview.geojson)

## Actual map and controller

The flight brief shows planned tracks over appraisal parcel outlines and the two owner-reported western exclusions. The actual controller can curve the path between pins. Check the saved task and the proposed home against the approved operating area.

DJI documents Waypoint Flight for the Air 3S and manual map-pin placement. Fly does not import KML routes. The supplied CSV and vendor-neutral JSON contain no saved native DJI task. DJI’s Air 3S manual describes curved interpolation that can dip below waypoint altitudes. Its Advanced RTH may choose a different path and height, including under low battery or lost signal. A Brake setting also depends on obstacle detection. The actual controller model, app/firmware versions, saved task, RTH mode, physical home and achieved placement accuracy were unavailable. Review the real task against the available margins, including the shortest leg, **39.3 m on E-02 pins 4–5**, and the specified 9 m/s, nadir wide lens, start/stop actions and behavior. [DJI Waypoint Flight guide](https://repair.dji.com/help/content?customId=01700007343&lang=en&spaceId=17) · [Air 3S manual, §§4.5 and 5.3](https://dl.djicdn.com/downloads/DJI_Air_3S/UM/20260423/DJI_Air_3S_um_en1.pdf)

## Worrell Airport

The FAA airport record identifies **6TS1 as operational, private-use, civil, elevation 960 ft**, with a published reference point at 31°10′40.611″ N, 98°04′23.100″ W. From that point, the closest active parcel edge is **1,447 m / 0.781 NM**. The nearest flight or direct-return geometry is **E-04 pin 8 at 1,489 m / 0.804 NM**, followed by **E-10 pin 3 at 1,572 m / 0.849 NM**. At the closest E-04 point, the modeled aircraft elevation is approximately **375 ft above airport elevation**. That comparison assumes compatible orthometric elevations. It illustrates the potential for low-level conflict and gives no vertical separation from traffic. These are reference-point distances. Runway-threshold separation, traffic-pattern limits and actual approach tracks remain unresolved. [FAA Worrell record](https://services6.arcgis.com/ssFJjBXIUyZDrSYZ/arcgis/rest/services/US_Airport/FeatureServer/0/query?where=IDENT%3D%276TS1%27&outFields=IDENT%2CNAME%2CLATITUDE%2CLONGITUDE%2CELEVATION%2COPERSTATUS%2CPRIVATEUSE&returnGeometry=false&f=pjson)

The published runway listing identifies a northwest–southeast **14/32 turf strip, 2,000 × 30 ft, left traffic both ends**. The FAA October 29 NASR download was incomplete during this review. Treat the runway details as provisional until confirmed against the current facility record or operator. Runway use, winds, turns and pattern dimensions vary. The ranch’s position north of the airport warrants particular attention to arrivals to 14, departures from 32 and aircraft maneuvering nearby. [Published Worrell listing](https://www.airnav.com/airport/6TS1) · [FAA NASR cycle](https://www.faa.gov/air_traffic/flight_info/aeronav/aero_data/NASR_Subscription/2026-10-29/)

A separate FAA GIS query covering every saved track and straight return found Texas Class E starting at 1,200 ft above the surface and Class A at 18,000 ft MSL. The facility-map, special-use and national-security UAS layers returned zero intersections. That supports a Class G surface interpretation for the modeled route. Flight-time NOTAMs, TFRs, military or local activity and live traffic were unverified. Under Part 107 the pilot must maintain VLOS, yield to other aircraft and avoid interfering with airport operations or traffic patterns. Airport proximity alone supplies neither a fixed separation guarantee nor an automatic exclusion radius. [FAA class airspace](https://services6.arcgis.com/ssFJjBXIUyZDrSYZ/arcgis/rest/services/Class_Airspace/FeatureServer/0) · [FAA airport guidance](https://www.faa.gov/uas/getting_started/where_can_i_fly/airspace_restrictions/flying_near_airports) · [FAA NOTAMs and TFRs](https://www.faa.gov/pilots/safety/notams_tfr)

## Unique coverage and weak points

I matched all 52 saved preview pass endpoints to the ordered CSV pins, rebuilt flat-ended strips extending 70 m either side, unioned them and intersected once with active CAD. The result is **270.051 of 287.159 ha (94.042%)**, leaving **17.108 ha**. The first four priority sorties contribute **183.781 unique ha (64.00%)** in **60.39 estimated minutes**. All 13 total **37.807 km and 119.41 estimated minutes** using the package’s 9 m/s and maneuver allowances. E-05, E-06 and E-07 together add **5.03 ha in 12.15 minutes**. These times exclude moving between home sites and provide no measurement of pack consumption.

| Active CAD part | Modeled coverage | Uncovered |
|---|---:|---:|
| Eastern 13273 | **59.16%** | 1.765 ha |
| Eastern 13318 | 84.45% | **7.770 ha** |
| 15570 | 96.75% | 7.573 ha |

The largest connected gap is **9.237 ha** along the western side of the active area, spanning 13273 and 13318. The ranch-wide percentage hides the much weaker capture of eastern 13273. Changing modeled strip width from 140 to 120 m reduces unique coverage to **92.38%**. At 160 m it rises to **95.04%**. These figures model continuous, correctly pointed video along designated passes. Occlusion, field of view in the actual video mode, track deviations and interrupted recording affect usable coverage. Additional coverage near the western edge would require its own exclusion and consent review.

**Evidence scope.** Independent calculations used the requested Python environment with Shapely 2.2.0, pyproj 3.8.0 and rasterio 1.5.1, reading the saved artifacts without running the generator. SHA-256 prefixes identify the audited inputs: CSV `c2f8f03a3a25`, mission `65bcf4245e55`, KML `c6b08e04bfde`, preview `8bc00b455643`, CAD `4283c56551c7`, DEM `685e626c31b4`. No controller or aircraft was operated and no application was deployed.
