# metro-doppler — Agent Guide

Client-first static web app for raw acoustic capture, Web Worker STFT spectrogram, and Barcelona TMB Metro GTFS proximity radar (GitHub Pages + optional local `server.py`).

## Key Paths
- `index.html`, `static/index.html`, `static/style.css` — entry & layout
- `static/stft_worker.js` — parallel Web Worker STFT spectrogram engine
- `static/js/{main.js,state.js,audio.js,spectrogram.js,proximity.js,map.js,export.js}` — app modules
- `static/tmb_metro.geojson` — TMB lines/stations dataset
- `server.py`, `requirements.txt` — optional local server
- `.github/workflows/pages.yml` — GitHub Pages deployment

## Skip (`.rgignore`d)
- `static/vendor/` (`leaflet.js` 144 KB, `jszip.min.js` 95 KB, `fft.js`), `docs/images/`, `CONVERSATION.md`.

## Verify
- Local/Termux syntax: `node --check static/stft_worker.js static/js/*.js && python3 -m py_compile server.py`

## Guardrails
- Keep GitHub Pages static mode working with zero backend dependency.
- Never modify vendored files under `static/vendor/`.
