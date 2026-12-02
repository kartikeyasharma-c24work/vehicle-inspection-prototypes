# Door inspection prototype

A mobile-friendly demonstration for taking a full door photo, selecting visible issue labels, and capturing a close-up for each issue. No annotation or pinch gestures are used.

## How to use

1. Choose No if a visible issue is present. The rear camera and level initialize as the camera screen opens.
2. Hold the phone upright and face the door directly. Frame the whole door; take the photo when the level is green.
3. Tap Add issue, choose Scratch, Dent, Rust, Paint damage, Crack, or Other visible issue, and take its close-up photo.
4. Repeat for each issue, then select Save and move next. Download the full door image, issue close-ups and issue-label file before leaving.

## Prototype limitations

- This browser demonstration may require browser or operating-system camera and motion permissions. A native CJ app can handle permissions through its existing setup.
- Phone level measures tilt relative to gravity; it does not prove that the camera is parallel to the door. Thresholds and camera behavior require validation on the target iPhone.
- The torch is requested automatically when the browser and device expose torch control. Availability is not guaranteed.
- The prototype handles one door and keeps results in browser memory. It does not submit or permanently store inspection records. The Yes branch records no visible issue but does not capture a door photo.
- The separate simulated-level control is for demonstrations only and is not a real sensor reading. The sample door image is generated and contains no company inspection data.
