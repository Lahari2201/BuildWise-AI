# 🏗️ BuildWise AI

### From Empty Land to Intelligent Buildings

**AI-Powered Construction Site Intelligence, Generative Building Design & 3D Construction Planning Platform (Vertical Slice MVP)**

> **Implementation status:** This workspace contains the working vertical-slice MVP of BuildWise AI: interactive map-based site selection, soil & terrain/drainage screening, parametric 3D building generation (Three.js), multi-design comparison, indicative BOQ cost estimation, regulatory checklist review, and downloadable planning reports. Predictions, cost figures, and 3D concepts are preliminary planning aids only and require qualified geotechnical, structural, and legal verification.

---

## Implemented MVP Architecture

```text
construction/
├── backend/
│   ├── main.py                  # FastAPI entry point + static frontend server
│   ├── db.py                    # SQLite persistence layer
│   ├── models/
│   │   └── schemas.py           # Pydantic request/response contracts
│   ├── engines/
│   │   ├── soil_engine.py       # Soil parameter & report parser + scikit-learn classifier
│   │   ├── location_engine.py   # Site context, road/utility access & growth indicators
│   │   ├── drainage_engine.py   # Slope, runoff & rainwater-harvesting screening
│   │   ├── design_engine.py     # Parametric layout, structural grid, 3D geometry & variants
│   │   ├── cost_engine.py       # Indicative BOQ & cost estimation engine
│   │   ├── compliance_engine.py # Setback, FAR/FSI, parking & document checklist
│   │   └── report_engine.py     # Unified HTML & Markdown planning report generator
│   └── tests/
│       └── test_api.py          # End-to-end API & engine test suite
├── frontend/
│   ├── index.html               # Single-page app shell (React 18 + Three.js + Leaflet)
│   └── src/
│       ├── App.js               # Main studio & dashboard orchestration
│       ├── services/api.js      # Typed API client for FastAPI endpoints
│       ├── maps/SiteMap.js      # Interactive Leaflet OpenStreetMap site & plot picker
│       ├── threeD/BuildingViewer.js # Three.js parametric 3D building, terrain & utilities
│       └── components/          # Panels for Site, Analysis, Cost, Compliance & Report
├── database/
│   └── schema.sql               # Relational schema (SQLite / PostgreSQL-ready)
├── sample_data/
│   └── sample_soil_report.json  # Sample geotechnical upload payload
└── README.md
```

---

## Quick Start (Python 3.12)

### 1. Run Backend + Web App
From **any** directory (or inside `c:\Users\koush\Downloads\construction`):

```powershell
C:\Users\koush\AppData\Local\Programs\Python\Python312\python.exe c:\Users\koush\Downloads\construction\run_server.py
```

Or with `uvicorn` directly:

```powershell
cd c:\Users\koush\Downloads\construction
C:\Users\koush\AppData\Local\Programs\Python\Python312\python.exe -m uvicorn backend.main:app --reload --port 8000
```

Then open:
- **BuildWise AI Studio:** http://127.0.0.1:8000
- **Interactive API Docs:** http://127.0.0.1:8000/docs

### 2. Run Automated Tests

```powershell
C:\Users\koush\AppData\Local\Programs\Python\Python312\python.exe -m unittest discover -s backend/tests -v
```

---

## Implemented API Endpoints

| Endpoint | Function |
|---|---|
| `GET /api/health` | Health & engine status |
| `POST /api/sites` | Create a site & project record |
| `GET /api/sites` | List saved sites |
| `POST /api/sites/analyze` | Run soil, location, drainage & suitability screening |
| `POST /api/soil/upload` | Upload/parse soil report (`.json`, `.csv`, `.txt`) |
| `GET /api/site/suitability` | Retrieve latest suitability summary for a site |
| `POST /api/design/generate` | Generate residential/commercial/mixed-use design options |
| `POST /api/model/generate` | Generate parametric 3D geometry & floor plans |
| `PUT /api/model/update` | Update live building parameters & regenerate 3D geometry |
| `POST /api/cost/estimate` | Compute indicative BOQ & construction cost estimate |
| `POST /api/legal/analyze` | Evaluate setbacks, FSI/FAR, parking & compliance checklist |
| `GET /api/reports/final` | Generate downloadable planning report (`json`, `md`, `html`) |

---

## Important Engineering Limitations

- Regional or default soil estimates **cannot** replace a site-specific geotechnical investigation.
- Parametric 3D models are conceptual planning tools, **not** construction-ready drawings.
- Structural member sizing, foundation depth, drainage design, and code compliance **must** be verified by licensed civil/structural engineers and local authorities.
