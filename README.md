# Panama Administrative Divisions / Panamá



## Overview

| Item | Details |
|------|---------|
| Province | 13 |
| District | 76 |
| Corregimiento | 594 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-06-25 |
| Website | [openadmindata.org/pa](https://openadmindata.org/pa/) |
| API | [openadmindata.org/api/pa](https://openadmindata.org/api/pa/) |

## Browse by Province

| # | Province | Districts | Corregimientos | Link |
|---|----|----|----|------|
| 1 | Bocas del Toro | 3 | 15 | [Browse](divisions/bocas-del-toro-pa01/) |
| 2 | Chiriquí (Chiriqui) | 13 | 91 | [Browse](divisions/chiriqui-pa02/) |
| 3 | Coclé (Cocle) | 6 | 42 | [Browse](divisions/cocle-pa03/) |
| 4 | Colón (Colon) | 5 | 40 | [Browse](divisions/colon-pa04/) |
| 5 | Darién (Darien) | 2 | 25 | [Browse](divisions/darien-pa05/) |
| 6 | Emberá (Embera) | 2 | 5 | [Browse](divisions/embera-pa06/) |
| 7 | Herrera | 7 | 45 | [Browse](divisions/herrera-pa07/) |
| 8 | Kuna Yala | 1 | 4 | [Browse](divisions/kuna-yala-pa08/) |
| 9 | Los Santos | 7 | 79 | [Browse](divisions/los-santos-pa09/) |
| 10 | Ngöbe Buglé (Ngobe Bugle) | 7 | 57 | [Browse](divisions/ngobe-bugle-pa10/) |
| 11 | Panamá Oeste (Panama Oeste) | 5 | 57 | [Browse](divisions/panama-oeste-pa11/) |
| 12 | Panamá (Panama) | 6 | 50 | [Browse](divisions/panama-pa12/) |
| 13 | Veraguas | 12 | 84 | [Browse](divisions/veraguas-pa13/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-province.json](data/all-province.json) | JSON | All 13 province records |
| [all-district.json](data/all-district.json) | JSON | All 76 district records |
| [all-corregimiento.json](data/all-corregimiento.json) | JSON | All 594 corregimiento records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-2 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-province.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['district']} districts")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-province.json", "utf-8"));
console.log(`Total: ${data.length} provinces`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=province, 2=district, 3=corregimiento |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{province-slug}/
divisions/{province-slug}/{district-slug}/
```

Corregimientos are listed inline in each district's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-province links
- [Per-province data](docs/llms-full/) — Full data by province

## Citation

```
Panama Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/panama-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
