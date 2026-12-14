# 🏗️ BuildWise AI

### From Empty Land to Intelligent Buildings

**AI-Powered Construction Site Intelligence, Generative Building Design & 3D Construction Planning Platform**

## Project Overview

BuildWise AI is an AI-powered construction planning platform designed to simplify preliminary site analysis, building design, cost estimation, and construction planning.

It integrates geospatial analysis, soil assessment, drainage screening, parametric 3D building generation, and regulatory checklist review into a unified platform.

## Key Features

1. **Soil Analysis** – Analyzes soil parameters and uploaded soil reports.
2. **Location Intelligence** – Provides site context and nearby infrastructure information.
3. **Drainage Analysis** – Performs preliminary slope and drainage screening.
4. **3D Building Generation** – Generates interactive conceptual building models.
5. **Design Comparison** – Compares alternative building designs.
6. **Cost Estimation** – Generates indicative construction cost estimates.
7. **Compliance Assistant** – Reviews regulatory requirements through checklists.
8. **Planning Reports** – Generates downloadable project planning reports.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Python, FastAPI |
| Database | SQLite, SQL |
| 3D Visualization | Three.js |
| Maps | Leaflet, OpenStreetMap |
| Machine Learning | Scikit-learn |
| API | REST API |

## Project Structure

```text
BuildWise-AI/
├── backend/
│   ├── api/
│   ├── engines/
│   ├── models/
│   ├── tests/
│   ├── main.py
│   └── db.py
├── database/
│   └── schema.sql
├── frontend/
│   ├── index.html
│   └── src/
├── sample_data/
│   └── sample_soil_report.json
├── run_server.py
└── README.md
```

## Installation and Setup

### Prerequisites
- Python 3.12
- Git
- Web browser

### Run the Application

1. Clone the repository:

```bash
git clone https://github.com/Lahari2201/BuildWise-AI.git
```

2. Navigate into the project:

```bash
cd BuildWise-AI
```

3. Install the required dependencies using your project's requirements file, if available:

```bash
pip install -r requirements.txt
```

4. Start the application:

```bash
python run_server.py
```

5. Open the application in your browser:

```text
http://127.0.0.1:8000
```

## API Documentation

If the FastAPI server is running, access:

```text
http://127.0.0.1:8000/docs
```

## Project Limitations

- Soil predictions are preliminary and require professional geotechnical verification.
- Generated 3D models are conceptual, not construction-ready drawings.
- Cost estimates are indicative and may vary according to location and material prices.
- Structural design and regulatory compliance require qualified professional review.

## Future Enhancements

- Advanced AI-based soil prediction.
- Generative architectural design.
- BIM integration.
- Improved construction progress monitoring.
- Advanced cost prediction.
- AI-powered document analysis.

## Disclaimer

BuildWise AI is intended for preliminary construction planning and decision support. It does not replace professional engineering assessments, approved architectural drawings, or statutory approvals.

## Author

Developed as an AI-powered construction planning project.