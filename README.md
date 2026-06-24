# wlk — walk tracker

A live GPS walk tracker that runs entirely in the browser. It records your route
on a map, shows real-time **distance, time and pace**, and saves every walk so you
can review past routes later. No build step, no backend, no account — one HTML file.

## Deploy on GitHub Pages

1. Create a **public** repository and upload `index.html` to the root.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, set **Source: Deploy from a branch**,
   branch **main**, folder **/(root)**, then **Save**.
4. After ~1 minute your app is live at:
   `https://YOUR-USERNAME.github.io/REPO-NAME/`

Open that link in **Chrome or Safari** and allow location access when prompted.

## Why it must be hosted

Geolocation only works in a **secure context** — i.e. `https://` or `localhost`.
Opening the raw `file://` page, or running it inside an embedded/sandboxed frame,
will return *"Location blocked"*. GitHub Pages serves over HTTPS, so GPS works.

## Using it

- **Track** — tap *Start walk*, then *Pause / Resume* and *Finish*. Your route is
  drawn live and recentered as you move.
- **Past walks** — every saved walk with date, duration, pace and distance.
  Tap one to redraw its route (green = start, coral = finish); delete with ×.

## Privacy

Everything stays on your device. Saved walks live in the browser's local storage —
nothing is uploaded, and the repository contains only the app code, never your data.

## Tech

Plain HTML/CSS/JS · [Leaflet](https://leafletjs.com/) for the map ·
[CARTO](https://carto.com/) dark basemap · OpenStreetMap data ·
the browser Geolocation API.
