# GrazeSight

**Precision Livestock Farming for an extensive Romagnola cattle ranch in the Italian Northern Apennines.**

End-to-end operational system for monitoring and forecasting grassland canopy health, based on satellite remote sensing, machine learning with conformal calibration, and a mobile-first Progressive Web App as decision support tool for the rancher.

🔗 **Live app**: [tommasobattistini.github.io/grazesight-pilot](https://tommasobattistini.github.io/grazesight-pilot/)
🔗 **Open data**: [github.com/tommasobattistini/pascoli-data](https://github.com/tommasobattistini/pascoli-data)

---

## The problem

Extensive cattle ranches in mountain regions rotate herds across dozens of pastures throughout the grazing season. The decision of **which pasture to open and when** depends on canopy state, which varies with seasonality, weather and grazing pressure. Traditionally this decision relies on direct visual inspection — not scalable and prone to bias.

GrazeSight integrates satellite data, weather, ML and a topographic knowledge layer to provide **current state** and **1- to 14-day forecasts** of NDVI for each pasture, supporting rotation decisions.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      DATA COLLECTION LAYER                      │
├─────────────────────────────────────────────────────────────────┤
│   Sentinel-2 (NDVI, NDWI) + Sentinel-1 (SAR) + ERA5 + OM        │
│                via Google Earth Engine                          │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│             PROCESSING LAYER  (GitHub Actions, daily)           │
├─────────────────────────────────────────────────────────────────┤
│  • Conformal ML gap-filling v1.2 (XGBoost + conformal margins)  │
│  • Outlier detection with ML imputation                         │
│  • Hybrid forecasting v1.1 (persistence + asymmetric XGBoost)   │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                       INTERFACE LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│         Progressive Web App  (responsive, mobile-first)         │
│      Field state · seasonal chart · 14-day forecast page        │
└─────────────────────────────────────────────────────────────────┘
```

## Technical components

### 1. Data acquisition pipeline

Daily automated workflow that extracts, for each pasture:

- **NDVI / NDWI** from Sentinel-2 with cloud masking
- **SAR coherence (VV, VH)** from Sentinel-1 for gap-filling on cloudy days
- **Temperature and precipitation** from hourly ERA5-Land
- **Open-Meteo Archive fallback** when ERA5 is unavailable
- **Topography** (elevation, slope, aspect) from SRTM

**Stack**: Python, Google Earth Engine API, pandas, requests.

### 2. Conformal ML gap-filling model (v1.2)

XGBoost regressor with split-conformal calibration for NDVI estimation on cloud-covered days, using SAR + weather + NDVI lags + topography as features.

| Metric | Value |
|---|---|
| R² on holdout | 0.594 |
| RMSE | 0.130 |
| Coverage at 90% level | 92.8% |

### 3. Quality control with ML imputation

Automated detection of Sentinel-2 outliers (caused by unmasked clouds, shadows, atmospheric artifacts) using three season-aware criteria, with **ML imputation** of suspicious values. Across 2022-2026 data: 96% of detected outliers are replaced with ML estimates instead of being dropped, preserving time series continuity.

### 4. NDVI forecasting model (v1.1 hybrid)

Hybrid ensemble for 1, 3, 7 and 14-day forecasts:

- **h=1**: pure persistence with calibrated conformal margin
- **h=3, 7, 14**: multi-output XGBoost with asymmetric hyperparameters and 22 engineered features

**Feature engineering**: multiple NDVI lags, trend differences, past and forecast weather, per-field climatology, **accumulated Growing Degree Days**, weather anomalies vs climatology, 30-day NDVI volatility, topography.

**Methodology**:
- Temporal split 60/20/20 (train/calibration/test)
- Target smoothing with Gaussian kernel to reduce observation noise
- Conformal margins recalibrated on the calibration set for true 90% coverage on test
- Exclusion of fields with anomalous dynamics (e.g. cut crop fields) from pooled training

| Horizon | Test MAE | 90% Coverage | vs Persistence Baseline |
|---|---|---|---|
| h=1 day  | 0.043 | 90.4% | (= baseline) |
| h=3 days | 0.052 | 89.9% | **+9.6%** |
| h=7 days | 0.069 | 90.4% | **+18.7%** |
| h=14 days | 0.071 | 89.8% | **+22.9%** |

Trained on ~4,500 real samples (7 pastures × 4 years of history) in Google Colab, deployed as operational model generating daily forecasts.

### 5. Infrastructure as Code

- **GitHub Actions** daily cron workflow (`0 6 * * *`) for acquisition, processing, forecasting and commit
- **Separate public repository** (`pascoli-data`) for open data, automatically propagated from the private repo via PAT
- **Model versioning** with JSON metadata (conformal margins, feature list, test metrics)
- **Robustness**: retry with backoff on GEE calls, multi-source weather fallback, guard rails for invalid date ranges

### 6. Progressive Web App

Mobile-first PWA with:
- Interactive map view (Leaflet) with real-time pasture state
- Field detail with seasonal Chart.js plot
- **Dedicated forecast page** with continuous chart (observed + extended forecast + 90% conformal band)
- Synthetic verdict "Expected vegetation" (Excellent / Good / Watch / Critical)
- Management action history with local field state (`localStorage`)
- Curated typographic identity (DM Serif Display, DM Mono, Syne)

**Stack**: Vanilla HTML/CSS/JavaScript, Chart.js, Leaflet. No framework. Hosted on GitHub Pages.

## Notable methodological decisions

Some design choices worth documenting for their impact on system quality:

- **Exclusion of cut-crop field from pooled training**, with automatic identification through NDVI mean pattern (0.41-0.55 with negative values) and separate low-confidence handling
- **Imputed in lags yes, in targets no**: ML-imputed gap-fill values are accepted as context features but excluded as ground truth during training
- **Honest temporal filtering in the UI**: the forecast page only shows forecasts with `days_in_future > 0` relative to today, avoiding the display of "past forecasts" as real data to the user
- **"Present" reference = latest available observation**, not `today`: forecasts start from the latest known NDVI date (typically 5-7 days ago due to S2 latency), with an explicit `days_in_future` field for each prediction
- **Sentinel-1 ±10-day window** for historical imputation (vs ±2 days for operational estimates), trade-off between accuracy and availability

## Roadmap

- **23 2026**: formal pilot with Romagnola ranchers, field-side validation, structured feedback collection
- **Q3 2026**: extension to management logic "mowing suspends critical state" for annual crops
- **Q4 2026**: v1.4 retraining with complete 2026 data, paper for MDPI Remote Sensing
- **Q1 2027**: blue ocean evaluation (carbon farming monitoring, meat quality, genetic phenotyping)

## Stack summary

**Backend & ML**: Python · XGBoost · scikit-learn · pandas · NumPy · Google Earth Engine · Conformal prediction
**Frontend**: HTML5 · CSS3 · JavaScript ES2020 · Chart.js · Leaflet · Progressive Web App
**Infrastructure**: GitHub Actions · GitHub Pages · joblib · git PAT propagation
**Data sources**: Sentinel-2 L2A · Sentinel-1 GRD · ERA5-Land · Open-Meteo · SRTM · OpenStreetMap

## Context

Project developed by **Tommaso Battistini** as part of a career transition from Retail Allocation Supervisor / Data Scientist toward management of an extensive Romagnola cattle ranch in the Italian Apennines. It is the first pillar of a broader PLF roadmap that also includes NightSight (computer vision for nighttime predator detection) and stereoscopic vision for live weight estimation.

---

*Source code: private repository. Open data and live application: links at the top of this document.*
