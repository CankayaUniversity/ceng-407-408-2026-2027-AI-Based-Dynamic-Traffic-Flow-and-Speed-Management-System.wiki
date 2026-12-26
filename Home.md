
# AI-Based Dynamic Traffic Flow and Speed Management System

**Çankaya University — Department of Computer Engineering**  
**CENG 407–408 Graduation Project | 2026–2027**  
**Last documentation update: December 26, 2026**

## Project Overview

This project investigates an AI-based dynamic traffic flow and speed management system designed to reduce congestion and backward-propagating stop-and-go waves on signal-free arterial roads.

The proposed system combines microscopic traffic simulation, short-term traffic forecasting, congestion and shock-wave detection, multi-agent reinforcement learning, and coordinated segment-level speed recommendations.

The system is developed and evaluated within a simulation environment. Physical control of real-world roads is outside the current project scope.

## Project Objectives

- Investigate the formation and propagation of stop-and-go traffic waves.
- Develop a reproducible and configurable microscopic traffic simulation environment.
- Generate diverse synthetic traffic datasets.
- Predict traffic conditions at 5, 10, and 15-minute horizons.
- Investigate Graph Neural Networks (GNNs) for traffic forecasting.
- Develop Multi-Agent Reinforcement Learning (MARL) based dynamic speed management.
- Compare intelligent controllers against conventional traffic control methods.
- Improve traffic stability, efficiency, and safety.
- Develop an interactive traffic monitoring, simulation, and control dashboard.

## Study Area

Ankara Eskişehir Road — Ümitköy–Söğütözü corridor.

| Parameter | Current D3 Configuration |
|---|---|
| Eastbound length | 9,327.4 m |
| Westbound length | 9,526.1 m |
| Total directional length | 18,853.5 m |
| Road segments | 38 |
| Segments per direction | 19 |
| Nominal segment length | 500 m |
| Lanes per direction | 3 |
| Longitudinal measurement cells | 188 |
| Lane detectors | 564 |
| Simulation ceiling | 82 km/h |
| Simulation step | 0.5 seconds |
| Offline data logging | 10 seconds |

The D3 network represents the main carriageways without ramps or side-road junctions. Categories 3 and 4 use a network of the same corridor with 27 entries, 27 exits and 36 segments. Category 5 uses a new map from Ümitköy to Konya Yolu with seven interchanges and four lanes per direction.

The 82 km/h value is a configured simulation ceiling, not an independently verified legal limit.

## Project Documentation

| Document | Version | Status |
|---|---|---|
| [Literature Review](Literature-Review) | Existing submission | Available |
| [Software Requirements Specification](Software-Requirements-Specification) | V2.2 | Available — 50 pages |
| [Software Design Description](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Software_Design_Description.pdf) | V1.0 | Available — 52 pages |
| [Dataset Description & Preprocessing](Dataset-Description-and-Preprocessing) | V2.1 | Available — 23 pages |
| [Project Work Plan](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Project_Work_Plan.pdf) | V1.0 | Available |
| [Methodology](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Methodology.pdf) | V1.0 | Available |
| [Project Report Appendix A](Project-Report-Appendix) | CENG 407 | Available — 3 pages |
| [CENG 407 Final Project Report](Final-Project-Report) | V1.0 | Available — 44 pages |
| [CENG 407 Project Presentation](Project-Presentation) | December 2026 | Available — 23 slides |
| [Simulation Results](Simulation-Results) | Categories 1–5 | Updated December 26, 2026 |

## Academic Reports

- [Literature Review PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Literature_Review.pdf)
- [Software Requirements Specification V2.2 PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/SRS.pdf)
- [Software Design Description V1.0 PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Software_Design_Description.pdf)
- [Dataset Description & Preprocessing V2.1 PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Dataset_Description_and_Preprocessing.pdf)
- [Project Work Plan V1.0 PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Project_Work_Plan.pdf)
- [Methodology V1.0 PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Methodology.pdf)
- [Project Report Appendix A PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Project_Report_Appendix_A.pdf)
- [CENG 407 Final Project Report PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Final_Project_Report.pdf)
- [CENG 407 Project Presentation PDF](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/files/CENG407_Project_Presentation.pdf)

## Simulation Dataset Development

| Dataset | Description | Status |
|---|---|---|
| D1 | Initial eastbound incident and rule-based VSL prototype | Historical experiments |
| D2 | Detailed road network with ramps, junctions and road public transport | Exploratory development |
| D3 | Bidirectional main-road traffic dataset | 94 supported run configurations |
| v2 | Second-generation simulator: 11 vehicle classes, rubbernecking, late merging; Category 2 accident scenarios | 210 runs (21 scenarios × 10 seeds) |
| Category 3 | Junctions and side roads on the network with real entries and exits | 205 runs, 610,200-row learning table |
| Category 4 | Ramps, weaving and lane drop | 238 runs, 616,680-row learning table |
| Category 5 | Demand that changes over time, new road map | 236 runs, 876,960-row learning table |

The D3 dataset includes 70 main-scenario runs and 24 parameter-sweep runs.

Six selected configurations were re-run with one-second vehicle trajectory recording. These are not counted as additional independent experiments.

The previously reported total of 106 configurations remains subject to raw archive verification.

The v2 accident dataset compares 16 crash variants with no-crash twins on the same seeds. The simulator is in [`simulation/sumo-eskisehir-road/`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/main/simulation/sumo-eskisehir-road). In total there are **983 recorded runs**; the results are summarised in [Simulation Results](Simulation-Results).

## Simulation Scenario Catalogue

The project includes 78 planned simulation scenarios across 10 categories.

| Category | Description | Scenarios |
|---|---|---:|
| 1.x | Main-road normal traffic | 7 |
| 2.x | Accidents and road obstructions | 6 |
| 3.x | Junctions and side roads | 6 |
| 4.x | Connections and ramps | 6 |
| 5.x | Time-varying traffic | 5 |
| 6.x | Vehicle types and environmental conditions | 4 |
| 7.x | AI and system robustness | 4 |
| 8.x | Combined and advanced scenarios | 4 |
| 9.x | Segment-level speed management | 18 |
| 10.x | Road vehicle diversity | 18 |
| **Total** | | **78** |

Categories 1–5 (30 of 78 scenarios) are simulated and documented. Categories 1–4 are in the main branch; Category 5 is in [`sim/cat5-time-varying-demand`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/sim/cat5-time-varying-demand) and not merged yet. The remaining cases will be implemented and evaluated progressively.

## Proposed System Architecture

```mermaid
flowchart TD
    A[Parametric SUMO Simulation] --> B[TraCI Data Collection]
    B --> C[Data Validation and Preprocessing]
    C --> D[Feature Engineering and Graph Construction]
    D --> E[Spatio-Temporal GNN]
    E --> F[Congestion and Shock-Wave Detection]
    F --> G[MARL Speed Controller]
    G --> H[Safety Filter]
    H --> I[Dynamic Speed Recommendations]
    I --> A
    J[Rule-Based Fallback] --> H
    K[Manual Override] --> H
    C --> L[Interactive Dashboard]
    E --> L
    H --> L
```

This diagram represents the target system architecture. GNN training, MARL development and live control integration remain ongoing.

## Dynamic Speed Management

- Default speed recommendations: 30, 40, 50, 60, 70, 80 and 82 km/h.
- Target control interval: 30 seconds.
- Target live sampling interval: 5 seconds.
- Forecast horizons: 5, 10 and 15 minutes.
- Configurable segment lengths and road topology.
- Safety-filtered speed recommendations.
- Independent driver aggression and VSL compliance parameters.

## Project Website and Dashboard

The project website and the recorded-results simulation dashboard are in the [`website/`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/main/website) folder of the main branch. The website (React, TypeScript, Vite) serves the dashboard (Streamlit) at `/simulation/`. The dashboard in the main branch presents the 747 recorded runs of Categories 1–4 (113 scenario variants); with Category 5 it shows 983 runs (145 variants). It does not run or control SUMO live.

| Dashboard section | Content |
|---|---|
| Overview | Run summary, road map coloured by mean speed with automatic time playback, and a scenario catalogue with filters, scenario descriptions, input differences and averaged results |
| Simulation Replay | Every vehicle animated on its lane over the map and coloured by speed, with sudden-braking and speed-drop events; two runs can be compared on one clock and one view |
| Traffic Heatmap | Speed, density, occupancy and flow per segment over time |
| Time Analysis | Network-level time series and events |
| Roads & Junctions | Segment and junction details on the map |
| Scenario Comparison | Results of scenarios and runs side by side |

- In Categories 1–4 the vehicle animation uses one-second positions in 27 runs and ten-second positions in 443 runs; the other 277 runs show segment speeds. All 236 runs of Category 5 have one-second positions.
- Scenarios are shown with readable names derived from their settings, e.g. *Busy traffic, mixed drivers (20% aggressive), sudden braking (1.7)*.
- The website and the dashboard work without an internet connection: the basemap (OpenStreetMap data around Eskişehir Road), MapLibre GL, deck.gl and the fonts are included in the repository.
- On Windows, `start-site.bat` and `stop-site.bat` in `website/` start and stop the website and the dashboard.
- The SUMO outputs (about 36.9 GB extracted for Categories 1–4) and the generated animation files are not stored in Git; [`website/README.md`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/website/README.md) explains how to download and build them.

Forecasting, live SUMO control, scenario configuration, controller selection and safety-filtered manual intervention are target features.

## GitHub Development Branches

| Branch | Purpose |
|---|---|
| [main](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/main) | Academic documentation, SUMO simulation (Categories 1–4), project website and recorded-results dashboard |
| [sim/cat1-main-road-normal](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/sim/cat1-main-road-normal) | Category 1: main-road traffic, scenario configurations and results |
| [sim/cat2-main-road-accident](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/sim/cat2-main-road-accident) | Category 2: accidents and blocked lanes |
| [sim/cat3-junctions-side-roads](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/sim/cat3-junctions-side-roads) | Category 3: junctions and side roads |
| [sim/cat4-ramps-weaving-lane-drop](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/sim/cat4-ramps-weaving-lane-drop) | Category 4: ramps, weaving and lane drop |
| [sim/cat5-time-varying-demand](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/sim/cat5-time-varying-demand) | Category 5: demand that changes over time, new road map and dashboard support (not merged yet) |
| [feat/dashboard-all-weeks-integration](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/feat/dashboard-all-weeks-integration) | Dashboard support for Categories 1–4 |
| [feat/eskisehir-road-simulation-dashboard](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/feat/eskisehir-road-simulation-dashboard) | First version of the recorded-results dashboard (merged into main) |
| [feat/dashboard-vehicle-animation](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/feat/dashboard-vehicle-animation) | Vehicle animation replay, scenario catalogue and offline maps (merged into main) |

## Technologies

| Category | Technologies |
|---|---|
| Traffic Simulation | Eclipse SUMO, TraCI |
| Geographic Data | OpenStreetMap |
| Programming | Python, TypeScript |
| Data Processing | NumPy, Pandas |
| Artificial Intelligence | PyTorch, GNN, MARL |
| Visualization | Matplotlib, Plotly, PyDeck, MapLibre GL, deck.gl |
| Web Development | React, TypeScript, Vite |
| Interactive Dashboard | Streamlit |
| Version Control | Git, GitHub |

## Academic Deliverables

| Deliverable | Submission Date | Status |
|---|---|---|
| Literature & Related Work | November 15, 2026 | Available |
| Dataset Description & Preprocessing | November 29, 2026 | Revised to V2.1 |
| Project Plan | December 13, 2026 | Available — V1.0 |
| Methodology | December 13, 2026 | Available — V1.0 |
| Project Report Appendix | December 25, 2026 | Available |
| Final Report Submission | December 25, 2026 | Available — V1.0 |
| Baseline Results Demo | December 28, 2026 | Upcoming — [slides available](Project-Presentation) |

## Current Project Progress

- [x] Literature review
- [x] Software requirements specification
- [x] Initial SUMO simulation environment
- [x] Initial rule-based control prototype
- [x] Category 1 scenario configurations
- [x] Initial synthetic traffic dataset generation
- [x] Full 78-scenario catalogue documentation
- [x] SRS V2.2 revision
- [x] Dataset Description & Preprocessing V2.1 revision
- [x] Initial recorded-results dashboard implementation
- [x] Project Work Plan V1.0 and Methodology V1.0
- [x] Vehicle animation replay of the trajectory-recorded runs
- [x] Offline website and dashboard (local basemap, libraries and fonts)
- [x] Category 2 accident scenarios simulated without control (v2 simulator, 210 runs)
- [x] Category 3 junction and side-road scenarios (205 runs)
- [x] Category 4 ramp, weaving and lane-drop scenarios (238 runs)
- [x] Category 5 time-varying demand scenarios on the new road map (236 runs)
- [x] Rule-based and predictive speed control compared with no control in selected scenarios
- [x] Software Design Description V1.0
- [x] Project Report Appendix A and CENG 407 Final Project Report
- [x] CENG 407 project presentation
- [ ] Complete all 78 simulation scenarios
- [ ] Raw dataset verification
- [ ] Machine-learning-ready preprocessing
- [ ] GNN forecasting model training
- [ ] MARL controller development
- [ ] Target safety filter implementation and verification
- [ ] Comparative controller evaluation
- [ ] Live dashboard integration
- [ ] Final system evaluation

## Project Team

| Name | Student ID |
|---|---|
| Enes Kaan Çağlar — Team Leader | 202111074 |
| Ömer Alpşahin | 202211006 |
| Gökhan Güler | 202311039 |
| Ege Yüce | 202311088 |
| Şükrü Yavuz Yardımcı | 202211073 |
| Bora Kavuncu | 202311044 |

## Academic Advisors

- Asst. Prof. Dr. Abdülkadir GÖRÜR
- Asst. Prof. Dr. Serdar ARSLAN

---

SRS V2.2 and Dataset Description & Preprocessing V2.1 constitute the current technical documentation baseline. Implementation status and experimental results will be updated as additional evidence becomes available.

