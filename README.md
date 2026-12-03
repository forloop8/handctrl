# HANDCTRL — hand-gesture controlled website

Single-file website controlled entirely by hand gestures in front of a webcam.
Everything runs in-browser (MediaPipe hand landmarker), no server, no keys, no video upload.

## Quick start

**Live:** https://hand.velolab.us (Pages project `rinco-handctrl`, also at https://rinco-handctrl.pages.dev)

Local:

```bash
cd ~/hermes-workspace/gesture-site
python3 -m http.server 8763 --bind 127.0.0.1
# open http://localhost:8763  →  click ENABLE CAMERA  →  allow camera
```

Must be served over http(s) (localhost is fine); `file://` blocks ES modules + camera.

## Gestures

| Gesture | Action |
|---|---|
| 👆 point (index finger) | move the air cursor |
| 🤏 quick pinch (thumb+index <0.3 span) | click / toggle under cursor |
| 🤏 pinch held >320 ms | drag any `.dragable` widget (release = drop) |
| ✊ fist, move up/down | scroll page |
| 🖐 open palm, fast horizontal swipe | next / previous section |
| 🖱 mouse | still works — page degrades gracefully |

## Files

- `index.html` — the whole site (HUD, virtual cursor, gesture engine, MediaPipe glue)
- `vendor/` — MediaPipe tasks-vision (JS+WASM) + `hand_landmarker.task` (~7.8MB) + `efficientdet_lite0.tflite` object detector (~13.8MB, COCO 80 classes: apple, cup, cell phone…) — works fully offline; CDN is the fallback if vendor is missing

## Object detection (◉ DETECT)

Toggle the DETECT button on the camera bar: EfficientDet-Lite0 runs on the same
video at ~6-7 Hz, drawing amber boxes with `LABEL xx%` (mirrored to match the
preview). Bounding boxes auto-normalise whether the runtime returns normalized
or pixel coordinates. Toggle off clears the overlay (and keeps the hand
landmarker untouched).

## Engine notes

- Landmarks: pinch ratio = `dist(thumb4,index8)/dist(wrist0,knuckle9)`; pinch ON <0.30, release >0.45 (hysteresis).
- Palm = 4 fingers up AND pinch ratio >0.60; Fist = 0 fingers up AND ratio >0.25.
- Cursor = index fingertip (pinch midpoint while pinched), mirrored x, EMA-smoothed (α=0.35).
- Drag click-then-hold pattern: quick pinch <350ms = click; ≥320ms hold while staying <60px = grab.
- Fist scroll uses knuckle (landmark 9) vertical velocity ×1400, `behavior:"instant"` to bypass CSS smooth-scroll.

## Verification (2026-11-29)

- `node --check` on the extracted module: PASS
- Pure-logic unit tests (synthetic 21-landmark hands): 21/21 — pinch on/off, hysteresis band, fist, palm, no-refire debouncing, statelessness
- Browser integration (synthetic hands via `window.__HANDCTRL` hook): hover ✅, quick-pinch click ✅, fist scroll ✅ (252px down / back to 0), pinch-drag ✅ (widget committed at new position), swipe nav fires correctly (direction + target section)
- Camera-denied fallback: warn banner + RETRY button ✅

## Known limits

- Smooth-scroll animation can't be verified in headless Chrome (it doesn't animate); targeting verified with instant scroll.
- Phone use requires HTTPS (camera API) — e.g. deploy to Cloudflare Pages.
