# Project Plan

**AI-Based Dynamic Traffic Flow and Speed Management System**

Çankaya University — Department of Computer Engineering  
CENG 407–408 Graduation Project | 2026–2027

---

## 1. Project Gantt Chart

![Project Gantt Chart](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/main/Project-Gantt-Chart.svg)

The project is organized into eight work packages covering two academic semesters, from October 2026 to June 2027.

- **Blue:** CENG 407 — Research, system design and prototype development.
- **Green:** CENG 408 — Implementation, AI training, integration and validation.
- **Gray:** Semester break.

> Spring 2027 dates are tentative and subject to the official CENG 408 academic schedule.

---

## 2. Project Objectives

The project aims to develop an AI-based traffic management system that predicts emerging congestion and generates dynamic, segment-level speed recommendations for signal-free arterial roads.

The main objectives are:

- Predict traffic conditions 5, 10 and 15 minutes ahead.
- Detect and reduce stop-and-go traffic waves.
- Develop Graph Neural Network (GNN) based traffic forecasting models.
- Develop Multi-Agent Reinforcement Learning (MARL) based speed controllers.
- Improve traffic stability, efficiency and safety.
- Reduce unnecessary fuel consumption and CO2 emissions.
- Develop a web-based traffic monitoring and visualization dashboard.
- Evaluate the proposed methods against conventional traffic control approaches.

The project follows a simulation-first approach using Eclipse SUMO and TraCI. The current primary simulation configuration covers the bidirectional Ümitköy–Söğütözü corridor on Ankara's Eskişehir Road, with 38 road segments and approximately 18.85 km of combined directional length.

Real-world traffic control is outside the current project scope.

---

## 3. Work Packages

| ID | Work Package | Start | End | Team Members |
|---|---|---|---|---|
| WP1 | Project Management and Requirements | Oct 2026 | Jun 2027 | Enes, Ömer, Şükrü |
| WP2 | SUMO Simulation and Scenario Development | Oct 2026 | Mar 2027 | Enes, Gökhan |
| WP3 | Dataset and Preprocessing | Nov 2026 | Feb 2027 | Gökhan, Ömer |
| WP4 | GNN Forecasting and Shock-Wave Detection | Dec 2026 | Mar 2027 | Enes, Şükrü |
| WP5 | MARL Control and Safety Filter | Dec 2026 | Apr 2027 | Enes, Gökhan |
| WP6 | Website and Live Dashboard | Nov 2026 | May 2027 | Ege, Bora |
| WP7 | Benchmarking, Testing and Validation | Mar 2027 | May 2027 | Ömer, Şükrü, Gökhan, Bora |
| WP8 | Reporting and Presentation | Dec 2026 / Apr 2027 | Dec 2026 / Jun 2027 | All team members |

### WP1 — Project Management and Requirements

**Duration:** October 2026 – June 2027

**Responsible Members:** Enes Kaan Çağlar, Ömer Alpşahin, Şükrü Yavuz Yardımcı

**Tasks:**

- Project proposal and scope definition.
- Literature review and related work.
- Software Requirements Specification preparation.
- Project planning and progress monitoring.
- Methodology documentation.
- GitHub repository and Wiki management.
- Coordination with academic advisors.
- Revision of project documentation during CENG 408.

**Deliverables:**

- Project Proposal
- Literature Review
- Software Requirements Specification
- Project Work Plan
- Methodology
- Revised project documentation

### WP2 — SUMO Simulation and Scenario Development

**Duration:** October 2026 – March 2027

**Responsible Members:** Enes Kaan Çağlar, Gökhan Güler

**Tasks:**

- Import road geometry from OpenStreetMap.
- Develop and validate the SUMO road network.
- Define road segments and measurement cells.
- Configure vehicle types and driver behavior profiles.
- Develop low, medium and high traffic demand scenarios.
- Simulate incidents, lane closures and sudden braking.
- Model aggressive driver ratios and driver compliance.
- Progressively implement the 78-case simulation catalogue.
- Generate reproducible simulation outputs.

**Deliverables:**

- D1, D2 and D3 simulation configurations
- SUMO network and route files
- Scenario configuration files
- Simulation execution scripts
- Traffic simulation datasets

### WP3 — Dataset and Preprocessing

**Duration:** November 2026 – February 2027

**Responsible Members:** Gökhan Güler, Ömer Alpşahin

**Tasks:**

- Collect segment-level and vehicle-level simulation data.
- Verify raw dataset archives.
- Validate dataset completeness and consistency.
- Reconcile the historical 106-run claim with the 94 supported configurations.
- Handle missing and invalid measurements.
- Develop feature engineering methods.
- Prepare training, validation and test datasets.
- Prevent data leakage through seed-based splitting.
- Generate graph-based machine learning inputs.
- Prepare METR-LA and PeMS-BAY benchmark loaders.

**Deliverables:**

- Dataset Description and Preprocessing document
- Data validation pipeline
- Processed training datasets
- Dataset split manifests
- Feature extraction modules

### WP4 — GNN Forecasting and Shock-Wave Detection

**Duration:** December 2026 – March 2027

**Responsible Members:** Enes Kaan Çağlar, Şükrü Yavuz Yardımcı

**Tasks:**

- Construct the road network graph.
- Develop persistence and damped-trend baselines.
- Evaluate LSTM and GRU forecasting models.
- Investigate STGCN, DCRNN and Graph WaveNet architectures.
- Predict traffic speed, flow and congestion risk.
- Generate forecasts for 5, 10 and 15-minute horizons.
- Detect emerging traffic shock waves.
- Evaluate and select the final forecasting model.

**Deliverables:**

- Forecasting model implementations
- Trained model checkpoints
- Congestion prediction module
- Shock-wave detection module
- Forecasting benchmark results

### WP5 — MARL Control and Safety Filter

**Duration:** December 2026 – April 2027

**Responsible Members:** Enes Kaan Çağlar, Gökhan Güler

**Tasks:**

- Develop a SUMO-based reinforcement learning environment.
- Define agent observations, actions and reward functions.
- Investigate MAPPO and DQN-based MARL approaches.
- Develop segment-level dynamic speed control.
- Implement rule-based fallback control.
- Implement Feedback MTFC and SPECIALIST-like controllers.
- Develop and verify the deterministic safety filter.
- Implement Normal, Fallback, Safe and Override operating modes.
- Train and evaluate MARL policies.
- Integrate forecasting outputs into speed control decisions.

**Deliverables:**

- Reinforcement learning environment
- MARL controller
- Baseline controllers
- Safety filter module
- Trained policy checkpoints

### WP6 — Website and Live Dashboard

**Duration:** November 2026 – May 2027

**Responsible Members:** Ege Yüce, Bora Kavuncu

**Tasks:**

- Develop the public project website.
- Design the traffic monitoring dashboard.
- Implement geographic traffic visualization.
- Develop recorded simulation replay.
- Visualize speed, density, occupancy and flow.
- Implement scenario comparison and traffic heatmaps.
- Develop REST API and WebSocket integration.
- Integrate live traffic forecasts and speed recommendations.
- Implement operator interaction and alert mechanisms.
- Develop report and result export functionality.

**Deliverables:**

- Project website
- Interactive simulation dashboard
- Live monitoring interface
- REST API and WebSocket integration
- User interface documentation

### WP7 — Benchmarking, Testing and Validation

**Duration:** March 2027 – May 2027

**Responsible Members:** Ömer Alpşahin, Şükrü Yavuz Yardımcı, Gökhan Güler, Bora Kavuncu

**Tasks:**

- Develop unit and integration tests.
- Validate forecasting model performance.
- Verify safety filter constraints.
- Compare conventional and AI-based controllers.
- Execute the proposed staged 372-configuration benchmark.
- Evaluate different traffic demand and driver behavior conditions.
- Perform robustness and fault-injection tests.
- Conduct model ablation studies.
- Analyze results across independent simulation seeds.
- Verify functional and non-functional requirements.

**Deliverables:**

- Test reports
- Comparative benchmark results
- Performance evaluation figures
- Requirements verification matrix
- Experimental results and analysis

### WP8 — Reporting and Presentation

**Duration:** December 2026 and April – June 2027

**Responsible Members:** All team members

**Tasks:**

- Prepare the CENG 407 final project report.
- Complete the mandatory Project Report Appendix.
- Prepare the CENG 407 prototype demonstration.
- Prepare the CENG 408 midterm demonstration.
- Document final experimental results.
- Prepare installation, user and API documentation.
- Develop the project poster.
- Produce the project demonstration video.
- Prepare the final jury presentation.
- Publish the final project release.

**Deliverables:**

- CENG 407 Final Report
- CENG 408 Final Report
- Project Report Appendix
- Project Poster
- Demonstration Video
- Final Presentation
- GitHub Final Release

---

## 4. Project Team and Responsibilities

| Team Member | Student ID | Primary Responsibility |
|---|---|---|
| Enes Kaan Çağlar | 202111074 | Team Leader, Simulation, GNN and MARL Development |
| Ömer Alpşahin | 202211006 | Requirements Engineering, Dataset Processing and Validation |
| Gökhan Güler | 202311039 | Simulation, Dataset Development and MARL Control |
| Ege Yüce | 202311088 | Website, Dashboard and Live Integration |
| Şükrü Yavuz Yardımcı | 202211073 | Requirements Engineering, Forecasting and Testing |
| Bora Kavuncu | 202311044 | Website, Dashboard and System Testing |

### Academic Advisors

- Asst. Prof. Dr. Abdülkadir GÖRÜR
- Asst. Prof. Dr. Serdar ARSLAN

---

## 5. Responsibility Assignment Matrix (RACI)

| Work Package | Enes | Gökhan | Ömer | Şükrü | Ege | Bora |
|---|---|---|---|---|---|---|
| WP1 — Management and Requirements | A/R | C | R | R | C | C |
| WP2 — SUMO Simulation | A/R | R | C | C | I | I |
| WP3 — Dataset and Preprocessing | C | A/R | R | C | C | I |
| WP4 — GNN Forecasting | A/R | C | C | R | I | I |
| WP5 — MARL and Safety | A/R | R | C | C | I | I |
| WP6 — Website and Dashboard | C | C | I | I | A/R | R |
| WP7 — Testing and Validation | C | R | A/R | R | C | R |
| WP8 — Reporting and Presentation | A/R | R | R | R | R | R |

**Legend:**

- **R — Responsible:** Performs the assigned tasks.
- **A — Accountable:** Owns the work package and its final approval within the team.
- **C — Consulted:** Provides technical input and support.
- **I — Informed:** Receives progress updates.

---

## 6. Project Milestones

| ID | Milestone | Target Date | Course |
|---|---|---|---|
| M1 | Literature Review | 15 November 2026 | CENG 407 |
| M2 | Software Requirements Specification and D1 Prototype | 25 November 2026 | CENG 407 |
| M3 | Dataset Description and Preprocessing | 29 November 2026 | CENG 407 |
| M4 | Project Work Plan | 13 December 2026 | CENG 407 |
| M5 | Methodology | 13 December 2026 | CENG 407 |
| M6 | Appendix A and Final Report | 25 December 2026 | CENG 407 |
| M7 | Baseline Demo and Presentation | 28 December 2026 | CENG 407 |
| M8 | Dataset Audit and ML Pipeline | Late February 2027 | CENG 408 |
| M9 | GNN Benchmark and Safety Filter | Late March 2027 | CENG 408 |
| M10 | MARL and Live Dashboard Midterm Demo | Mid-April 2027 | CENG 408 |
| M11 | Benchmarking and Validation Freeze | Mid-May 2027 | CENG 408 |
| M12 | Final Report, Poster, Video and Jury Demo | Early June 2027 | CENG 408 |

The CENG 408 milestone dates are provisional and will be revised according to the official academic schedule.

---

## 7. Work Package Dependencies

The primary development sequence is:

**WP2 → WP3 → WP4 → WP5 → WP7 → WP8**

- Simulation outputs provide the foundation for dataset development.
- Validated datasets are required for GNN training.
- Forecasting outputs provide observations for MARL-based control.
- Controller development must be completed before final comparative benchmarking.
- Experimental results are required for the final academic report.

WP1 continues throughout both semesters.

WP6 is developed in parallel with the simulation and artificial intelligence components, followed by live system integration.

---

## 8. Project Evaluation

The proposed system will be evaluated using the following traffic, forecasting, safety and environmental performance indicators.

| Category | Evaluation Metrics |
|---|---|
| Forecasting | MAE, RMSE, MAPE, F1-score |
| Traffic Efficiency | Average travel time, waiting time, throughput |
| Traffic Stability | Speed standard deviation, stop-and-go events, queue length |
| Safety | Time-to-Collision (TTC), Deceleration Rate to Avoid a Crash (DRAC) |
| Environmental Impact | Fuel consumption, CO2 emissions |
| System Performance | Inference latency, controller response time, dashboard performance |

The following control approaches will be compared under matched simulation conditions:

1. No Control
2. Rule-Based Variable Speed Limits
3. Feedback MTFC
4. SPECIALIST-like Controller
5. Multi-Agent Reinforcement Learning (MARL)

---

## 9. Risk Management

| Risk | Mitigation Strategy |
|---|---|
| Limited access to real traffic data | Simulation-first development using synthetic datasets |
| Insufficient computational resources | GPU-assisted training and controlled simulation parallelism |
| Unstable MARL training | Reward optimization, baseline comparison and staged training |
| Unsafe speed recommendations | Deterministic safety filter and rule-based fallback |
| Low driver compliance | Evaluation across different driver behavior and compliance configurations |
| Dataset inconsistencies | Raw archive verification, schema validation and reproducible preprocessing |
| Integration delays | Modular architecture and predefined API contracts |
| Schedule delays | Work package prioritization and regular progress reviews |

---

## 10. Sustainable Development Goals

The project contributes to the following United Nations Sustainable Development Goals:

| SDG | Contribution |
|---|---|
| SDG 3 — Good Health and Well-being | Investigating reductions in traffic safety risks and sudden braking |
| SDG 9 — Industry, Innovation and Infrastructure | AI-based intelligent transportation infrastructure |
| SDG 11 — Sustainable Cities and Communities | Improving urban mobility and traffic flow stability |
| SDG 13 — Climate Action | Investigating reductions in fuel consumption and CO2 emissions |

---

## 11. Project Management and Version Control

The project is managed through GitHub using:

- Work package-based issue tracking.
- Feature and documentation branches.
- Pull requests and peer reviews.
- Weekly team coordination meetings.
- Regular academic advisor reviews.
- Version-controlled project documentation.
- Reproducible simulation configurations.
- Milestone-based progress monitoring.

The project plan will be reviewed and updated throughout CENG 407 and CENG 408.

---

## 12. Academic Documentation

The complete academic Project Work Plan contains detailed work package definitions, responsibility assignments, project milestones, Gantt charts, engineering constraints, sustainability objectives and risk management strategies.

### Full Project Work Plan

[Download Project Work Plan V1.0 (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Project_Work_Plan.pdf)

### Related Documentation

- [Literature Review](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/wiki/Literature-Review)
- [Software Requirements Specification](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/wiki/Software-Requirements-Specification)
- [Dataset Description and Preprocessing](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/wiki/Dataset-Description-and-Preprocessing)
- [Main Project Repository](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System)

---

**Çankaya University — Department of Computer Engineering**

**CENG 407–408 | Academic Year 2026–2027**
