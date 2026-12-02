# Exterior inspection prototype

Demonstration of a part-specific framing guide, a full-part photo, a simple issue list and an individual close-up for each issue. It includes the bonnet, boot lid, four doors, fenders, rear quarter panels, front and rear bumpers and roof. The demo selector is for testing: in the intended CJ app, the current inspection part would be supplied by the inspection flow.

## How to use

1. Select a part in this demo and choose No when an issue is visible. The camera and level initialize as the capture screen opens.
2. Use the current part's framing guide, position the rear camera toward the surface and capture when the level is green. Capture safely; never climb onto a vehicle.
3. Tap Add issue, choose Scratch, Dent, Rust, Paint damage, Crack or Other visible issue, and take its close photo. Repeat for additional issues.
4. Select Save and move next and download the part photo, close-up photos and issue-label file before leaving.

## Prototype limitations

- Stencils are illustrative, generic outlines; they do not identify a part or verify fit, coverage, camera distance or parallel alignment. Real vehicle/model validation and calibration are required.
- Level estimates phone tilt relative to gravity. The bonnet and roof use a flat-phone reference; other parts use an upright-phone reference. Neither proves alignment with the actual panel, especially on sloped or curved surfaces.
- Browser or operating-system camera and motion permissions may appear despite there being no separate start buttons. The torch is requested automatically only when supported.
- The demo processes one part at a time and keeps results in browser memory. It does not submit or permanently store inspection records. Its Yes branch does not capture a photo. An unable-to-check path must be designed for the native app.
- The level simulator is for demonstration only. The gate image is a generic example, not a picture of the selected part. Test device camera, level and torch behavior on the target iPhone.

## Boot area inspection

A separate guided mockup covers spare availability, tread-depth evidence, the 15-second torch sweep, complete rubber seal removal, issue proof photos, and refitting the spare.

- [Run the boot inspection mockup](https://kartikeyasharma-c24work.github.io/vehicle-inspection-prototypes/boot-inspection/)
- [Source and instructions](boot-inspection/README.md)
