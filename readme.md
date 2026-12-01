# ElManar — Release History & Changelog

A standalone Windows desktop engineering application for **Distribution & Industrial Power Flow Analysis** and **Optimal PV & Shunt Capacitor (SC) Placement**, built to match **ETAP** accuracy across radial, looped, multi-voltage, and multi-subsystem networks.

---

## v1.0 — Core Engine & Initial Release
- Built the **Enhanced Backward/Forward Sweep (BFS)** radial load flow solver (`1e-10` convergence tolerance) with the default **48-Bus Radial Distribution Feeder (`RealFeeder_GP`)**.
- Implemented the **MDSPBO** optimization algorithm for optimal placement and commercial sizing of **Shunt Capacitors (SC)**, **Solar PV**, and **Simultaneous PV + SC**.
- Added the **Multi-Objective Function (MOF)** covering Active Power Loss (`P_loss`), Voltage Deviation Index (`VDI`), Voltage Stability Index (`VSI`), and Total Annual Cost (`TAC`).
- Added one-click export of results and high-resolution charts to **Excel (`.xlsx`)** and **PNG**.

## v1.2 — Economics Modeling, Bilingual UI & Local Polish
- Introduced full bilingual interface support (**English / Arabic**) with multiple light and dark themes.
- Added a comprehensive annual economics model calculating **CAPEX**, **O&M**, **Net Annual Savings**, and **Payback Period**.
- Added deterministic **Local Polish** refinement around the MDSPBO winning solution to verify adjacent buses and `±step` commercial sizes.
- Added the interactive **How It Works** walkthrough explaining the power flow solver, candidate ranking, and optimization stages.

## v1.4 — Universal ETAP PDF Support & Newton-Raphson Solver
- Added a universal parser for **ETAP Complete Load Flow Report PDFs (ETAP 12–24+)** and custom Excel feeders, supporting **ZIP Load Models**, **2-Winding / 3-Winding Transformers**, **Shunt Admittance (`Y`)**, **Voltage Regulators**, and **PV/PQ Generators**.
- Added a **Full Polar AC Newton-Raphson** solver with automatic switching between `BFS` (radial grids) and `Newton-Raphson` (looped grids or feeders with `PV` generation buses).
- Added **Penetration Sweep** sensitivity studies, an interactive **What-If Sandbox**, and **Adaptive Top-K** candidate bus selection for large feeders.

## v1.5 — Offline IEEE Std 1159 Diagnostics & Global Auto-Pricing
- Added a **100% offline** expert diagnostic engine based on **IEEE Std 1159** (requiring no internet or AI tokens) to audit undervoltage, overvoltage, bottleneck losses, power factor, and voltage stability before and after optimization.
- Added keyless automatic electricity tariff and equipment pricing presets for **180+ countries**.
- Added the **VSI Profile Comparison Chart** and an interactive **Single-Line Diagram (SLD)** viewer.

## v1.6 — 12× Speedup, Power Factor Objective & GitHub Auto-Updates
- **Automatic Updates via GitHub Releases:** Added a built-in auto-updater connected directly to this GitHub repository. Whenever a new release is published here, users receive an in-app notification and can download and install the update directly over their existing installation without uninstalling.
- **Up to 12× Faster Optimization with Zero Accuracy Loss (`1e-10`):** Vectorized the internal BFS calculations with NumPy, added **Warm-Start** initialization from the base-case voltage profile, and introduced an **Evaluation Cache** for repeated commercial candidates—preserving exact `1e-10` results.
- **True Multi-Process Parallel Studies:** Optimization and Penetration Sweep studies run simultaneously in separate processes without blocking each other.
- **5th Objective Function — Substation Power Factor (`W_PF`):** Added Substation Power Factor improvement as a **Single-Objective** mode, expanded **Multi-Objective Presets** to 7 research-backed weightings, added a **Substation PF Comparison Chart** (with a `95%` grid-code compliance line) and engineering analysis in Results, and documented it in **How It Works**.
- **Up to 10 Units & Smart Network-Analyzed Top-10 Pairs:** Expanded unit selection to **10 SC / 10 PV** (up to `10×10` in simultaneous mode), with a **Smart Top 10** recommender tailored to the loaded network, plus **Network-Adaptive Iteration Scaling** (`100 / 150 / 200` minimum, scaling up automatically for larger grids).
- **UI & Installer Refinements:** Rebuilt the **Live Run Visualizer** with centered busbar stepping, generic `Bus 1–Bus N` labels, and proper Arabic RTL alignment; fixed chart legends in all dark themes; added a global error boundary; and enabled custom installation folder selection.

## v1.7 — Latest Release (Universal Multi-Subsystem ETAP 12–24+ Engine, Exact Busbar Naming & Base Case Charts)
- **Universal Coordinate-Aware ETAP 12–24+ Parser & Multi-Subsystem Solver:**
  - Upgraded PDF parsing to visual `(X, Y)` coordinate extraction across **Network Import**, **Extract Data from ETAP**, and **ETAP vs. ElManar Validation**—supporting arbitrary ETAP Busbar names (spaces, colons, slashes), **Tie Breakers (`Tie Breakr` / `Tie PD`)**, **3-Winding Transformers (`3WTR`)**, **`% MVA Base` Impedances**, and exact X-positioned **ZIP Load** columns.
  - Upgraded **Polar AC Newton-Raphson** to solve **Multi-Subsystem / Multi-Island Grids** with multiple **Swing Buses** (preserving each Swing's exact `% Mag.` voltage), **PV (`Voltage Control`)** and **PQ (`Mvar/PF Control`)** local generators, and **Phase-Shifting Transformers (`Dyn 30°`, `Dd 0°`, `Dy 30°`)**—verified at **99.965%–100% accuracy** against ETAP across 48-Bus, 141-Bus (ETAP 16), IEEE Std 399 (ETAP 19), and IEEE 3002 (ETAP 19, 5 Subsystems).
- **Exact ETAP Busbar Naming & Multi-Subsystem Diagnostics:**
  - Preserves and displays original **ETAP Busbar Names** and **Subsystem tags** across Network Analysis, Charts, IEEE 1159 Diagnostics, Optimization Allocations, and the **ETAP Ready Implementation Checklist**.
  - Upgraded the offline **IEEE Std 1159** engine to distinguish the main energized grid (`Sub-sys 1`) from isolated VFD/UPS/standby islands without false alarms.
- **Base Case Voltage Profile & Power Losses Charts in Network Analysis:**
  - Added interactive **Base Case Voltage Profile (`V %`)** (with `95%–105%` ANSI/IEEE limit lines) and **Base Case Branch Power Losses (`kW`)** charts directly on the Network Analysis screen with one-click PNG export.