
# AI-Based Dynamic Traffic Flow and Speed Management System

Welcome to the official documentation wiki of our CENG 407–408 graduation project.

**Çankaya University**  
**Department of Computer Engineering**  
**Academic Year: 2026–2027**

## Project Overview

The project investigates an AI-based dynamic speed management system designed to reduce stop-and-go traffic waves on signal-free arterial roads.

The proposed approach combines microscopic traffic simulation, short-term traffic forecasting, congestion detection, and intelligent speed control.

Our primary study area is Ankara Eskişehir Road, between Ümitköy and Söğütözü.

## Project Objectives

- Investigate the formation and propagation of stop-and-go traffic waves.
- Develop a realistic and reproducible microscopic traffic simulation environment.
- Generate synthetic traffic datasets under different traffic conditions.
- Predict short-term traffic speed, flow, and congestion risk.
- Investigate Graph Neural Networks (GNNs) for traffic forecasting.
- Develop Multi-Agent Reinforcement Learning (MARL) based dynamic speed control strategies.
- Compare intelligent speed management approaches against conventional control methods.
- Evaluate traffic efficiency, stability, safety, and environmental indicators.
- Develop a web-based traffic monitoring and visualization dashboard.

## Project Documentation

| Document | Status |
|---|---|
| [Literature & Related Work](Literature-Review) | Available |
| [Software Requirements Specification](Software-Requirements-Specification) | Available |
| [Dataset Description & Preprocessing](Dataset-Description-and-Preprocessing) | Available — V1.0 |
| Project Work Plan | Upcoming |
| Methodology | Upcoming |
| Project Report Appendix | Upcoming |
| Final Project Report | Upcoming |

## Academic Reports (PDF)

- [Literature Review](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Literature_Review.pdf)
- [Software Requirements Specification](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/SRS.pdf)
- [Dataset Description & Preprocessing](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Dataset_Description_and_Preprocessing.pdf)

## Academic Deliverables

| Deliverable | Submission Date | Status |
|---|---|---|
| Literature & Related Work | November 15, 2026 | Available |
| Dataset Description & Preprocessing | November 29, 2026 | Available — V1.0 |
| Project Plan | December 13, 2026 | Upcoming |
| Methodology | December 13, 2026 | Upcoming |
| Project Report Appendix | December 25, 2026 | Upcoming |
| Final Report Submission | December 25, 2026 | Upcoming |
| Baseline Results Demo | December 28, 2026 | Upcoming |

## Dataset Development

The project follows a simulation-first data strategy using Eclipse SUMO and TraCI.

| Dataset | Description | Status |
|---|---|---|
| D1 | Initial accident and rule-based speed control prototype | Initial experiments conducted |
| D2 | Detailed corridor simulation including ramps and public transport | Exploratory simulation |
| D3 | Primary bidirectional main-road simulation dataset | 106 reported simulation runs |

The project includes a broader simulation scenario catalogue covering categories 1.x–10.x.

The current primary dataset covers scenarios 1.1–1.7 and additional driver behaviour experiments. The remaining scenario categories will be implemented progressively.

All current local traffic measurements are synthetically generated. Real-world traffic measurements have not yet been integrated.

## Proposed System Architecture

```mermaid
flowchart TD
    A[SUMO Traffic Simulation] --> B[TraCI Data Collection]
    B --> C[Data Preprocessing]
    C --> D[Feature Engineering]
    D --> E[GNN Traffic Forecasting]
    E --> F[Congestion and Shock Wave Detection]
    F --> G[MARL Speed Control]
    G --> H[Safety Filter]
    H --> I[Dynamic Speed Recommendations]
    I --> A
    C --> J[Web Dashboard]
    E --> J
    H --> J
```

The diagram represents the intended system architecture. The machine learning components and live dashboard integration remain under development.

## Technologies

| Category | Technologies |
|---|---|
| Traffic Simulation | Eclipse SUMO, TraCI |
| Geographic Data | OpenStreetMap |
| Programming | Python, TypeScript |
| Data Processing | NumPy, Pandas |
| Artificial Intelligence | PyTorch, GNN, MARL |
| Data Visualization | Matplotlib |
| Web Development | React, TypeScript, Vite |
| Version Control | Git, GitHub |

## Current Project Progress

- [x] Literature review
- [x] Software requirements specification
- [x] Initial SUMO simulation environment
- [x] Initial rule-based speed control experiments
- [x] Initial synthetic traffic dataset generation
- [x] Dataset Description & Preprocessing V1.0
- [x] Initial project website
- [ ] Complete simulation scenario catalogue
- [ ] Raw dataset verification
- [ ] Exploratory data analysis
- [ ] Machine-learning-ready preprocessing
- [ ] Traffic forecasting model development
- [ ] MARL controller development
- [ ] Comparative baseline experiments
- [ ] Live dashboard integration
- [ ] Final system evaluation

## Project Team

| Name | Student ID | Responsibility |
|---|---|---|
| Enes Kaan Çağlar | 202111074 | Team Leader / SUMO Simulation |
| Ömer Alpşahin | 202211006 | Requirements Documentation |
| Gökhan Güler | 202311039 | SUMO Simulation |
| Ege Yüce | 202311088 | Website and Dashboard |
| Şükrü Yavuz Yardımcı | 202211073 | Requirements Documentation |
| Bora Kavuncu | 202311044 | Website and Dashboard |

## Academic Advisors

- Asst. Prof. Dr. Abdülkadir GÖRÜR
- Asst. Prof. Dr. Serdar ARSLAN

## Project Resources

- [GitHub Repository](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System)
- [Eclipse SUMO](https://eclipse.dev/sumo/)
- [SUMO Documentation](https://sumo.dlr.de/docs/)
- [OpenStreetMap](https://www.openstreetmap.org/)
- [PyTorch](https://pytorch.org/)

---

This wiki is a living documentation resource. Project requirements, simulation configurations, datasets, methodologies, and experimental results will be reviewed and updated throughout CENG 407 and CENG 408.
