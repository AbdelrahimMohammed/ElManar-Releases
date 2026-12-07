# ElManar — Multi-Algorithm Distribution Feeder Optimization & Power-Flow Suite

**ElManar** (`v2.6.1`) is an offline-first Windows desktop application (Electron + React/TypeScript/ECharts + FastAPI/Python) engineered for **optimal sitting and sizing of Solar PV and Shunt Capacitors (SC)**, **power-flow analysis**, **24-hour Quasi-Static Time-Series (QSTS) daily verification**, **multi-algorithm statistical benchmarking**, **ETAP validation**, and **publication-grade IEEE reporting** on radial and looped electrical distribution networks.

Developed as an Electrical Power Engineering Graduation Project anchored on the **48-Bus, 11 kV, 50 Hz Banha–Met Kanana feeder (`RealFeeder_GP`)** and validated across **100 standard IEEE, MATPOWER, CIGRE, and UKGDS benchmark grids**.

---

## Key Capabilities

### 1. Exact Power-Flow Engines (`BFS` + `Sparse Polar AC Newton-Raphson`)
- **Backward/Forward Sweep (BFS)** for radial distribution feeders and **Sparse Polar AC Newton-Raphson** for looped, meshed, multi-island, PV-generator (`Q_max`/`Q_min` clamping), 2-winding/3-winding transformer, and SVC-regulated networks.
- **Exact Solver Agreement**: `BFS` vs. `Newton-Raphson` agreement `< 1e-11 p.u.` with `0.00e+00` active/reactive power-balance residuals across verified test feeders.
- **100 Verified Standard Benchmark Networks** built in for instant offline testing alongside custom **ETAP Complete Report (`.pdf`)**, **Excel (`.xlsx` / `.xls`)**, **Line Data**, and **Single-Line Diagram (`.pdf`)** imports.

### 2. Multi-Algorithm Optimization Engine (6 Paper-Faithful Metaheuristics)
- Supports **SC Only**, **PV Only**, and **Simultaneous PV + SC** optimization across **6 metaheuristic algorithms**:
  - **KOA** (Kepler Optimization Algorithm)
  - **PSO** (Particle Swarm Optimization)
  - **GA** (Genetic Algorithm)
  - **GWO** (Grey Wolf Optimizer)
  - **ISSBOA** (Improved Secretary Bird Optimization Algorithm, 2026)
  - **MDSPBO** (Modified Dynamic Student Psychology-Based Optimization)
- **Supervisor-Verified Engineering Controls**:
  - **Clean-Slate Mode**: Non-destructively strips pre-existing utility shunt capacitors (`q_z < 0`) and/or PV generators before optimization while keeping inductive loads intact.
  - **Unlimited SC Q-Capacity Mode**: Lifts fixed percentage caps while strictly enforcing voltage limits and zero reverse reactive power flow (`Q_sub >= 0`).
  - **Target `V_min` Early-Stop Mode**: Stops optimization cleanly once the target minimum voltage (e.g., `0.9500 p.u.`) is achieved while preserving local-polish feasibility.
  - **Automatic PV Power Factor Optimization** (`[0.85, 1.00]` lagging) and **Multi-Objective Function (MOF)** weighting (`P_loss`, `VDI`, `VSI`, `Economic Cost`, `Power Factor`).

### 3. Post-Optimization 24-Hour QSTS Daily Verification (`Fixed vs. Switched SC`)
- Evaluates **any** evaluated optimization case (not only the top-ranked solution) across 24 hourly load and solar operating points in milliseconds—with zero slowdown to core optimization.
- Side-by-side comparison of **Base Case (24h)**, **Fixed SC (24h)**, and **Switched SC (24h)** (discrete `q_step_kvar` switching to prevent nighttime light-load overvoltage and reactive export).
- **Live Interactive 24-Hour Curve Preview** with built-in presets (**Egypt Clear-Sky Summer**, **Egypt Clear-Sky Winter**, **Mithulananthan & Hung 2017 Beta PDF**, **IEEE RTS-96 Mixed**, **Egypt Summer Residential/Commercial**, **Constant Load**) plus auto-delimiter CSV import (`,`, `;`, `\t` for NASA POWER, PVGIS, Renewables.ninja).
- Optional **Voltage-Dependent Exponential Load Model `(n_p, n_q)`** and **NOCT Thermal Derating (`43°C`)**, plus single-source bilingual 24h diagnostics.

### 4. Scientific Analysis Studios & ETAP Validation
- **Algorithm Comparison Studio (Benchmark)**: Equal-FE statistical benchmarking across all 6 algorithms with **Tie-Corrected Friedman**, **Paired Wilcoxon Signed-Rank**, and **Holm-Bonferroni (`α = 0.05`)** tests, `Best MOF` comparison table, and interactive charts.
- **Penetration Sensitivity Sweep & Hosting Capacity**: Evaluates progressive penetration steps to identify optimal penetration, maximum safe hosting capacity, and binding limits (with mid-run cancellation).
- **What-If Sandbox & Interactive Single-Line Diagram (SLD)**: Manual bus-by-bus SC/PV placement with instant load-flow feedback and animated busbar voltage/loss overlays.
- **ETAP Cross-Validation**: Parses ETAP Load Flow PDFs and compares bus voltages (`Max |ΔV|`, `MAE`, `RMSE`, `Std` in `p.u.`) and branch losses against ElManar.

### 5. Unified IEEE Academic Reports, In-App Preview & Formula-Driven Excel
- **Single-Source Report Engine (`report_model.py`)**: Guarantees 100% numerical parity across **In-App HTML Preview**, **IEEE-style Word (`.docx`)**, **PDF (`.pdf`)**, and **Formula-Driven Excel (`.xlsx`)** for every active study (`Base Case`, `Optimization`, `24h QSTS`, `Benchmark`, `Penetration Sweep`, `What-If Sandbox`, and `ETAP Validation`).
- Includes Compliance Verdict blocks, ETAP Ready Implementation Tables, large-grid Appendix formatting (`n_buses > 60`), white-background high-DPI chart exports, and live Excel formulas (`=SUM`, `=SUMPRODUCT`, `=MIN`, `=MAX`, `#DIV/0!`-safe).
- **Bilingual UI (English / Arabic RTL)**, **5 Themes** (WCAG-checked), and **100% Offline Operation**.

---

## Verified Power-Flow Baselines & Automated Verification (`72 / 72 PASS`)

Every release is verified against `backend/test_verification_suite.py` (**72 / 72 automated mathematical, parser, report-parity, and end-to-end tests passing 100%**):

| Benchmark Network | Buses | Base Load (`P + jQ`) | Verified `P_loss` | Verified `V_min` | BFS vs. NR `max \|ΔV\|` |
| --- | :---: | --- | :---: | :---: | :---: |
| **`RealFeeder_GP`** (Banha–Met Kanana, 11 kV) | 48 | `4,666.0 kW + j2,260.0 kvar` | `656.1753 kW` | `0.8275 p.u. @ B47` | `< 1e-10 p.u.` |
| **`IEEE 33-Bus`** (`case33bw`, 12.66 kV) | 33 | `3,715.0 kW + j2,300.0 kvar` | `202.6771 kW` | `0.9131 p.u. @ B18` | `< 1e-11 p.u.` |
| **`IEEE 69-Bus`** (`case69`, 12.66 kV) | 69 | `3,802.1 kW + j2,694.7 kvar` | `224.9917 kW` | `0.9092 p.u. @ B65` | `< 1e-11 p.u.` |

---

## Installation (Windows Desktop)

1. Go to the **Releases** section of this repository.
2. Download the latest `ElManar Setup *.exe` installer.
3. Run the installer (no Python or Node.js installation required—the backend engine is bundled offline).

---

## Building from Source (Developers)

### Prerequisites
- **Windows 10 / 11 (64-bit)**
- **Python 3.13+** with dependencies from `backend/requirements.txt`
- **Node.js 18+** & `npm`

### Quick Commands
- **Run Backend Verification Suite (72 tests):**
  ```powershell
  py -3.13 -u backend/test_verification_suite.py
  ```
- **Quick Local Rebuild (Frontend + Frozen Backend `.exe`):**
  ```powershell
  .\quick_build.bat
  ```
- **Build Full Windows NSIS Installer (`dist_installer/`):**
  ```powershell
  .\build_windows.bat
  ```

---

## Architecture Overview

- `backend/` — FastAPI server (`server.py`), BFS/Sparse NR solver (`solver_engine.py`), 6 metaheuristics (`optimizers_engine.py`), 24h QSTS engine (`qsts_24h_engine.py`), statistical benchmark engine (`benchmark_engine.py`), penetration sweep & sandbox (`studies_engine.py`), IEEE report & Excel generators (`report_model.py`, `academic_report.py`, `etap_excel.py`), expert diagnostics (`pq_expert_engine.py`), and 72-test verification suite (`test_verification_suite.py`).
- `frontend/` — React 18 + TypeScript + Tailwind CSS + Apache ECharts desktop UI with bilingual EN/AR RTL support and in-app report preview.
- `electron/` — Offline Electron desktop shell, secure preload bridge, hardened backend lifecycle management, and GitHub Releases updater.
