# Dinosaur Lake Ranch pilot instructions

Mission DLR-A3S-20261125, revision 3.0, issued November 27, 2026. S1 through S6 identify proposed homes from west to east. The flight window, independent reviewer and actual homes are pending. All six paths start on HOLD. Replace the earlier tasks and cards together. [Two-page field brief](../Dinosaur-Lake-Ranch-Flight-Brief.pdf)

## Find the six homes

| Path | Latitude, longitude | Survey segments | Farthest from proposed home | Modeled airborne time |
|---|---|---:|---:|---:|
| S1 | 31.1932863, −98.0850000 | 13 | 481 m | 17.0 min |
| S2 | 31.1991144, −98.0807463 | 10 | 495 m | 13.1 min |
| S3 | 31.1991653, −98.0723916 | 11 | 497 m | 18.7 min |
| S4 | 31.1948420, −98.0700882 | 7 | 496 m | 16.1 min |
| S5 | 31.2043036, −98.0661989 | 7 | 494 m | 13.9 min |
| S6 | 31.1985555, −98.0628746 | 9 | 493 m | 17.6 min |

Scout S4 for return clearance. In a bare-earth model, a straight, level return starting 100 m above local ground reaches 120.6 m above ground on the way home. That leaves about 1.3 m below 400 ft. Keep S4 on hold until the pilot verifies a return strategy with clearance for obstacles and altitude errors. For S3, confirm visibility over the entire path and enough energy to return into the wind. The route set totals 34.99 km. Both the 96.4-minute flight estimate and the home-distance calculations assume the listed sites.

## Set up and check each task

1. Confirm site access, elevation, imaging permission and the two western exclusions. Check wires, trees, livestock, people and emergency landing areas. Obtain a current airspace and weather briefing. Worrell Airport (6TS1) has a private turf runway 14/32 south of the ranch. Check runway use and watch for arrivals to 14 and departures from 32.
2. Use the [waypoint cards](./dji-fly-cards.csv) and [numbered pin map](./pin-reference.kml) to recreate the task in DJI Fly. The 184 pins include intermediate terrain pins. Their provisional heights use the bare-earth DEM and the elevation at each candidate home. Recalculate the heights and repeat the route and return checks if the actual home moves. The camera records continuously from the start pin to the stop pin, including intervening turns. [DJI waypoint guide](https://support.dji.com/help/content?customId=en-us03400007343&lang=en&re=US&spaceId=34)
3. Save the site ID and revision on the flight device. A second person reopens it, reads back every pin’s position, height and action, and compares the route shape with the KML. Match pin count, path length, high point and start/stop pins to page 2. Inspect controller smoothing and possible return paths from along the route. Set Brake, confirm end-of-task and lost-link return behavior, and choose the return height for that site. Resolve each discrepancy before signing.
4. Log wind and gusts, upwind return speed and turn-back charge on a short interior flight. Keep enough energy for the full return and at least 25% charge at landing. Mark Hold, Release or Reject for that site. A controller edit, new home or change in operating conditions reopens the check. Record the pilot, checker and local time. Deliver the signed sheet with the footage and logs.

## Plan the crew day

Allow about 4 h 35 min on site as a starting estimate. This budgets 96.4 min airborne, 50 min for five moves, 24 min for setup and pack changes, 45 min for initial setup and validation, 30 min for footage checks and 30 min for delays. At two minutes per pin, manual setup and independent readback add about 6 h 8 min if done on site. Without recharging, budget eight full packs (one per path, one for validation and one spare). Confirm the estimate against access, wind and measured battery use.

## Check the footage before departure

Use the wide 1× lens, 4K/30 landscape, straight down at 9 m/s and nominal 100 m above ground. Try 1/500 s or faster on the validation clip. Lock focus on the ground, exposure and white balance. At full size, aim for at most one pixel of directional smear on a fixed edge. Adjust settings or speed and recheck if the test clip fails.

The 140 m modeled swath assumes 20% side overlap at 112 m spacing. Estimated coverage is 59.16% for eastern parcel 13273, 84.45% for eastern 13318 and 96.75% for 15570. Ask the owner to approve the proposed 90% usable minimum per parcel and any mapped exceptions. The first two sections require an agreed gap or a revised plan. Confirm authorization for imagery that could extend beyond the mapped ranch.

Five strips are split between flights. Check both clips at each join using the **site / survey-segment number** in the GIS preview:

| First piece | Matching piece |
|---|---|
| S1 / 12 | S2 / 10 |
| S3 / 3 | S4 / 5 |
| S3 / 10 | S5 / 5 |
| S3 / 11 | S5 / 4 |
| S5 / 1 | S6 / 8 |

Review the start, middle and end of each clip at full resolution. Match timestamps with flight logs, flag blur and recording gaps, then check usable coverage by parcel. Arrange any approved reflight before packing up. Return original clips and logs under the matching site ID.

[GIS preview and modeled gaps](./preview.geojson) · [Terrain profile along the normal route](./terrain-profile.csv) · [Ordered mission reference](./mission.json)
