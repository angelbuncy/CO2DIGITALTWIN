# CO₂ Digital Twin

A React-based urban CO₂ simulation platform that models real-time emission dispersion across a 3D city grid, with live intervention tracking and atmospheric physics controls.

---

## Overview

CO₂ Digital Twin lets you visualize, simulate, and test carbon capture interventions on a virtual city. It ingests emission source data, runs a Gaussian dispersion model across a spatial grid, and renders the results in an interactive 3D view alongside analytics and a heatmap overlay.

---

## Features

- **3D City Visualization** — Three.js-powered city grid with emission sources color-coded by rate
- **Heatmap Overlay** — Spatial CO₂ concentration heatmap driven by the dispersion model
- **Gaussian Dispersion Model** — Pasquill-Gifford stability classes (A–F) with configurable wind speed
- **Intervention Panel** — Add carbon capture interventions and see their real-time effect on net emissions
- **Live Analytics Dashboard** — Total emissions, total capture, and net emission stats updated live

---

## Architecture

```
CO2DIGITALTWIN/
├── public/
│   └── emission_sources_data.csv    # Emission source dataset
└── src/
    ├── App.js                        # Root component — tab routing, state, simulation controls
    ├── components/
    │   ├── CityVisualization3D.js    # Three.js 3D city renderer
    │   ├── Dashboard.js              # Analytics panel
    │   ├── HeatmapOverlay.js         # Concentration heatmap
    │   └── InterventionPanel.js      # Add and manage capture interventions
    └── models/
        ├── EmissionModel.js          # Total emission rate calculation
        ├── DispersionModel.js        # Gaussian plume dispersion grid
        └── CaptureModel.js           # Carbon capture calculation
```

---

## Simulation Controls

| Parameter | Description |
|-----------|-------------|
| **Wind Speed** | 0.1 – 20 m/s — affects plume spread |
| **Atmospheric Stability** | Pasquill-Gifford classes A (very unstable) to F (stable) |

---

## Quick Start

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000)

---

## Dependencies

```
react
papaparse         # CSV parsing for emission source data
three.js          # 3D city visualization
```
