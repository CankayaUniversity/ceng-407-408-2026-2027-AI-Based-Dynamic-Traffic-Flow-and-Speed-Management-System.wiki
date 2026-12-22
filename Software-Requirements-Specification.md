
# Software Requirements Specification (SRS)

**Course:** CENG 407–408  
**Current version:** 2.2  
**Revision date:** December 22, 2026  
**Document length:** 50 pages  
**Status:** Current technical requirements baseline

## Document Purpose

The Software Requirements Specification defines the functional, non-functional, data, interface, operational, and evaluation requirements of the AI-Based Dynamic Traffic Flow and Speed Management System.

Version 2.2 revises the wording of the document and adds the Category 2–4 simulation runs (210, 205 and 238 runs) as evidence. All requirement IDs and priorities are unchanged. It preserves the original SRS structure, requirement identifiers, use cases, diagrams, historical prototype results, and academic references while incorporating the approved technical decisions and subsequent simulation development.

## Requirement Summary

| Requirement Type | Count |
|---|---:|
| Functional Requirements | 68 |
| Non-Functional Requirements | 28 |
| Data Requirements | 5 |
| **Total Requirements** | **101** |
| Use Cases | 10 |

## Functional Requirement Groups

| Group | Description |
|---|---|
| FR-1 | Data Collection and Preprocessing |
| FR-2 | Road Segmentation and Feature Engineering |
| FR-3 | Short-Term Traffic Forecasting |
| FR-4 | Congestion and Shock-Wave Detection |
| FR-5 | Dynamic Speed Control |
| FR-6 | Simulation and Experimental Evaluation |
| FR-7 | Dashboard, Logging and User Operations |

## System Architecture

```mermaid
flowchart TD
    A[SUMO Traffic Environment] --> B[TraCI Measurements]
    B --> C[Validation and Feature Engineering]
    C --> D[Graph-Based Traffic Forecasting]
    D --> E[Congestion and Wave Detection]
    E --> F[Multi-Agent Reinforcement Learning]
    F --> G[Safety Filter]
    H[Rule-Based Fallback] --> G
    I[Safe Mode] --> G
    J[Operator Override] --> G
    G --> K[Applied Speed Recommendations]
    K --> A
    B --> L[Dashboard]
    D --> L
    G --> L
```

## Network Configuration

| Parameter | Agreed Configuration |
|---|---|
| Control directions | Eastbound and westbound |
| Reference network | 38 segments |
| Nominal segment length | 500 m |
| Alternative segment lengths | 250 m and 1,000 m |
| Road topology | Configurable |
| Reference speed ceiling | 82 km/h |
| Simulation step | 0.5 seconds |
| Offline measurement interval | 10 seconds |
| Target live sampling interval | 5 seconds |
| Target control interval | 30 seconds |
| Alternative control intervals | 15, 30, 60 and 120 seconds |
| Prediction horizons | 5, 10 and 15 minutes |

The current archived D3 experiments use fixed limits. The existing controller code defaults to a 60-second control period and requires alignment with the 30-second target.

## Traffic Forecasting

The proposed forecasting component uses spatio-temporal traffic observations and road graph information.

### Forecasting Baselines

- Persistence
- Damped Trend
- LSTM
- GRU

### Candidate GNN Models

- STGCN
- DCRNN
- Graph WaveNet

Final model selection will be based on validation performance and reproducible experimental evidence.

## Traffic State Classification

Three traffic states are defined.

| Traffic State | Target Definition |
|---|---|
| Free Flow | Speed at least 70% of the configured ceiling and vehicle-speed standard deviation below 10 km/h |
| Congested | Speed below 40% of the configured ceiling |
| Unstable | Other valid traffic observations |

At the reference ceiling of 82 km/h, the corresponding speed thresholds are 57.4 km/h and 32.8 km/h.

Offline shock-wave detection is a separate process. The existing D3 detector groups cells below 50 km/h for at least 30 seconds.

## Intelligent Speed Control

The target control architecture uses Multi-Agent Reinforcement Learning with Centralized Training and Decentralized Execution (CTDE).

Each controlled road segment is associated with a logical agent.

Candidate algorithms include MAPPO and DQN-based multi-agent approaches. Final algorithm selection is subject to experimental validation.

A centralized AI controller will be evaluated separately under scenario 9.18.

## Control Methods

| Method | Role |
|---|---|
| No Control | Fixed-limit reference |
| Rule-Based VSL | Conventional baseline and fallback |
| SPECIALIST-like Controller | Literature-based comparison |
| Feedback MTFC | Feedback control comparison |
| MARL | Proposed learning-based controller |
| Centralized AI | Additional architectural comparison |

## Safety Constraints

All control modes, including manual override and fallback, must use the same safety filter.

Default permitted speed values:

30, 40, 50, 60, 70, 80 and 82 km/h.

The safety filter prioritizes:

1. Configured and applicable legal ceilings and permitted speed values.
2. Spatial consistency between adjacent segments.
3. Temporal speed changes and anti-oscillation constraints.
4. Deviation from the active controller target.

The absolute speed difference between adjacent segments must not exceed 20 km/h after quantization.

Ordinary speed changes must not exceed 10 km/h per control step. Speed increases require two consecutive higher targets. Direction reversals are limited to two within a rolling five-minute window.

Infeasible configurations must be rejected. Necessary exceptions to lower-priority constraints must be logged.

Missing or stale data trigger alerts and safety-filtered fallback behavior.

## Driver Behaviour and Compliance

Driver aggression and VSL compliance are independent experimental variables.

| Variable | Experimental Values |
|---|---|
| Chaos ratio | 0%, 20%, 40%, 60%, 80%, 100% |
| VSL compliance | 0%, 25%, 50%, 75%, 100% |
| Main driver profiles | Calm, normal, aggressive |
| Attention states | Attentive and distracted |

The chaos ratio is a project-defined simulation parameter, not an official road authority metric.

## Scenario Verification

The complete project scope contains 78 scenarios across categories 1.x–10.x.

Each scenario requires an identified configuration, experimental purpose, relevant requirements, verification procedure, and documented result or incomplete status.

The detailed scenario catalogue is available in the Dataset Description & Preprocessing V2.1 report.

## Experimental Evaluation

Evaluation is organized into three groups:

- Dataset generation and uncontrolled reference experiments.
- Matched controller benchmark experiments.
- Extended scenario-specific verification.

The proposed initial controller benchmark includes 372 configurations:

| Benchmark Stage | Planned Configurations |
|---|---:|
| Core controller comparison | 180 |
| Additional compliance experiments | 192 |
| **Total** | **372** |

These are planned configurations, not completed experiments.

## Dashboard Requirements

The target dashboard includes:

- Real-time traffic monitoring.
- Recorded simulation replay.
- Traffic heatmaps and time analysis.
- Scenario selection and simulation management.
- Traffic forecasting.
- Controller selection.
- Dynamic speed recommendation visualization.
- Safety-filtered manual intervention.
- Experiment comparison and export.
- Authentication and access control.

The recorded-results dashboard is implemented in a separate development branch. Live forecasting and control integration remain under development.

## Current Implementation Status

The existing simulation and dashboard branches provide evidence of initial simulation generation, uncontrolled scenario experiments, baseline forecasting code, a rule-based controller and recorded-results visualization.

The complete GNN/MARL system, target safety constraints and live control functions have not yet been validated.

## Full SRS Document

[View Software Requirements Specification V2.2 — PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/SRS.pdf)

The full 50-page document includes the detailed requirements, UML diagrams, operating modes, interface specifications, use cases, acceptance criteria, historical prototype results, references and technical appendices.

## Related Documentation

- [Home](Home)
- [Literature Review](Literature-Review)
- [Dataset Description & Preprocessing](Dataset-Description-and-Preprocessing)

