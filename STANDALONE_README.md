# Intel Terminal 1000

Geospatial intelligence dashboard with RSS feed aggregation and visualization.

**This is a standalone fork of the original AI-tools repository.**

## Features
- RSS feed aggregation
- Geospatial data visualization
- API-driven architecture
- FastAPI backend
- Web-based frontend

## Quick Start

### Local Development
```bash
# Backend
cd backend
pip install -r requirements.txt
python run.py

# Frontend (new terminal)
cd frontend
python -m http.server 3000
```

## API Endpoints
- `/api/stats` - Statistics
- `/api/articles` - Feed articles
- `/api/map/heatmap` - Heatmap data

## Notes
Intel Terminal 3000 is the newer version with more data sources. This version is here for reference/reuse.
