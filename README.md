# Door inspection prototype

A mobile-friendly prototype for capturing a door photo, marking and labelling visible issues, and capturing a close-up for every marked issue. It is a concept for a team review, not production inspection software.

## How to use

1. Serve the repository root over HTTPS and open it on a phone.
2. Select No, start the rear camera, and enable the phone level.
3. Frame the door and take the photo when the level is green. The separate simulated level control can be used to demonstrate the flow if motion sensors are unavailable.
4. Add a circle, drag to position it, pinch to resize it, and choose an issue label.
5. Take a separate close-up of each labelled issue, then select Save and move next.
6. Download the door and close-up images before leaving the page.

## Prototype limitations

- Camera and motion access require browser permissions and a secure HTTPS origin on a phone.
- The level estimates phone tilt relative to gravity using device motion; thresholds are experimental, and level does not establish that the phone is parallel to the door.
- Images and annotations exist only in browser memory. The save screen provides individual image downloads; it does not save records to a server or export annotation positions.
- Device camera selection, motion sensing, touch gestures and downloading require validation on the target iPhone and browsers.
- `door.png` is a generated sample image for the initial screen. No company data or actual inspection photographs are included.

## Local development

Run any static HTTP server from this folder. `localhost` may support camera permissions for development; access from an iPhone needs an HTTPS site or another secure context supported by the phone.
