# ElManar — Release History & Changelog

A standalone Windows desktop engineering application for **Distribution Feeder Power Flow Analysis** and **Optimal PV & Shunt Capacitor (SC) Placement**.

---

## v1.0 — Core Engine & Initial Release
- Built the **Enhanced Backward/Forward Sweep (BFS)** radial load flow solver (`1e-10` convergence tolerance) with the default **48-Bus Radial Distribution Feeder**.
- Implemented the **MDSPBO** optimization algorithm for optimal placement and commercial sizing of **Shunt Capacitors (SC)**, **Solar PV**, and **Simultaneous PV + SC**.
- Added the **Multi-Objective Function (MOF)** covering Active Power Loss (`P_loss`), Voltage Deviation Index (`VDI`), Voltage Stability Index (`VSI`), and Total Annual Cost (`TAC`).
- Added one-click export of results and high-resolution charts to **Excel (`.xlsx`)** and **PNG**.

## v1.2 — Economics Modeling, Bilingual UI & Local Polish
- Introduced full bilingual interface support (**English / Arabic**) with multiple light and dark themes.
- Added a comprehensive annual economics model calculating **CAPEX**, **O&M**, **Net Annual Savings**, and **Payback Period**.
- Added deterministic **Local Polish** refinement around the MDSPBO winning solution to verify adjacent buses and `±step` commercial sizes.
- Added the interactive **How It Works** walkthrough explaining the power flow solver, candidate ranking, and optimization stages.

## v1.4 — Universal ETAP PDF Support & Newton-Raphson Solver
- Added a universal parser for **ETAP Complete Load Flow Report PDFs (ETAP 12–24+)** and custom Excel feeders, supporting **ZIP Load Models**, **2-Winding / 3-Winding Transformers with Off-Nominal Taps & Phase Shift**, **Shunt Admittance (`Y`)**, **Voltage Regulators**, and **PV/PQ Generators**.
- Added a **Full Polar AC Newton-Raphson** solver with automatic switching between `BFS` (radial grids) and `Newton-Raphson` (looped grids or feeders with `PV` generation buses).
- Added **Penetration Sweep** sensitivity studies, an interactive **What-If Sandbox**, and **Adaptive Top-K** candidate bus selection for large feeders.

## v1.5 — Offline IEEE Std 1159 Diagnostics & Global Auto-Pricing
- Added a **100% offline** expert diagnostic engine based on **IEEE Std 1159** (requiring no internet or AI tokens) to audit undervoltage, overvoltage, bottleneck losses, power factor, and voltage stability before and after optimization.
- Added keyless automatic electricity tariff and equipment pricing presets for **180+ countries**.
- Added the **VSI Profile Comparison Chart** and an interactive **Single-Line Diagram (SLD)** viewer.

## v1.6 — Latest Release (12× Speedup, Power Factor Objective & GitHub Auto-Updates)
- **Automatic Updates via GitHub Releases:** Added a built-in auto-updater connected directly to this GitHub repository. Whenever a new release is published here, users receive an in-app notification and can download and install the update directly over their existing installation without uninstalling.
- **Up to 12× Faster Optimization with Zero Accuracy Loss (`1e-10`):** Vectorized the internal BFS calculations with NumPy, added **Warm-Start** initialization from the base-case voltage profile, and introduced an **Evaluation Cache** for repeated commercial candidates—preserving exact `1e-10` results.
- **True Multi-Process Parallel Studies:** Optimization and Penetration Sweep studies can now run simultaneously in separate processes without freezing or blocking each other.
- **5th Objective Function — Substation Power Factor (`W_PF`):** Added Substation Power Factor improvement as a **Single-Objective** mode, expanded **Multi-Objective Presets** to 7 research-backed weightings, added a **Substation PF Comparison Chart** (with a `95%` grid-code compliance line) and engineering analysis in Results, and documented it in **How It Works**.
- **Up to 10 Units & Smart Network-Analyzed Top-10 Pairs:** Expanded unit selection to **10 SC / 10 PV** (up to `10×10` in simultaneous mode), with a **Smart Top 10** option that automatically selects the most relevant `(PV, SC)` combinations based on the loaded network's size, voltage profile, and power factor—alongside an **All 100 (`10×10`)** option.
- **Network-Adaptive Iteration Scaling:** Automatically scales iteration counts across all three accuracy levels (starting at a minimum of `100 / 150 / 200` for standard feeders and increasing for larger networks) to ensure stable MOF convergence.
- **UI & Installer Refinements:** Rebuilt the **Live Run Visualizer** with centered busbar stepping, generic `Bus 1–Bus N` labels, and proper Arabic RTL alignment; fixed chart legends in all dark themes; added a global error boundary; and enabled custom installation folder selection in `ElManar Setup 1.6.0.exe`.