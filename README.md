# Meteor Impact Simulator (v12)

Navy-themed desktop Tkinter app: meteor impact energy, visual crater, 81-city casualty table, seismic rings, and a needs planner.

This is the English UI build (no deflector). Bundle it with `meteor_app.spec` / PyInstaller when you need a standalone `.exe`.

## Run from source

```bash
python -m venv .venv
pip install -r requirements.txt
python meteor_v12.py
```

Pillow is optional (Turkey background on the seismic map).

## NASA presets

```bash
python neo_fetch.py
python neo_fetch.py --api-key YOUR_KEY --start 2026-09-07 --end 2026-09-10
```

Dates default to today … today+3 (NeoWs max span is 7 days). Set `NASA_API_KEY` instead of putting a key in the script. Then **Load NASA CSV** in the app. Type in **Filter presets** to narrow a long NASA list.

## Using the app

- **IMPACT** fills the city table. Click a column heading to sort; **Export table (CSV)** saves it.
- **Seismic Map**: drag to pan, wheel to zoom, click a city to draw rings. A drag does not count as a city click.
- **Needs Planner** → **Save CSV** for logistics per city.
- **HOW DOES IT ALL WORK?** explains the demo formulas.

`resource_path()` looks next to the `.py` file, the frozen executable, and the PyInstaller bundle so `neo_feed.csv` and map GIFs still load after packaging.
