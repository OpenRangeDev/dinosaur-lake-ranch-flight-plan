# Recreating a sortie in DJI Fly

Mission DLR-A3S-20261125, revision 2.0. All 13 sorties are on hold. The flight window and reviewer are pending. Use the [field brief, checklist and release record](../Dinosaur-Lake-Ranch-Flight-Brief.pdf) for this revision.

## At the controller

1. Open the [waypoint cards](./dji-fly-cards.csv) and [numbered pin map](./pin-reference.kml). Choose one sortie ID. Create and save that task on the device the pilot will use. The supplied files are references for manual entry. [DJI Fly waypoint guide](https://support.dji.com/help/content?customId=en-us03400007343&lang=en&re=US&spaceId=34)
2. Enter the pins in order. Heights are metres above the proposed takeoff point. Set the wide camera to 1×, 4K/30 landscape, gimbal straight down and speed 9 m/s. Set start and stop recording at the pins on the card. Save by sortie ID and revision.
3. Hand the controller to a second person. With the original CSV and KML open, have them read back each pin’s position, height and action from the saved task. On page 4 compare pin count, length, highest commanded height and the two recording pin numbers. Inspect the preview for misplaced pins, curves and return legs. Resolve differences, then have both people sign page 3. Repeat the readback after an edit.
4. Confirm the actual home point and approved operating area in the field. For a different takeoff site, recalculate heights and routes. Set obstacle behavior to Brake. The reference plan calls for return to home on signal loss and at task completion. The pilot must choose and verify the return strategy for that site. The task-end and signal-loss settings alone do not establish clearance.

**E-13 stays on hold.** A modeled return from pin 21 reaches 400.2 ft above ground. Revise and verify the return strategy before release. Document the revision on a new sheet. Check every sortie’s return corridor for both terrain and altitude limits.

## In the field

Complete one copy of page 3 per sortie. Record the pilot’s decision and local time on page 4. Verify access and imaging permission, including any potential capture of neighboring land. Check Worrell Airport 6TS1, private turf runway 14/32. Confirm current traffic before flying near its approaches. Identify a clear landing area and verify visual contact throughout the route.

Agree on footage acceptance with the owner before dispatch. The proposed minimum is 90% usable coverage in each active parcel. Two parcel sections fall short even in the model. Obtain a mapped exception or revise the route and repeat verification. Use the validation clip to check overlap, exposure, focus, white balance and blur. Deliver original video and flight logs under the matching sortie ID.

The [GIS preview](./preview.geojson) includes routes, proposed home points and modeled gaps. The [terrain profile](./terrain-profile.csv) gives distance, ground elevation and planned height along each route. The [mission file](./mission.json) contains the full ordered waypoints, settings and proposed home coordinates.
