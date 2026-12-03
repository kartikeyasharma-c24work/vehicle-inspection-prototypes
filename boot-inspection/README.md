# Boot area inspection mockup

Interactive CARS24-style boot inspection flow prototype. This lives as a separate project inside the vehicle inspection prototypes repository.

## Run it

- Open [`index.html`](index.html) directly, or use the GitHub Pages route: [Boot inspection mockup](https://kartikeyasharma-c24work.github.io/vehicle-inspection-prototypes/boot-inspection/).
- Begin with the spare availability question. No photo is requested at that step.
- Continue through tyre tread measurement, the automatic torch inspection, full boot seal removal, issue evidence, and refit.
- During the 15-second demo sweep, **Add issue** pauses the timer until the form is saved or closed.
- If the seal cannot be removed safely, select **Could not remove safely**, enter the affected part and reason, and continue. The incomplete result appears at the final review during the current page session. Revisit the seal step to change it.

## Prototype scope

This is a visual interaction mockup. Torch and camera actions are simulated; it does not access device hardware or store inspection records. The standard path is laid out for a five-minute target that requires field validation. The incomplete result and issue cards are temporary demo state and disappear on reload; they are not an inspection record.


## Practical review — field validation needed

- **Access and vehicle variation:** Spare locations, fastening, covers and mobility kits vary. Some vehicles have no spare. Confirm the correct vehicle-specific access and handling before removal; never force a stuck part. A spare that cannot be safely removed or measured needs an explicit incomplete path (not yet implemented).
- **Seal:** Full removal and refitting may differ by vehicle and seal condition. Check with a trained inspector or mechanic that the seal can be released without damage. Record the affected area as not checked if it cannot be released safely; refit any portion removed.
- **Tread and evidence:** Confirm the gauge is available, the groove and measurement point are appropriate, and the reading is legible. Close and wider images should show the finding and location. This mockup does not capture, validate or store them.
- **Time and completion:** Test the full sequence and safe refit on representative vehicles with CJs. Fifteen seconds and five minutes are design targets, not proof of coverage or field timings. The demo does not verify refitting.
