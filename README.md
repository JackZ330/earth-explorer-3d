# Earth Explorer 3D · v5.0

A responsive, interactive 3D globe exploration experience built with Three.js.

## Live deployment

- Production (Vercel): https://earth-explorer-3d-blue.vercel.app
- Deployment URL: https://earth-explorer-3d-e1vpb777x-jackz330.vercel.app
- Platform: Vercel (Hobby plan), framework preset **Other** (pure static site), branch `main`; every push to `main` triggers a new production deployment.
- Project: `earth-explorer-3d` under the `jackz330` account. First production deployment is Ready on commit `7a19c68`.
- Note: `*.vercel.app` domains may be unreachable on some mainland China networks. If the page cannot be opened, bind a custom domain in Vercel Domains settings, or run the project locally as described below.

## Features

- Interactive 3D Earth: drag to rotate and scroll/pinch to zoom.
- Searchable featured cities with latitude and longitude telemetry.
- Animated city markers, cloud layer, atmospheric glow and star field.
- Optional latitude/longitude grid and global route arcs.
- Display controls for rotation, clouds, atmosphere, markers, grid and routes.
- Responsive dark sci-fi interface for desktop and mobile.

## Run locally

This project uses ES modules and loads Three.js from jsDelivr. Run it through a local web server (do not open the HTML directly as a file).

```bash
python -m http.server 8000
```

Then visit http://localhost:8000 in your browser.

## Tech

- HTML, CSS, JavaScript
- Three.js 0.160.0
- OrbitControls

## Notes

The globe texture and cloud layer are generated procedurally in the browser. An internet connection is required to load the Three.js modules from the CDN.
