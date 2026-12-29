# AirString-AR-Immersive-Guitar
ADVANCED HAND TRACKING AirString AI – Gesture-Controlled Immersive AR Musical Instrument


[Play AirString AI](https://airstring.sudarshanailabs.workers.dev/) · Sudarshan AI Labs

## Run locally

Run `python3 -m http.server 8000` in the repository root and open http://localhost:8000. No build step is needed. Use HTTPS for camera access on a phone.

## Play

- **Start Playing** activates audio and requests camera access. Pinch, move sideways to pick a note, then release. Sweep across the strings to strum.
- **Studio** controls the instrument, scale, theme, effects and dual-hand mode.
- **Touch** lets you drag and release without a camera.
- **Spatial AR** requires immersive WebXR. Surface placement, anchors, depth sensing and hand input depend on device support. Camera mode uses a screen overlay.

## Privacy and hosting

Hand tracking runs locally. Camera mode downloads MediaPipe Tasks Vision 0.10.14 from jsDelivr and a hand landmark model from Google Storage. Recording captures the canvas, including visible camera footage, and synthesized audio where supported.

The app is contained in `index.html`. Any HTTPS static host can serve it. The live Cloudflare Worker is deployed separately.
