# Place risk explorer

An interactive page that shows how high gun-violence risk is in a place, compared with 11,448 areas across 35 U.S. cities.
It is for prevention planning only. It describes places, not people.

Open the tool: https://asatpat2.github.io/place-risk-explorer/

## Run it on your computer

```bash
python3 -m http.server 8061
```

Then open http://localhost:8061. Opening `index.html` directly will not work, because the page loads its data files.

## Files

- `index.html`: the page
- `data.csv`: rank and risk drivers for each area
- `meta.json`: city names, observed rates and funding plans
- `boundaries.json`: city boundaries
- `map/`: neighboring places, main roads and water for each city

Boundaries, roads and water come from the U.S. Census Bureau (TIGERweb). The ranks come from a model that used licensed
Esri data. The licensed values themselves are not included.
