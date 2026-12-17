# AUTONOMOUS X — Intelligent Driving Simulation Platform

AUTONOMOUS X is a browser-based, interactive autonomous-driving simulation prototype built with Three.js and native HTML/CSS/JavaScript.

## Current prototype

- Three-dimensional urban road environment with city blocks, lane markings and an intersection.
- Ego vehicle with orbit/follow camera controls.
- Autonomous pilot, intelligent avoidance and manual-control modes.
- Configurable urban, highway, night and wet-road scenarios.
- Simulated traffic and dynamically spawned obstacles.
- Toggleable LiDAR visualization, perception overlays, planned trajectory, lane markings and sensor coverage.
- Live telemetry, safety state, event log and velocity history.
- Responsive control panels for desktop and mobile.

## Run locally

This is a static ES-module application. Serve the repository directory with any local HTTP server (opening the HTML file directly may block module imports).

For example:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080/autonomous-x/`.

## Technology

- Three.js 0.160.0 (CDN ES modules)
- OrbitControls
- Native JavaScript, HTML and CSS
- No build step, backend, account, or paid API required

## Important scope note

This is a visual research/education simulation. Sensor returns, perception states, traffic behavior and vehicle dynamics are simulated and are not validated physical models. It must not be used to control a real vehicle.

## Roadmap

1. Replace simplified kinematics with a documented bicycle-model vehicle dynamics layer.
2. Add deterministic scenario playback and repeatable benchmark runs.
3. Implement grid-based occupancy mapping and A*/Hybrid-A* route planning.
4. Add configurable sensor noise, occlusion and perception confidence.
5. Export run summaries and benchmark metrics (collision rate, route completion, time-to-collision, comfort).
6. Add scenario editor, keyboard steering UI and automated regression checks.
