# ElManar — Release History & Changelog

A standalone Windows desktop engineering application for **Distribution & Industrial Power Flow Analysis** and **Optimal PV & Shunt Capacitor (SC) Placement**, built to match **ETAP** accuracy across radial, looped, multi-voltage, and multi-subsystem networks.

> **Download Latest Version:** Go to **[Releases → Latest (v1.9.0)](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FAbdelrahimMohammed%2FElManar-Releases%2Freleases%2Flatest)** and download **`ElManar Setup 1.9.0.exe`**.

## v1.0 — Core Engine & Initial Release

* Built the **Enhanced Backward/Forward Sweep (BFS)** radial load flow solver (`1e-10` convergence tolerance) with the default **48-Bus Radial Distribution Feeder (`RealFeeder_GP`)**.

* Implemented the **MDSPBO** optimization algorithm for optimal placement and commercial sizing of **Shunt Capacitors (SC)**, **Solar PV**, and **Simultaneous PV + SC**.

* Added the **Multi-Objective Function (MOF)** covering Active Power Loss (`P_loss`), Voltage Deviation Index (`VDI`), Voltage Stability Index (`VSI`), and Total Annual Cost (`TAC`).

* Added one-click export of results and high-resolution charts to **Excel (`.xlsx`)** and **PNG**.

## v1.2 — Economics Modeling, Bilingual UI & Local Polish

* Introduced full bilingual interface support (**English / Arabic**) with multiple light and dark themes.

* Added a comprehensive annual economics model calculating **CAPEX**, **O&M**, **Net Annual Savings**, and **Payback Period**.

* Added deterministic **Local Polish** refinement around the MDSPBO winning solution to verify adjacent buses and `±step` commercial sizes.

* Added the interactive **How It Works** walkthrough explaining the power flow solver, candidate ranking, and optimization stages.

## v1.4 — Universal ETAP PDF Support & Newton-Raphson Solver

* Added a universal parser for **ETAP Complete Load Flow Report PDFs (ETAP 12–24+)** and custom Excel feeders, supporting **ZIP Load Models**, **2-Winding / 3-Winding Transformers**, **Shunt Admittance (`Y`)**, **Voltage Regulators**, and **PV/PQ Generators**.

* Added a **Full Polar AC Newton-Raphson** solver with automatic switching between `BFS` (radial grids) and `Newton-Raphson` (looped grids or feeders with `PV` generation buses).

* Added **Penetration Sweep** sensitivity studies, an interactive **What-If Sandbox**, and **Adaptive Top-K** candidate bus selection for large feeders.

## v1.5 — Offline IEEE Std 1159 Diagnostics & Global Auto-Pricing

* Added a **100% offline** expert diagnostic engine based on **IEEE Std 1159** (requiring no internet or AI tokens) to audit undervoltage, overvoltage, bottleneck losses, power factor, and voltage stability before and after optimization.

* Added keyless automatic electricity tariff and equipment pricing presets for **180+ countries**.

* Added the **VSI Profile Comparison Chart** and an interactive **Single-Line Diagram (SLD)** viewer.

## v1.6 — 12× Speedup, Power Factor Objective & GitHub Auto-Updates

* **Automatic Updates via GitHub Releases:** Added a built-in auto-updater connected directly to this GitHub repository for one-click in-app updates.

* **Up to 12× Faster Optimization with Zero Accuracy Loss (`1e-10`):** Vectorized BFS calculations with NumPy, added **Warm-Start** initialization, and introduced an **Evaluation Cache** for repeated commercial candidates.

* **True Multi-Process Parallel Studies:** Optimization and Penetration Sweep run simultaneously in separate processes without blocking each other.

* **5th Objective Function — Substation Power Factor (`W_PF`):** Added Substation PF to Single-Objective mode, expanded Multi-Objective Presets to 7 research-backed weightings, added the **Substation PF Comparison Chart**, and documented it in **How It Works**.

* **Up to 10 Units, Smart Top-10 Pairs & Adaptive Iterations:** Expanded unit counts up to `10 SC / 10 PV` (`10×10`), added network-analyzed **Smart Top 10**, and scaled iteration counts automatically with network size.

## v1.7 — Universal Multi-Subsystem ETAP 12–24+ Engine & Exact Busbar Naming

* **Universal Coordinate-Aware ETAP 12–24+ Parser & Multi-Subsystem Solver:** Upgraded PDF parsing to visual `(X, Y)` coordinate extraction across Network Import, Extract Data from ETAP, and ETAP Validation; upgraded Polar AC Newton-Raphson to solve **Multi-Subsystem / Multi-Island Grids** with multiple Swing buses, PV/PQ generators, 3-Winding Transformers, and Phase-Shifting Transformers (**99.965%–100% verified ETAP match** across 48-Bus, 141-Bus, IEEE 399, and IEEE 3002).

* **Exact ETAP Busbar Naming & Multi-Subsystem Diagnostics:** Preserved original ETAP Busbar names and Subsystem tags across charts, tables, allocations, and diagnostics.

## v1.8 — Seamless Auto-Update Installer, Dynamic Island "What's New" & Home Base Case Charts

* **Seamless Detached Auto-Updater:** Fixed update installation so Electron launches the Windows installer completely detached from the app's process tree and automatically quits ElManar for smooth, hands-free in-place upgrades.

* **Expandable Dynamic Island "What's New" Card:** Automatically displays the latest GitHub Release notes in a text-adaptive Dynamic Island card after updating, staying open until the user reads it and clicks **OK**.

* **Base Case Voltage Profile & Power Losses Charts on Home Dashboard:** Added interactive **Base Case Voltage Profile (`V %`)** (with `95%–105%` limits) and **Base Case Branch Power Losses (`kW`)** charts directly on the main Home Dashboard with one-click PNG export.

* **Home Dashboard Busbar Naming & Actionable Diagnostics Polish:** Updated Home Dashboard `Base V_min` cards to display exact ETAP Busbar names and ensured Overvoltage recommendations stay strictly aligned with actions executable inside ElManar.

## v1.9 — Latest Release (Smart ETAP Inference, 4-Chart Penetration Excel, Print-Ready PNGs & True Math Typography)

* **Smart ETAP PDF Inference, Auto-Sorting & Editable Preview:** Automatically inspects internal ETAP PDF load flow data to identify `Base Case`, `Penetration` studies, or `SC / PV / PV+SC` optimization cases and sorts them accurately regardless of filename—plus a live editable/reorderable column preview before Excel export.

* **Non-Blocking Duplicate & Missing-Step Alerts:** Automatically warns when two uploaded ETAP PDFs contain identical electrical data (with one-click removal or keep) or when an intermediate penetration step appears missing, without blocking your workflow.

* **4-Chart Penetration Excel Workbooks & Descriptive Headers:** Replaced generic `Case 1, Case 2` labels with descriptive headers (`1 SC`, `2 SC`, `1 PV + 1 SC`, `10% Penetration`, ...), added a **Tested Bus** note cell, a summary table highlighting the lowest-loss penetration row, and **two additional native Excel charts** (`Penetration vs. Total P_loss` and `Penetration vs. Min Voltage`).

* **Print-Ready PNG Export, Single-Folder Batch Save & Extension-Safe Rename:** Fixed faded/near-white text in PNGs exported during Dark Mode via an offscreen `3× DPI` print-light renderer, added single-folder batch chart export with study-aware smart filenames, preserved `.xlsx` / `.png` extensions when renaming files, remembered the last used folder per file type, and added an **Open Folder** toast in the Dynamic Island.

* **True Mathematical Subscripts & Superscripts:** Rendered engineering symbols with real subscripts and superscripts across the UI, exported PNG charts, and Excel workbooks.

* **Accuracy & Implementation Checklist Upgrades:** Filtered `Total` summary rows in ETAP capacitor detection, upgraded `Local Polish` to follow true topological `Parent / Children` neighbors, added warm-started Newton-Raphson (`1e-10`) final verification, and added a Case Selector dropdown to the **ETAP Ready Implementation Checklist**.