# U.S. Irrigation Dashboard (Large Map + Crop-Specific ML Yield)

This version of the national irrigation dashboard adds **crop-specific machine-learning models** on top of the
ET-based irrigation engine.

## What is new in this version?

- You can still:
  - Run the irrigation engine for any state / crop combination.
  - Use a **demo RandomForest model** trained on synthetic data (fallback).
- But you can now:
  - Train a **global ML model** (one model for all crops combined), or
  - Train **crop-specific ML models** (one model per crop name in your dataset).

### Crop-specific models

On Tab **"5. Train ML model from your data"** you can:

1. Upload a trial-data CSV with:
   - Total ETc (mm)
   - Cumulative ET deficit (mm)
   - Total irrigation (mm)
   - TAW (mm)
   - Potential yield (kg/ha)
   - Observed yield (kg/ha)
   - Optionally: a crop column (e.g., "crop" or "crop_name")
2. Choose **"Crop-specific models (one per crop)"**.
3. Map the numeric columns to ETc, deficit, irrigation, TAW, potential yield, and observed yield.
4. Select which column contains the crop identifier.
5. Click **"Train ML model from this data"**.

For each crop value with at least 10 rows:

- A **RandomForestRegressor** is trained.
- An in-sample R² is computed and reported.
- The model is stored in `st.session_state["custom_ml_models"][crop_name]`.

When you run a simulation:

- If there is a crop-specific model for the selected crop, it is used.
- Otherwise, if a global model exists, that is used.
- If neither exists, the demo model (synthetic) is used.

You can reset back to the demo model via **"Reset to demo ML model"** in the training tab.

## Other features (same as previous ML version)

- 50 U.S. states + D.C. with default centroids, editable to any GPS location.
- Large map with compact summary panel.
- Crop set: maize (grain/silage), sorghum, soybean, wheat, alfalfa, cotton, rice, potato, vegetables, pasture.
- Climate options: Open-Meteo, synthetic ET₀ pattern, or uploaded daily climate CSV.
- Irrigation systems: pivot, sprinkler, surface, drip.
- Irrigation strategies: full, moderate deficit, severe deficit.
- Optional SSURGO soil lookup (beta) using NRCS SDA.
- Tabs:
  1. Weather & ET summary
  2. Scenario results (irrigation, ET, ML yield)
  3. Daily schedule & soil water balance
  4. ML training from your data (global or crop-specific)

## Installation

```bash
pip install -r requirements.txt
streamlit run app.py
```

