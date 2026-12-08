# ElManar v3.0 — Multi-Algorithm Distribution Feeder & PV Plant Design Suite

**ElManar v3.0** is an offline-first Windows desktop engineering application (Electron + React/TypeScript/ECharts/Three.js + FastAPI/Python) built for **distribution network power-flow analysis**, **multi-algorithm Solar PV & Shunt Capacitor (SC) optimization**, **post-optimization 24-hour QSTS verification**, **auto-inferred interactive Single-Line Diagrams (SLD)**, **PVsyst-style PV plant design with real-time 3D WebGL modeling**, **ETAP cross-validation**, and **unified IEEE academic reporting**.

Developed as an Electrical Power Engineering Graduation Project anchored on the **48-Bus, 11 kV, 50 Hz Banha–Met Kanana feeder (`RealFeeder_GP`)** and verified across **100 standard IEEE/MATPOWER/CIGRE/UKGDS benchmark grids** and **30 published global PV plants**.

---

## Key Capabilities

### 1. Exact Power-Flow Engines (`BFS` + `Sparse Polar AC Newton-Raphson`)
- **Backward/Forward Sweep (BFS)** for radial feeders and **Sparse Polar AC Newton-Raphson** for looped, meshed, multi-island, PV-generator (`Q_max`/`Q_min` clamping), 2-winding/3-winding transformer, and SVC-regulated networks.
- **Exact Solver Parity**: `BFS` vs. `Newton-Raphson` agreement `< 1e-11 p.u.` with `0.00e+00` active/reactive power-balance residuals across verified benchmark grids.
- **100 Verified Standard Benchmark Networks** built in for instant offline analysis, alongside custom **ETAP Complete Report (`.pdf`)**, **Excel (`.xlsx` / `.xls`)**, **Line Data**, and **Single-Line Diagram (`.pdf`)** imports.

### 2. Multi-Algorithm Grid Optimization (6 Paper-Faithful Metaheuristics)
- Supports **SC Only**, **PV Only**, and **Simultaneous PV + SC** optimization across **6 metaheuristics**: **KOA**, **PSO**, **GA**, **GWO**, **ISSBOA (2026)**, and **MDSPBO**.
- **Engineering Controls**:
  - **Clean-Slate Mode**: Non-destructively strips pre-existing utility shunt capacitors (`q_z < 0`) and/or PV generators while keeping inductive loads intact.
  - **Unlimited SC Q-Capacity Mode**: Lifts fixed percentage caps while strictly enforcing voltage limits and zero reverse reactive power flow (`Q_sub >= 0`).
  - **Target `V_min` Early-Stop Mode**: Stops optimization cleanly once the target minimum voltage (e.g., `0.9500 p.u.`) is reached while preserving local-polish feasibility.
  - **Automatic PV Power Factor Optimization** (`[0.85, 1.00]` lagging) and weighted **Multi-Objective Function (MOF)** (`P_loss`, `VDI`, `VSI`, `Economic Cost`, `Power Factor`).

### 3. Post-Optimization 24-Hour QSTS Daily Verification (`Fixed vs. Switched SC`)
- Evaluates **any** optimization case across 24 hourly load and solar points in milliseconds—with zero slowdown to core optimization.
- Side-by-side comparison of **Base Case (24h)**, **Fixed SC (24h)**, and **Switched SC (24h)** (discrete `q_step_kvar` switching to eliminate nighttime light-load overvoltage and leading-PF reactive export).
- Context-aware **SC-Only Mode** (cleanly hides solar controls/curves when no PV is placed), **Live 24-Hour Curve Preview**, **Upload CSV**, and **interactive editable `H1`–`H24` grids** for custom solar and load profiles, plus optional Exponential Load `(n_p, n_q)` and NOCT thermal derating.

### 4. Auto-Inferred Interactive Grid / Single-Line Diagram (SLD)
- **Zero-Upload Auto-Topology**: Automatically synthesizes a clean, zero-overlap SLD directly from network `Line Data`, `Load Data`, `2W/3W Transformers`, `Existing vs. New SC/PV`, `SVC`, and `Multi-Island` swings—while retaining full toggleable support for uploaded SLD PDFs.
- **High-DPI HTML5 Canvas 2D Engine (60 FPS up to 2,224 Buses)**: Spatial-grid viewport culling, 3-tier semantic Level-of-Detail (LOD), cursor-centered pan/zoom, `Fit to Screen`, `Search / Jump to Bus`, interactive `Minimap`, `Voltage Heatmap (0.0000 p.u.)`, `Loss Intensity`, clickable Bus/Branch Inspector, and **3× PNG + Vector SVG export**.

### 5. Standalone PV Plant Design Studio (PVsyst-Style) + Three.js 3D Visualizer
- **Guided 5-Step Wizard** (accessible directly from the Home Dashboard):
  1. **Site & Weather (`58 Countries / 362 Locations`)**: All **27 Egyptian Governorates + Benban Solar Park** plus 50+ global research countries; supports **Global Solar Atlas (1 km, World Bank / Solargis, CC BY 4.0)**, **NASA POWER**, **Offline Seasonal Climate Model**, and **Custom CSV upload**.
  2. **Sizing & Equipment**: Commercial PV module & inverter catalog, automatic cold/hot **IEC 62548 String Sizing** (`V_oc Cold`, `V_mp Hot`, `I_sc`, `DC/AC`), and 1-click import from Grid Optimization results.
  3. **Array Layout & Land Area**: Automatic Dec 21 no-shading pitch (`GCR`), rows, net area (`m²`), and gross site area in **`m²` & Egyptian `Feddan (فدان)`**.
  4. **Electrical BOS & Protection**: DC/AC cable sizing & voltage drop/rise, gPV fuses, DC/AC SPDs, and optional `0.4/11 kV` MV Step-Up Transformer (`Cu + Fe` losses).
  5. **8,760h Physics Engine & Results**: Vectorized **Perez 1990** (default) & **Hay-Davies** transposition, **Fresnel IAM**, **PVsyst thermal**, **5-parameter Lambert-W Single-Diode I-V/P-V curves**, **exact 5-stage Loss Waterfall** (`0.00e+00 kWh` residual), IEC 61724-1 KPIs (`Specific Yield`, `PR_POI`), Monthly Yield, BOM, and Economics.
- **Real-Time Three.js WebGL 3D Plant Visualizer**: Procedural cell-grid PV panels (`InstancedMesh`), steel mounting frames, perimeter fence, inverter/transformer skid, **360° OrbitControls**, real-time GPU **`PCFSoftShadowMap` shadows** driven by a **Sun Time Slider (`06:00–18:00`)** & Season toggle (`Winter / Equinox / Summer`), `2D Top-Down`, `Side Cross-Section` angle diagram, and **3D PNG export** embedded directly into IEEE reports.

### 6. Scientific Studios, ETAP Validation & Unified IEEE Reporting
- **Algorithm Comparison Studio (Benchmark)**: Equal-FE statistical benchmarking with **Tie-Corrected Friedman**, **Paired Wilcoxon Signed-Rank**, and **Holm-Bonferroni (`α = 0.05`)** tests.
- **Penetration Sensitivity Sweep / Hosting Capacity**, **What-If Sandbox**, and **ETAP Load Flow Cross-Validation** (`Max |ΔV|`, `MAE`, `RMSE`, `Std` in `p.u.` + Branch Losses).
- **Single-Source Report Engine (`ELM-300-...`)**: 100% numerical parity across **In-App HTML Preview**, **IEEE Word (`.docx`)**, **PDF (`.pdf`)**, and **Formula-Driven Excel (`.xlsx`)** for every study in the app.
- **Bilingual UI (English / Formal Technical Arabic RTL)**, **5 WCAG-Checked Themes**, **10 Interactive Animated SVG Stages** in `How It Works`, and **100% Offline Operation**.

---

## Verified Benchmarks & Automated Quality Gates

### Power-Flow Baselines (`72 / 72 Core Tests PASS`)

| Benchmark Network | Buses | Base Load (`P + jQ`) | Verified `P_loss` | Verified `V_min` | BFS vs. NR `max \|ΔV\|` |
| --- | :---: | --- | :---: | :---: | :---: |
| **`RealFeeder_GP`** (Banha–Met Kanana, 11 kV) | 48 | `4,666.0 kW + j2,260.0 kvar` | `656.1753 kW` | `0.8275 p.u. @ B47` | `< 1e-10 p.u.` |
| **`IEEE 33-Bus`** (`case33bw`, 12.66 kV) | 33 | `3,715.0 kW + j2,300.0 kvar` | `202.6771 kW` | `0.9131 p.u. @ B18` | `< 1e-11 p.u.` |
| **`IEEE 69-Bus`** (`case69`, 12.66 kV) | 69 | `3,802.1 kW + j2,694.7 kvar` | `224.9917 kW` | `0.9092 p.u. @ B65` | `< 1e-11 p.u.` |

### 30-Plant Global PV Benchmark (`Perez 1990 + SDM Low-Light`, Offline Mode)
Validated against 30 documented Global Solar Atlas / PVGIS / NREL PVWatts fixed-tilt sites across Egypt, MENA, Europe, Americas, and Asia-Pacific in **`0.63 s`**:
- **Overall MAE**: **`1.19%`** | **RMSE**: **`1.50%`** | **Max \|Error\|**: **`3.33%`**
- **Egypt Spot Checks**: Banha **`+0.33%`**, Cairo **`-0.40%`**, Asyut **`-0.04%`**, Kom Ombo **`-0.58%`**, Benban Solar Park **`-0.88%`**.

### Automated Verification Suites
- `backend/test_verification_suite.py` — **72 / 72 PASS** (Power Flow, 100 Standard Grids, 6 Optimizers, Clean-Slate, Unlimited SC Q, Target `V_min`, Unified Reports, 24h QSTS)
- `backend/test_sld_auto_layout.py` — **4 / 4 PASS** (Zero-overlap on 48/33/69/118 buses, 2W/3W XFMR/SVC metadata, 2,224-bus layout in `189 ms`)
- `backend/test_pv_plant_phase1.py` & `phase2.py` — **10 / 10 PASS** (362 locations, 8,760h simulation in `23.7 ms`, `0.00e+00 kWh` loss closure, Report/Excel parity)
- `backend/test_pv_plant_benchmark_30.py` — **30 / 30 PASS** (`MAE 1.19%`)
- `backend/test_strict_suite.py` & `frontend/scripts/strict_frontend_audit.mjs` — API/Auth/Fuzzing/Packaging + Frontend Localization/RTL/WCAG/3D disposal audits.

---

## Installation (Windows Desktop)

1. Open the **Releases** page of this repository.
2. Download **`ElManar Setup 3.0.0.exe`**.
3. Run the installer (no Python or Node.js required—the calculation engine and all datasets are bundled offline).

---

## Building from Source (Developers)

- **Prerequisites:** Windows 10/11 (64-bit), Python 3.13+ (`backend/requirements.txt`), Node.js 18+.
- **Quick Local Rebuild (Frontend + Frozen Backend `.exe`):**
  ```powershell
  .\quick_build.bat
  ```
- **Build Full Windows NSIS Installer (`dist_installer/ElManar Setup 3.0.0.exe`):**
  ```powershell
  .\build_windows.bat
  ```
