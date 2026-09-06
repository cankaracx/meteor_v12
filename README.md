# Meteor Impact Simulator (v12)

Desktop (Tkinter) classroom tool for exploring asteroid-impact scenarios over Turkey. Navy/black English UI with an in-app **How it works** window. Demonstration model only — not a scientific forecast.

## What it does

1. Enter meteor diameter (m), velocity (km/s), and density (kg/m³), or pick a preset (historic events plus NASA NEOs from `neo_feed.csv`).
2. **IMPACT** estimates kinetic energy (Mt TNT), a demo-scale crater, Hiroshima equivalent, and a damage label.
3. Fills an 81-province table with estimated casualties, **sorted by severity** (highest first) and capped by population.
4. **Seismic Map** — Turkey map with damage rings. Pan does not accidentally select a city; click a city to draw rings.
5. **Needs Planner** — water, tents, medkits, and other supplies over N days, with **Export CSV**.

Open **How it works** in the app for the formulas and their limits.

## Run

Python 3.10+ with Tkinter.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python meteor_v12.py
```

Files in this folder:

- `neo_feed.csv` — sample NASA near-Earth object presets
- `turkey_map.gif` — Seismic Map background (optional; a grid is used if missing)

## Refresh NASA asteroid data

Get a free key at [api.nasa.gov](https://api.nasa.gov). The feed endpoint accepts at most a 7-day window.

```bash
export NASA_API_KEY=your_key
# optional: NEO_START=2026-09-06 NEO_END=2026-09-09
python neo_fetch.py
```

Then use **Load NASA CSV** in the app. Without `NASA_API_KEY` the script uses `DEMO_KEY` (rate-limited).

## Build a Windows exe

```bash
pip install pyinstaller
pyinstaller meteor_app.spec
```

`resource_path()` resolves files next to the script in development and from the PyInstaller bundle when frozen.

## Requirements

- `requests` — NASA fetch script
- `pillow` — map image in Seismic Map
- `tkinter` — standard library
