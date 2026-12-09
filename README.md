# EcoParallax: Prototype

> **Status: PROTOTYPE (v0.1)**, Tatweer Hackathon, Environment track. Uses synthetic demo data.

EcoParallax is an AI-powered biodiversity monitoring platform for solar PV development in **Al Dhafra, Abu Dhabi**. It turns camera-trap, drone and field observations into a live map of threatened species and sensitive habitat. Solar developers can then see where to avoid building and when to schedule works, and environmental authorities can track wildlife before, during and after construction.

This repository is the **interactive web prototype**. The headless engine (Python: species ID, analytics, REST API, tests) lives in the main EcoParallax repository.

## Try it

- **Online:** turn on GitHub Pages (*Settings → Pages → Deploy from a branch → `main` / root*) and open `https://<varsha-m2006>.github.io/<EcoParallax-Prototype>/`.
- **Locally:** open `index.html` in a browser. There is no build step and no server.

## What to try

1. **Map:** click a red or orange cell to see the species detected, verified counts, photos, GPS, last sighting, conservation status, habitat and *why* the cell got its risk level.
2. **Role switch:** compare *Solar developer* (sensitive species generalised to 10 km cells) with *Environmental authority* (exact locations, plus the verification queue).
3. **AI identify:** upload a wildlife or plant photo. GPS and date are read from the photo, and detections below 0.90 confidence go to **Verify**.
4. **PV planning:** draw a solar block or road, or import GeoJSON, to get a conflict report, a recommendation and a **breeding-season construction calendar**.
5. **History:** detection rates before, during and after construction, inside vs outside the impact zone.
6. **Under panels:** paired camera traps test whether wildlife uses panel shade as heat shelter.
7. **Start live feed:** simulated detections arrive every 4 s and raise **alerts** when a protected species appears near a layout.

## Prototype limitations

- All observations, risk zones, PV layouts and the map outline are **synthetic / schematic**, not survey results.
- AI identification needs the EcoParallax engine API: set its address in `js/config.js`. Without it the prototype shows clearly labelled simulated results.
- Data lives in the browser only (no accounts or database yet).
- Conservation statuses should be verified against the IUCN Red List and EAD.

## Files

| File | Role |
|---|---|
| `index.html` | page layout |
| `css/app.css` | styling (colour variables at the top) |
| `js/config.js` | settings: engine API address for real AI identification |
| `js/species.js` | species catalogue |
| `js/geo.js` | schematic basemap, habitat classifier, geometry |
| `js/data.js` | seeded synthetic data and live-feed simulator |
| `js/analysis.js` | counts, population estimates, risk scoring, PV conflicts, calendar, history, panel study, alerts |
| `js/ai.js` | species identification, image handling, EXIF reader |
| `js/app.js` | map and UI wiring |
| `js/leaflet.js`, `css/leaflet.css` | Leaflet 1.9.4 map library (BSD-2-Clause) |
