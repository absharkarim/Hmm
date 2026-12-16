# SK Vision — Reality Quest edition

Phone mixed reality in the browser: camera passthrough, MediaPipe hand tracking, floating YouTube screen, 3D objects, air drawing, and the integrated Orb Hunt mini-game.

## Run on Android (including POCO C55)

1. Host the repository on an HTTPS static host (GitHub Pages works). Camera access requires a secure context.
2. Open the site in Chrome on Android and allow camera permission.
3. Use good lighting and keep your hand visible to the rear camera.
4. Open **Menu → Play → Orb hunt**. Pinch your thumb and index finger together while pointing at a glowing orb to collect it. Touchscreen taps are also supported as a fallback.

## Performance notes

The WebGL pixel ratio is capped and camera capture targets 960×540 to reduce load on mid-range phones. MediaPipe and Three.js are loaded from CDNs, so the first launch needs an internet connection.

## Files

- `index.html` — main mixed-reality app and Orb Hunt game.
- `cast.html` — optional desktop casting helper (not needed for Orb Hunt).
