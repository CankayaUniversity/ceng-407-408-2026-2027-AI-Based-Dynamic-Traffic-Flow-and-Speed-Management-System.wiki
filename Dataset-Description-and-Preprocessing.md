
# Dataset Description & Preprocessing

**Course:** CENG 407–408  
**Version:** 2.1  
**Revision date:** December 4, 2026  
**Document length:** 23 pages  
**Status:** Current dataset documentation baseline

## Overview

The project follows a simulation-first data strategy based on Eclipse SUMO and TraCI.

The dataset documentation describes the study corridor, synthetic data generation, simulation scenarios, vehicle and driver characteristics, data structures, preprocessing, exploratory evidence, augmentation, ethical considerations, and machine learning preparation.

This document is aligned with SRS V2.1.

## Data Sources

| Source | Purpose | Status |
|---|---|---|
| OpenStreetMap | Road geometry and network information | Used |
| Eclipse SUMO | Microscopic traffic simulation | Used |
| TraCI | Simulation measurements and control interface | Used |
| METR-LA | Traffic forecasting benchmark | Candidate |
| PeMS-BAY | Traffic forecasting benchmark | Candidate |
| PeMSD4 / PeMSD8 | Traffic flow forecasting | Candidate |
| highD | Vehicle trajectory analysis | Candidate |
| IBB Open Traffic Data | Local traffic research | Candidate |
| KGM / Industrial Partners | Field calibration | Conditional |

No measured local traffic dataset has been integrated into D3.

## Dataset Evolution

| Dataset | Description | Status |
|---|---|---|
| D1 | Initial 14-segment eastbound incident and rule-based speed control prototype | Historical |
| D2 | Detailed network including junctions, ramps and road public transport | Exploratory |
| D3 | Bidirectional main-road traffic dataset | Primary offline dataset |

The three datasets represent separate development configurations and must not be treated as a single homogeneous dataset.

## Primary Dataset — D3

| Parameter | Value |
|---|---|
| Study Area | Ankara Eskişehir Road |
| Corridor | Ümitköy–Söğütözü |
| Eastbound length | 9,327.4 m |
| Westbound length | 9,526.1 m |
| Total directional length | 18,853.5 m |
| Segments | 38 |
| Segments per direction | 19 |
| Nominal segment length | 500 m |
| Longitudinal cells | 188 |
| Lane detectors | 564 |
| Lanes per direction | 3 |
| Simulation step | 0.5 s |
| Offline logging interval | 10 s |
| Warm-up period | 600 s |
| Measurement period | 3,600 s |
| Maximum drain period | 1,200 s |
| Simulation ceiling | 82 km/h |
| Main car-following model | Krauss |
| Lane-changing model | SL2015 |
| Control method | No Control |

Cell and detector counts are derived from the inspected network and measurement-generation code. Raw archive verification remains pending.

## Dataset Size and Run Configurations

| Experiment | Configurations |
|---|---:|
| Seven main scenarios × ten seeds | 70 |
| Six chaos ratios × two demand levels × two seeds | 24 |
| **Supported independent configurations** | **94** |
| Selected trajectory re-runs | 6, not additional independent configurations |

An earlier report stated 106 runs. The additional 12 configurations require raw archive verification.

The simulation branch contains code, configurations, analysis figures and aggregate results.

Raw SUMO outputs are distributed separately because of their size. Download and extraction instructions are maintained in the dashboard branch README.

[Raw dataset access instructions](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/website/README.md)

## Complete Simulation Scenario Catalogue

| Category | Scenario IDs | Description | Count |
|---|---|---|---:|
| 1.x | 1.1–1.7 | Main-road normal traffic | 7 |
| 2.x | 2.1–2.6 | Accidents and road obstructions | 6 |
| 3.x | 3.1–3.6 | Junctions and side roads | 6 |
| 4.x | 4.1–4.6 | Connections and ramps | 6 |
| 5.x | 5.1–5.5 | Time-varying traffic | 5 |
| 6.x | 6.1–6.4 | Vehicle and environmental conditions | 4 |
| 7.x | 7.1–7.4 | AI and system robustness | 4 |
| 8.x | 8.1–8.4 | Combined and advanced scenarios | 4 |
| 9.x | 9.1–9.18 | Segment-level speed management | 18 |
| 10.x | 10.1–10.18 | Road vehicle diversity | 18 |
| **Total** | | | **78** |

All 78 scenario definitions are included individually in the full Dataset V2.1 report.

Category 1 has documented configurations and uncontrolled simulation results. Historical D1 and exploratory D2 work do not establish completion of all incident, junction and ramp scenarios.

**Update after V2.1 (December 26, 2026):** Categories 2–5 have been simulated since this document was written. See [Simulation Results](Simulation-Results).

## Implemented Category 1 Scenarios

| ID | Scenario | Demand (veh/h/direction) | Seeds |
|---|---|---:|---:|
| 1.1 | Calm, rule-following drivers | 1,800 | 10 |
| 1.2 | Aggressive drivers and frequent lane changes | 1,800 | 10 |
| 1.3 | Normal daily traffic | 3,600 | 10 |
| 1.4 | Normal traffic with mixed drivers | 3,600 | 10 |
| 1.5 | Heavy traffic with calm drivers | 5,100 | 10 |
| 1.6 | Heavy traffic with aggressive drivers | 5,100 | 10 |
| 1.7 | Sudden braking and traffic waves | 4,400 | 10 |

## Vehicle Classes

Current D3 vehicle distribution:

| Vehicle Class | Assumed Share |
|---|---:|
| Passenger car | 82% |
| Motorcycle | 4% |
| Bus | 4% |
| Truck | 6% |
| Semi-trailer | 4% |

The extended road vehicle catalogue also includes taxis, minibuses, light commercial vehicles, articulated buses and emergency vehicles.

Vehicle distributions and driver parameters are simulation assumptions, not direct measurements of the study corridor.

## Driver Behaviour

The simulation models calm, normal and aggressive driving profiles, together with attentive and distracted driving states.

The chaos ratio is the project-defined aggressive-driver parameter. Its experimental values are 0%, 20%, 40%, 60%, 80% and 100%.

VSL compliance is a separate variable with experimental values of 0%, 25%, 50%, 75% and 100%.

## Dataset Structure

| File | Description |
|---|---|
| manifest.json | Run configuration and SUMO command |
| segment_metrics.csv | Segment-level traffic measurements |
| cell_metrics.csv | Fine-grained traffic measurements |
| cells.json | Spatial cell definitions |
| fcd.xml.gz | Vehicle-level observations |
| trajectories.csv.gz | One-second trajectories for selected runs |
| tripinfo.xml | Vehicle trip information |
| lanechanges.xml.gz | Lane-change events |
| ssm.xml.gz | Surrogate safety measurements |
| collisions.xml | SUMO collision records |
| events.csv | Simulation events |
| waves.csv | Detected congestion and wave events |
| control_log.csv | Controller records |
| run_summary.json | Run-level summary indicators |
| run_summary.csv | Tabular run-level summary indicators |

## Principal Data Features

- Simulation time and run identifier.
- Segment and direction identifiers.
- Mean speed (km/h).
- Traffic flow (vehicles/hour).
- Traffic density (vehicles/km/lane).
- Occupancy (%).
- Vehicle counts and speed variation.
- Vehicle trajectories and lane changes.
- Travel time and insertion delay.
- Congestion events and traffic waves.
- TTC, DRAC and other safety indicators.

Some derived features still require implementation or verification before machine learning export.

## Data Cleaning and Preprocessing

```mermaid
flowchart TD
    A[SUMO Raw Outputs] --> B[Run Manifest and Schema Validation]
    B --> C[Measurement Window Selection]
    C --> D[Data Cleaning and Validity Masks]
    D --> E[Temporal and Spatial Aggregation]
    E --> F[Feature Engineering]
    F --> G[Seed-Based Dataset Partitioning]
    G --> H[Training-Only Normalization]
    H --> I[Graph-Based Forecasting Dataset]
    I --> J[GNN Training and Evaluation]
    A --> K[Interactive SUMO Episodes]
    K --> L[MARL Training]
```

The documented and proposed pipeline includes warm-up filtering, unit conversion, temporal alignment, spatial aggregation, missing-value handling, duplicate detection, physical validity checks, feature engineering and training-only normalization.

Confirmed empty roads, measured zero speeds and missing observations must be represented separately.

## Exploratory Simulation Results

Published aggregate results for Category 1:

| Scenario | Mean Congestion Events | Mean Backward Waves |
|---|---:|---:|
| 1.1 | 0 | 0 |
| 1.2 | 0 | 0 |
| 1.3 | 0 | 0 |
| 1.4 | 0 | 0 |
| 1.5 | 1.6 | 0 |
| 1.6 | 0.1 | 0 |
| 1.7 | 22.4 | 5.3 |

Each scenario is summarized over ten seeds.

These results describe uncontrolled traffic behavior. They do not demonstrate the effectiveness of GNN-based prediction or MARL speed control.

Additional parameter-sweep results, historical D1 experiments and limitations are included in the full dataset report.

## Machine Learning Preparation

The D3 graph consists of 38 nodes and 36 directed downstream links.

The two carriageways are separate directed chains in the current network.

The proposed forecasting configuration includes:

- Ten-minute historical input window.
- Forecast horizons of 5, 10 and 15 minutes.
- Segment-level speed, flow, density and occupancy.
- Derived temporal and neighboring-segment features.
- Validity masks.
- Versioned graph topology.
- Training-only scaling.

## Proposed Dataset Split

| Partition | Core Runs | Sweep Runs | Total |
|---|---:|---:|---:|
| Training | 49 | 24 | 73 |
| Validation | 7 | 0 | 7 |
| Test | 14 | 0 | 14 |
| **Total** | **70** | **24** | **94** |

The proposed split groups runs globally by seed before constructing time windows.

Core seeds 1–7 are assigned to training, seed 8 to validation, and seeds 9–10 to testing.

Additional independent sweep validation and test seeds are required.

The split is a documented design and has not yet been verified against the complete raw dataset.

## Reinforcement Learning Data

Fixed-limit D3 outputs support traffic forecasting and uncontrolled reference analysis.

MARL training requires new interactive simulation episodes containing states, actions, rewards, next states and termination flags.

Raw and safety-filtered actions must be logged separately.

## Data Augmentation

The project uses simulation-based data diversification.

- Random seed variation.
- Traffic demand variation.
- Driver behavior variation.
- Aggressive-driver ratio variation.
- Vehicle distribution variation.
- Sudden-braking events.
- Planned incident and bottleneck scenarios.
- Planned sensor noise and missing-data tests.
- Planned environmental and topology variations.

Augmentation methods must preserve experimental traceability and prevent data leakage.

## Ethics and Privacy

The current local datasets contain synthetic simulation data.

Simulation vehicle identifiers do not represent real people or license plates.

OpenStreetMap attribution and applicable data license requirements must be respected.

Future external traffic data must be processed under authorized data-sharing arrangements and applicable privacy requirements.

Simulation results must not be represented as proven real-world safety improvements.

## Current Limitations

- Local real-world calibration has not been completed.
- Category 1 excludes ramps and junction bottlenecks.
- Severe congestion remains limited in the main-road configuration.
- The complete scenario catalogue is not yet implemented.
- Raw archive counts and quality require verification.
- Surrogate safety metrics have known measurement limitations.
- Machine learning preprocessing and held-out evaluation remain ongoing.

## Full Dataset Document

[View Dataset Description & Preprocessing V2.1 — PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Dataset_Description_and_Preprocessing.pdf)

## Related Documentation

- [Home](Home)
- [Software Requirements Specification](Software-Requirements-Specification)
- [Literature Review](Literature-Review)
