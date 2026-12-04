# ElManar — Release History & Changelog

A standalone Windows desktop engineering application for **Distribution & Industrial Power Flow Analysis** and **Optimal PV & Shunt Capacitor (SC) Placement**, built to match **ETAP** accuracy across radial, looped, multi-voltage, and multi-subsystem networks.

> **Download Latest Version:** Go to [Releases → Latest (v2.4.4)](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FAbdelrahimMohammed%2FElManar-Releases%2Freleases%2Flatest) and download **`ElManar Setup 2.4.4.exe`**.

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

## v1.9 — Smart ETAP Inference, 4-Chart Penetration Excel, Print-Ready PNGs & True Math Typography)

* **Smart ETAP PDF Inference, Auto-Sorting & Editable Preview:** Automatically inspects internal ETAP PDF load flow data to identify `Base Case`, `Penetration` studies, or `SC / PV / PV+SC` optimization cases and sorts them accurately regardless of filename—plus a live editable/reorderable column preview before Excel export.

* **Non-Blocking Duplicate & Missing-Step Alerts:** Automatically warns when two uploaded ETAP PDFs contain identical electrical data (with one-click removal or keep) or when an intermediate penetration step appears missing, without blocking your workflow.

* **4-Chart Penetration Excel Workbooks & Descriptive Headers:** Replaced generic `Case 1, Case 2` labels with descriptive headers (`1 SC`, `2 SC`, `1 PV + 1 SC`, `10% Penetration`, ...), added a **Tested Bus** note cell, a summary table highlighting the lowest-loss penetration row, and **two additional native Excel charts** (`Penetration vs. Total P_loss` and `Penetration vs. Min Voltage`).

* **Print-Ready PNG Export, Single-Folder Batch Save & Extension-Safe Rename:** Fixed faded/near-white text in PNGs exported during Dark Mode via an offscreen `3× DPI` print-light renderer, added single-folder batch chart export with study-aware smart filenames, preserved `.xlsx` / `.png` extensions when renaming files, remembered the last used folder per file type, and added an **Open Folder** toast in the Dynamic Island.

* **True Mathematical Subscripts & Superscripts:** Rendered engineering symbols with real subscripts and superscripts across the UI, exported PNG charts, and Excel workbooks.

* **Accuracy & Implementation Checklist Upgrades:** Filtered `Total` summary rows in ETAP capacitor detection, upgraded `Local Polish` to follow true topological `Parent / Children` neighbors, added warm-started Newton-Raphson (`1e-10`) final verification, and added a Case Selector dropdown to the **ETAP Ready Implementation Checklist**.

## v2.0 — Multi-Algorithm Engine: 6 Optimizers & Auto-Adaptive Benchmark Studio)

* **6 Peer-Reviewed Metaheuristic Optimizers (Full-Network Search):** Expanded ElManar beyond `MDSPBO` to include **PSO**, **GWO**, **GA**, **THRO (2025)** (*Tianji's Horse Racing Optimization*, *Artificial Intelligence Review*), and **ISSBOA (2026)** (*Improved Secretary Bird Optimization Algorithm* with Independent Thinking `IM` & Sine-Square Step `SM`, *Scientific Reports*). Removed Top-K search pruning so every algorithm always searches **100% of load buses** without local-optimum blind spots.

* **Auto-Adaptive Algorithm Comparison Studio (Background SSE + Dynamic Island):** Automatically calibrates stress-test complexity (`5 PV + 5 SC` / `8 PV + 8 SC` / `10 PV + 10 SC`), equal `Max FEs` budget, and `10` independent runs on identical random seeds based on the uploaded network size—running asynchronously in the background while keeping session results persistent.

* **Publication-Grade Statistical Analysis & Native 5-Chart Excel Export:** Computes `Best / Mean / Median / Worst / Std`, `Avg Time`, `FEs to 99%`, `Feasibility Rate`, **Friedman Mean Rank** ($\chi^2$, $p$-value), and **Wilcoxon Rank-Sum** ($p$-value, `+ / = / -`), rendered across **5 interactive charts** (Mean/Best Convergence vs. `FEs`, Box Plot, Friedman Rank Bar, 5-Axis Radar, and Electrical KPIs) with single-folder **3× DPI Print-Light PNG Batch Export** and a **3-sheet Excel workbook with 5 native Excel charts**.

* **Top-of-Page Winner Card & Guided Optimization Gateway:** Displays the `#1 Recommended Optimizer` at the top of the Benchmark Studio with a one-click **`Start Optimization using this method`** button; upgraded the Optimization Setup with a Manual-vs-Auto gateway, dynamic algorithm-specific parameters, network-aware recommended values, out-of-range warnings, bilingual increase/decrease parameter guides, algorithm-aware agent terminology (`Students / Particles / Wolves / Chromosomes / Horses / Secretary Birds`), and a **150-iteration minimum floor**.

* **Complete Bilingual Localization & Updated `How It Works` Theater:** Updated all Arabic/English UI copy, Results & Excel branding, and the animated `How It Works` walkthrough for `v2.0.0`, plus fixed the Dynamic Island "What's New" notice handler.

* **Visual Polish, Bespoke Algorithm Logos & Zero-Overlap Excel Charts:** Added color-matched vector emblems for all 6 algorithms, an interactive 6-algorithm animated theater in `How It Works`, `4× Ultra-HD DPI` print-ready PNG exports, cleaner table typography, centralized automatic version synchronization (`v2.0.0`), and `overlay = False` layout enforcement across every Excel chart to eliminate title/axis overlaps.

## v2.0.1 — Chart Export Polish, Dynamic Min-Voltage Line, Universal File Reader & Persistent Benchmark Memory)

* **Zero-Overlap PNG Chart Exports & Clean PF Labels:** Separated chart titles (`top: 8`) from top legends (`top: 38`) and expanded `grid.top` in `EChartBox` so exported `4× DPI` PNGs never overlap titles and legends; relocated the `95% Grid Code` label in Substation PF charts to avoid colliding with bar values.

* **Dynamic Algorithm Titles & Full-Network Alignment:** Convergence chart titles now dynamically reflect the active optimizer (`GWO`, `PSO`, `GA`, `THRO`, `ISSBOA`, `MDSPBO`), and removed the legacy `Stage 1: Adaptive Top-K Candidate Buses` chart to match 100% Full-Network search.

* **Dynamic Minimum Voltage Threshold Line:** Connected the dashed minimum-voltage indicator on both the Home Dashboard and Optimization Voltage Profile charts directly to the user's configured `Min Acceptable Voltage` target.

* **Persistent Network-Fingerprint Benchmark Memory:** Automatically saves Benchmark Studio results per exact network fingerprint in local storage, alerting the user when an identical network already has a recommended best method while keeping one-click Re-Run available.

* **Penetration Fix & Universal File Support:** Fixed `placementMode` crash on Penetration Sweep runs and added universal reader support for `.pdf`, `.xlsx`, `.xls` (legacy BIFF8 & HTML/TSV), `.xlsm`, `.csv`, and `.txt`.

## v2.0.2 — Multi-Core Turbo Engine: 4×–8× Faster Benchmark, Parallel Multi-Case Optimization & Warm-Started NR)

* **Multi-Core Parallel Algorithm Benchmark Studio (4×–8× Faster, Zero Accuracy Loss):** Distributes independent benchmark runs across CPU cores via `ProcessPoolExecutor` using identical seeds and `Max FEs`, paired with precomputed `FastEconomics` constants and `1e-6` intermediate BFS sweeps + exact `1e-10` final load flow verification.

* **Parallel Multi-Case Optimization (`SC / PV / PV+SC`):** Runs multi-case studies (`1–4 Units`, `Smart Top 10`, `25` or `100` pairs) concurrently across CPU cores while maintaining live progress updates and `1e-10` + Newton-Raphson final verification.

* **Warm-Started Newton-Raphson & Parallel ETAP Report Parsing:** Cached base-case voltage/angle warm-starts accelerate looped/multi-subsystem NR solves (\~2× fewer iterations at `1e-10`), and batch ETAP PDF/Excel uploads parse concurrently via `ThreadPoolExecutor`.

* **Complete Removal of Legacy Top-15 Bus Ranking:** Stripped all remaining `Stage 1` Top-15 candidate bus calculations and UI badges so 100% Full-Network search starts immediately.

## v2.1.0 — Exact ETAP Branch/Line Naming, Optional Line Data Mapping & Cross-Network ETAP Fix)

* **Exact ETAP Branch Naming (`Z (From → To)`):** Replaced arbitrary sequential `Line 1, Line 2...` numbering with the real ETAP Branch / Impedance ID and connected bus names (e.g., `Z12 (Bus1 → Bus2)`) across all charts, 4× PNG exports, Diagnostics, SLD Thermal tooltips, and exported Excel workbooks.

* **Optional Custom `Line Data` Sheet Upload (`.xlsx / .xls / .xlsm / .csv / .txt`):** Added an optional upload card in both Network Onboarding and Network Management allowing engineers to upload their own `Line Data` sheet (matched automatically by `Z / Branch ID` or `From–To` bus pairs in either direction) to apply their exact custom line names everywhere in the app, with one-click reset back to default ETAP IDs.

* **App-Wide Excel & Parallel-Cable Alignment:** Updated all exported Excel workbooks (`Optimization`, `ETAP Extract`, `Penetration Sweep`) to display real `Line / Branch` names with auto-fitted column widths and matching chart X-axis categories, and fixed an off-by-one parallel-cable label shift.

* **Universal Cross-Network ETAP Base Case Extraction:** Hardened `Extract from ETAP Files` with Base Case BFS verification, a 3-tier universal branch-loss mapper, real cross-network ETAP branch ID preservation, and clear banners when uploaded reports belong to a different network or duplicate the loaded Base Case.

## v2.2.0 — (Complete 4-Family Metaheuristic Coverage: Kepler Optimization Algorithm `KOA` Physics-Based Engine)

* **Kepler Optimization Algorithm (`KOA` — Physics-Based, Abdel-Basset et al., *Knowledge-Based Systems*, 2023):** Replaced `THRO` with `KOA` across the entire backend, Benchmark Studio, Optimization Setup, bespoke planetary orbit SVG icon, animated `How It Works` theater, and bilingual parameter guides (`T`, `μ₀`, `γ`, `Planets` agents).

* **100% Coverage of All 4 Metaheuristic Families:** ElManar now benchmarks and optimizes across all 4 classic scientific families — **Evolution-based (`GA`)**, **Swarm-based (`PSO`, `GWO`, `ISSBOA 2026`)**, **Physics-based (`KOA`)**, and **Human-based (`MDSPBO`)**.

## v2.2.1 — (Minor Bug Fixes)

* **Minor Bug Fixes & Validation Polish:** Fixed ETAP Validation total active power loss extraction to read ETAP's exact bottom `Total` line directly (eliminating 1-decimal branch-row rounding accumulation), switched the Validation Voltage Profile Excel chart to strict linear segments (`smooth = False`) to prevent spline overshoot above `100%`, increased the Validation header row height to prevent text clipping, and formatted all Excel chart Y-axes with clean integer/compact tick labels (`100`, `400`, `0.##`) while keeping full 3-decimal table precision.

## v2.3.0 — Mathematical Reliability, Independent ETAP Validation & Statistical Hardening

* **100% Independent ETAP Validation (SC, PV & PV+SC):** Fixed `_process_etap_uploads()` to run ElManar's solver independently for `Base Case`, `SC`, `PV`, and `PV+SC` cases and strictly forbid substituting ETAP values when a case cannot be computed (displaying `N/A` instead). Added Network Fingerprint verification (bus count + branch ID overlap + load match) and eliminated `v_init` / `100.0%` missing-voltage backfills.

* **Power Flow Solver Reliability (`solver_engine.py`):** Enabled **Global Multi-Subsystem** evaluation (`V_min`, `V_max`, `VDI`, `VSI_min`, and penalties across all islands), implemented **PV → PQ Switching** for generator `Q_max / Q_min` limits in Newton-Raphson, included local **Swing Bus loads** in `S_gen` and Power Balance, forwarded `max_iter` with full convergence diagnostics, and unified positive **Power Factor** (`|P|/S`) + separate `Import / Export` direction across BFS and NR.

* **Optimization, Statistical & Parser Hardening:** Strictly enforced `max_total` penetration caps in `_repair_sizes()`, eliminated potential infinite loops in `repair_vec()`, added exact **Tie Correction** to the **Friedman Test** (verified against SciPy) and exact **Paired Wilcoxon Signed-Rank** testing for equal-seed runs, accumulated duplicate Excel load rows per bus, froze per-run engine snapshots with cooperative `cancel_event` support, unified version `2.3.0` across all manifests, and bundled an automated 9-test verification suite (`backend/test_verification_suite.py`) plus `quick_build.bat` and `run_dev.bat`.

## v2.4.4 — Latest Release (Sparse NR 13.6× Speedup, 30-Test Proof Suite, Desktop Security & Thesis-Grade Academic Reports)

* **Sparse `Y_bus` & Vectorized `O(nnz)` Sparse Jacobian (13.6× Faster NR):** Upgraded Polar AC Newton-Raphson (`scipy.sparse`) to solve 48-Bus NR **13.6× faster** (`49.1 ms → 3.6 ms`) and 200-Bus looped grids in **`~1.1 ms`** with `0.00e+00 MW` power balance residual, paired with an **LRU-bounded evaluation cache** (`OrderedDict`) and **BLAS thread oversubscription guard**.

* **3-Winding Transformer (Star-Equivalent), Active SVC Control & Exact P/Q Power Balance:** Added exact Star-Equivalent 3-winding transformer modeling (with isolated virtual star node), active SVC `V_ref` voltage regulation with automatic capacitive/inductive Q clamping, bidirectional PV reactive power (injection & absorption), exact voltage-dependent ZIP + PQ-Gen **Active (`P`) & Reactive (`Q`) Power Balance Residuals**, public `run_load_flow_nr()` verification, and consistent `existing_sc_kvar` deduction in Penetration Sweep.

* **Strict Independent Multi-Criteria ETAP Validation:** Upgraded ETAP Validation with **Topology + P/Q Load Network Fingerprinting**, **Branch ID + `(From, To)` Endpoint Verification** (zero row-order guessing), strict ETAP-vs-ElManar separation (`N/A` on non-comparable or unmapped branches), multi-dimensional status gating (`Validated / Warnings / Failed / Not Comparable`), universal `=STDEVP(...)` Excel compatibility, and an interactive **Validation Diagnostics Panel** with expandable Branch-by-Branch Loss inspection.

* **Publication-Grade Academic Reports (`.docx` & `.pdf`), Vector SVG & Print-Ready A4 Excel:** Added one-click **Word (`.docx`)** and **A4 PDF (`.pdf`)** engineering reports matching IEEE/thesis styling (Times New Roman typography, `#DCE6F1` tables, stacked multi-line optimal allocations, Economic Impact summary, and embedded **4× High-DPI ECharts PNGs** in a 2-column Figure Grid), **Vector SVG** chart export alongside PNG, and **Print-Ready A4** page setup across all exported Excel workbooks.

* **Desktop Security, UI Polish & 30-Test Automated Verification Suite:** Added per-session **Local API Token** middleware, Electron startup **Health-Check Handshake**, **SHA-256** installer integrity verification, `prefers-reduced-motion` & High-DPI polish, real-time SSE telemetry in `LiveRunVisualizer`, KOA parameter range & bilingual guide fixes, aligned Network Onboarding buttons, updated bilingual `How It Works` architecture cards, PyInstaller Qt5 exclusion fix for Arabic Windows usernames, and expanded `backend/test_verification_suite.py` to **30/30 passing automated tests** (including **IEEE 69-Bus**, direct SVC/3W parser tests, Excel parallel-line import, and virtual-bus isolation).
