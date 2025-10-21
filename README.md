# AirLyze
```markdown
# AirLyze — Prototype Scaffold

This repository contains a minimal end-to-end prototype for AirLyze:
- A backend FastAPI app that detects SpO2 desaturation events (rule-based).
- A Streamlit frontend to upload or simulate SpO2 CSV data, visualize it, and run detection locally.
- A SpO2 simulator script for development and UI testing.

Goals
- Let the team run a full local demo using simulated or public CSV SpO2 data (no live subjects).
- Provide a foundation for replacing the rule-based detector with ML models later.

Quick start (local)
1. Clone the repo.
2. Create and activate a virtual environment (python3.9+).
   - python -m venv venv
   - source venv/bin/activate  # Linux/macOS
   - venv\Scripts\activate     # Windows
3. Install dependencies:
   - pip install -r requirements.txt
4. Start the FastAPI backend:
   - uvicorn backend.main:app --reload --port 8000
5. In a second terminal, run the Streamlit UI:
   - streamlit run frontend/streamlit_app.py
6. Open the Streamlit UI in your browser (Streamlit will display the URL, usually http://localhost:8501).

Repository structure
- backend/
  - main.py          # FastAPI app and endpoints
  - model.py         # Rule-based desaturation detector
- frontend/
  - streamlit_app.py # Streamlit UI to upload/simulate and call local model
- simulate_spo2.py   # Generates simulated SpO2 CSVs for testing
- requirements.txt
- .gitignore

How the detector works (MVP)
- A simple rule-based algorithm: identifies contiguous regions where SpO2 < threshold (default 92%) for at least min_duration seconds (default 10s).
- The API supports CSV uploads (timestamp, spo2 columns) or JSON time series.
