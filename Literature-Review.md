
# Literature & Related Work

**Course:** CENG 407–408  
**Status:** Available  
**Related technical documentation:** SRS V2.1 and Dataset Description & Preprocessing V2.1

## Overview

The literature review establishes the scientific and technical background of the AI-Based Dynamic Traffic Flow and Speed Management System.

It investigates the mechanisms of traffic congestion, backward-propagating stop-and-go waves, variable speed management, short-term traffic forecasting and intelligent traffic control.

## Research Areas

- Macroscopic traffic flow theory.
- Microscopic car-following models.
- Fundamental diagrams and traffic capacity.
- Shock waves and phantom traffic jams.
- Variable Speed Limits (VSL).
- Traffic speed harmonization.
- Rule-based and feedback traffic control.
- Model Predictive Control (MPC).
- Reinforcement Learning and Multi-Agent Reinforcement Learning.
- Spatio-temporal Graph Neural Networks.
- Driver compliance and safety.
- Traffic simulation and benchmarking.

## Traffic Flow Models

| Model | Research Purpose |
|---|---|
| LWR | Macroscopic traffic flow and shock-wave propagation |
| Krauss | Microscopic car-following and reference simulation |
| IDM | Alternative microscopic car-following behavior |
| EIDM | Extended car-following model comparison |

The current D3 simulation uses Krauss and SL2015. IDM and EIDM remain alternative experimental configurations.

## Traffic Control Methods

| Method | Purpose |
|---|---|
| Rule-Based VSL | Conventional speed management |
| SPECIALIST | Shock-wave-oriented traffic control |
| Feedback MTFC | Feedback-based mainstream traffic flow regulation |
| MPC | Predictive traffic control |
| Reinforcement Learning | Learning-based decision-making |
| MARL | Coordinated segment-level control |

## Short-Term Traffic Forecasting

The reviewed forecasting approaches include classical time-series methods, recurrent neural networks and graph-based spatio-temporal models.

Candidate project models include:

- Persistence
- Damped Trend
- LSTM / GRU
- STGCN
- DCRNN
- Graph WaveNet

Final model selection remains subject to implementation and experimental validation.

## Candidate Research Datasets

| Dataset | Research Purpose |
|---|---|
| METR-LA | Traffic speed forecasting |
| PeMS-BAY | Traffic speed forecasting |
| PeMSD4 / PeMSD8 | Traffic flow forecasting |
| highD | Vehicle trajectory and driving behavior analysis |
| IBB Open Traffic Data | Turkey-specific traffic research |
| SUMO-generated traffic data | Primary simulation-based development |

Public datasets are research and benchmarking candidates. They have not been integrated into the current local D3 dataset.

## Research Gap

Existing studies investigate traffic forecasting, speed harmonization and learning-based traffic control through different approaches.

Our project investigates an integrated architecture in which short-term traffic forecasts support proactive and coordinated segment-level speed recommendations.

The proposed system considers driver heterogeneity, compliance variation, multiple vehicle classes, safety constraints and different road configurations.

## Relationship to Current Project Development

The literature review provides the research foundation for the current technical documentation:

- Graph-based traffic forecasting.
- Multi-agent dynamic speed management.
- Configurable road segmentation.
- Safety-constrained speed recommendations.
- Comparative traffic control experiments.
- Simulation-based dataset generation.

The current implementation scope, simulation configurations, scenario catalogue and experimental status are maintained in SRS V2.1 and Dataset Description & Preprocessing V2.1.

## Full Literature Review

[View Literature Review — PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Literature_Review.pdf)

## Related Documentation

- [Home](Home)
- [Software Requirements Specification](Software-Requirements-Specification)
- [Dataset Description & Preprocessing](Dataset-Description-and-Preprocessing)
