# LIVING ASCII PORTRAIT — SRIJA

A self-contained, interactive Living ASCII Portrait web experience built from `source.png` (transparent backgroundless PNG) and `portrait-data.js`.

## Files Included

- `index.html` — Entry point loading the full-screen canvas and scripts.
- `styles.css` — Full-viewport `#000000` canvas styling.
- `wallpaper.js` — Real-time 60 FPS ASCII engine with top-to-bottom materialization, continuous flowing hair waves, natural blinking & cursor-tracking eyes, subtle breathing, and interactive cursor ripple physics.
- `portrait-data.js` — Pre-computed ASCII luminance, region masks, eye geometry, and hair-strand metadata generated from `source.png`.
- `source.png` — Clean backgroundless (transparent) PNG cutout of `SRIJA-HiRes.jpg`.

## How to Run

1. Extract this ZIP archive into a folder.
2. Open the folder in VS Code and launch `index.html` with **Live Server** (or open `index.html` directly in any modern browser).
3. Move your mouse or tap/drag across the portrait to interact with the ASCII particles and eye gaze.
