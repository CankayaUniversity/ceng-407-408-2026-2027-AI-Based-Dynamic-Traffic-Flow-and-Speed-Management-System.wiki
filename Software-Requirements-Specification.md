# AI-Based Dynamic Traffic Flow and Speed Management System

**CENG 407 – Software Requirements Specification**  
Çankaya University, Computer Engineering Department  
25 November 2026

Enes Kaan Çağlar (202111074, team leader), Ömer Alpşahin (202211006), Gökhan Güler (202311039), Ege Yüce (202311088), Şükrü Yavuz Yardımcı (202211073), Bora Kavuncu (202311044)

**Advisors:** Asst. Prof. Dr. Abdülkadir Görür, Asst. Prof. Dr. Serdar Arslan

# Abstract

This document specifies the software requirements of the AI-Based Dynamic Traffic Flow and Speed Management System. The study site is the eastbound Eskişehir Yolu in Ankara (Ümitköy to Söğütözü, 8.8 km), modelled in SUMO and divided into 14 segments. The system samples the speed of each segment every 5 seconds and, every 30 seconds, forecasts the traffic state 5–15 minutes ahead with a graph neural network (GNN) and recommends a speed limit from the set {50, 60, 70, 82} km/h for every segment with a multi-agent reinforcement learning (MARL) controller. A rule-based controller, already implemented in the project’s SUMO prototype, serves as fallback, and every limit passes a safety filter. The system is evaluated against no control and feedback MTFC, and optionally a SPECIALIST-like controller, in low, medium and high demand and in an incident scenario, for driver populations with different shares of impatient drivers (kaos ratio). A web dashboard shows live and recorded traffic state, forecasts, limits and comparisons. The document follows IEEE Std 830-1998 and ISO/IEC/IEEE 29148, describes the existing prototype, ten use cases and realistic engineering constraints, and specifies 68 functional, 28 non-functional and 5 data requirements, each with an identifier, a priority and a verification method. It traces every requirement to the project objectives, use cases and literature review.

# Team Responsibilities

| **Member**           | **Student ID** | **Role in the project**                                               |
|:---------------------|:---------------|:----------------------------------------------------------------------|
| Şükrü Yavuz Yardımcı | 202211073      | Requirements documentation (SRS)                                      |
| Ömer Alpşahin        | 202211006      | Requirements documentation (SRS)                                      |
| Ege Yüce             | 202311088      | Project website and web dashboard                                     |
| Bora Kavuncu         | 202311044      | Project website and web dashboard                                     |
| Enes Kaan Çağlar     | 202111074      | Team leader; simulation (SUMO/TraCI): network, scenarios, controllers |
| Gökhan Güler         | 202311039      | Simulation (SUMO/TraCI): network, scenarios, controllers              |

The simulation pair and the SRS pair agree on the formats of DI-1 and DI-2 (OI-8); the web pair and the simulation pair agree on the live data interface of the dashboard (SI-4, OI-9). As required by the management plan \[4\], this document is published in English as a GitHub Wiki page.

# 1 Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) defines what the AI-Based Dynamic Traffic Flow and Speed Management System must do, the conditions under which it operates and the quality levels it must meet. It follows the structure of IEEE Std 830-1998 \[1\], and its requirement attributes follow ISO/IEC/IEEE 29148 \[2\]. The intended readers are the project team, the academic advisor and evaluation committee of CENG 407/408 at Çankaya University, and possible data providers such as the General Directorate of Highways (KGM) or an industrial partner. This document is the basis for the Software Design Description (SDD), the test plan and the acceptance of the final product.

## 1.2 Scope

Peak-hour congestion is not caused only by the number of vehicles. Repeated braking and acceleration amplify small disturbances into stop-and-go waves that travel upstream, reduce effective capacity, increase travel time and raise fuel consumption \[5\]. The system addresses this problem on signal-free urban arterials. Its study site is the eastbound Eskişehir Yolu in Ankara, from Ümitköy to Söğütözü (8.8 km), modelled in SUMO. The system shall:

- collect segment-level traffic data from the SUMO simulation every 5 s and, when available, from KGM or partner data files;

- forecast the speed, flow and congestion risk of every segment 5–15 minutes ahead with a graph neural network (GNN);

- detect emerging shock waves and estimate how they propagate upstream;

- recommend a speed limit from a discrete set for every segment every 30 s with a multi-agent reinforcement learning (MARL) controller, with a rule-based controller as fallback and a safety filter on every output;

- evaluate the controllers in SUMO against three baselines, in several demand and incident scenarios and for different shares of impatient drivers;

- present live and recorded traffic state, forecasts, limits and comparisons on a web dashboard.

The system is a decision-support prototype. In this project phase it does not operate roadside signs or vehicles; in the simulation, the filtered limits are applied automatically at every control step, and an operator can confirm, reject or override them (FR-5.10). A working SUMO prototype of the corridor, the scenario and a rule-based controller already exists (Section 2.2); this SRS specifies the complete product built on it. The project follows a simulation-first data strategy (Section 2.9): every acceptance criterion can be verified in simulation, and real data are used for calibration only if they become available. The architecture shall allow later integration of road sensors, cameras, connected vehicles and V2X systems.

## 1.3 Definitions, Acronyms and Abbreviations

| **Term**             | **Meaning**                                                                                                                                                                       |
|:---------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Segment              | A stretch of the corridor of about 500 m whose ends coincide with SUMO edge boundaries; the unit of measurement, forecasting and control (14 segments, S01–S14)                   |
| Control step         | The interval at which the system decides and applies new limits (default 30 s)                                                                                                    |
| Measurement interval | The interval at which segment speeds are sampled (default 5 s)                                                                                                                    |
| Logging interval     | The interval at which segment speeds, limits and the speed deviation are written to the run files (default 10 s)                                                                  |
| Flow ($q$)           | Vehicles passing a cross-section per hour (veh/h)                                                                                                                                 |
| Density ($k$)        | Vehicles per kilometre per lane (veh/km/lane)                                                                                                                                     |
| Occupancy            | Share of time a detector is occupied by a vehicle (%)                                                                                                                             |
| Throughput           | Vehicles leaving the corridor per hour                                                                                                                                            |
| Shock wave           | A boundary between two traffic states that propagates, usually upstream against the traffic direction                                                                             |
| Stop-and-go wave     | A recurring cycle of braking and acceleration that travels upstream; a type of shock wave                                                                                         |
| Moving jam           | A shock wave whose front moves upstream (criterion in Section 9.2)                                                                                                                |
| Bottleneck queue     | A congested area whose front stays at a fixed location, e.g. at an incident                                                                                                       |
| Incident             | An event that blocks lanes for a period; in the default scenario two of three lanes are closed for 15 minutes                                                                     |
| Congestion risk      | A score between 0 and 1 that a segment becomes congested within the forecast horizon                                                                                              |
| Traffic state        | One of three classes per segment and time step: free flow, unstable, congested (Section 9)                                                                                        |
| Compliant driver     | A simulated driver who follows the limit and keeps a 1.2 s time gap (Section 9.4)                                                                                                 |
| Impatient driver     | A simulated driver who drives up to 15% above the limit, keeps a 0.6 s time gap and changes lanes aggressively (Section 9.4)                                                      |
| Kaos ratio           | The share of impatient drivers in the simulated traffic, from 0 (all compliant) to 1 (all impatient); the project’s own measure of driver behaviour (*kaos* is Turkish for chaos) |
| Operating mode       | The current way the controller produces limits: normal, fallback, safe or override (Section 2.8)                                                                                  |
| Data mode            | Mode A (simulation-first) or Mode B (calibrated with real data); Section 2.9                                                                                                      |
| Limit release        | Returning the limits to the legal limit after congestion has cleared                                                                                                              |
| Oscillation          | Repeated up-and-down changes of a segment’s limit within a short time                                                                                                             |
| Safety filter        | The component that checks and corrects every limit against the safety rules (NFR-8 to NFR-14)                                                                                     |
| Prototype            | The project’s existing SUMO model and rule-based controller of the Eskişehir Yolu corridor (Section 2.2)                                                                          |
| Simulation time      | Seconds since the start of a simulation run (`sim_time_s`)                                                                                                                        |
| Partner              | An industrial collaborator that may provide traffic data and domain input                                                                                                         |
| API                  | Application Programming Interface                                                                                                                                                 |
| CTDE                 | Centralized Training, Decentralized Execution                                                                                                                                     |
| DRAC                 | Deceleration Rate to Avoid a Crash, a surrogate safety measure (m/s²)                                                                                                             |
| FR / NFR / DR        | Functional / Non-functional / Data Requirement                                                                                                                                    |
| GNN                  | Graph Neural Network (e.g. DCRNN, STGCN, Graph WaveNet)                                                                                                                           |
| KGM                  | Karayolları Genel Müdürlüğü, the Turkish General Directorate of Highways                                                                                                          |
| KVKK                 | Turkish Personal Data Protection Law, No. 6698                                                                                                                                    |
| LSTM / GRU           | Long Short-Term Memory / Gated Recurrent Unit networks                                                                                                                            |
| MAE, RMSE, MAPE      | Mean Absolute Error / Root Mean Square Error / Mean Absolute Percentage Error                                                                                                     |
| MARL / RL            | Multi-Agent Reinforcement Learning / Reinforcement Learning                                                                                                                       |
| MTFC                 | Mainstream Traffic Flow Control, a feedback VSL approach \[9\]                                                                                                                    |
| OSM                  | OpenStreetMap, the source of the corridor geometry                                                                                                                                |
| SPECIALIST           | Rule-based VSL algorithm based on shock-wave theory \[7\]                                                                                                                         |
| SDD                  | Software Design Description                                                                                                                                                       |
| SSM                  | SUMO’s Surrogate Safety Measures device, which records TTC and DRAC conflicts                                                                                                     |
| SUMO / TraCI         | Simulation of Urban MObility \[18\] / its Traffic Control Interface (Python API)                                                                                                  |
| TTC                  | Time-to-collision, a surrogate safety measure (s)                                                                                                                                 |
| UC                   | Use Case                                                                                                                                                                          |
| V2X                  | Vehicle-to-Everything communication                                                                                                                                               |
| VSL                  | Variable Speed Limit: a speed limit changed dynamically according to the traffic state                                                                                            |

## 1.4 References

The standards, the project literature review and the key papers used in this document are listed in the References section at the end. The requirements are derived from the project proposal and literature review \[3\], the CENG 407/408 management plan \[4\] and the project’s SUMO prototype \[20\].

## 1.5 Overview

Section 2 describes the product context, the existing prototype, stakeholders, users, operating modes and data strategy. Section 3 presents the use cases. Section 4 lists realistic constraints, assumptions and dependencies. Section 5 specifies external interfaces. Section 6 lists the functional requirements, Section 7 the data requirements and Section 8 the non-functional requirements. Section 9 defines the metrics, driver profiles, evaluation scenarios and prototype results used to verify them. Section 10 traces every requirement to the project objectives, use cases and literature, and lists open issues. Appendix A contains the non-plagiarism statement.

# 2 Overall Description

## 2.1 Product Perspective

The system is a new product built on the project’s own SUMO prototype (Section 2.2). Existing VSL systems such as the Dutch A12 dynamic speed limits and the Istanbul D-100 simulation studies mostly react to the current traffic state \[6, 16\]. This product closes the loop between a learned short-term forecast and proactive, segment-level speed limits, and targets a signal-free urban arterial in Ankara with Turkish traffic conditions, which are rarely covered in the literature.

The system is built as a closed loop (Figure 1). During development, field sensors are replaced by the SUMO simulator and, when available, by real data from KGM or a partner (Section 2.9). Limits applied in the simulator change the traffic that the next control step measures. Every limit passes the safety filter before it reaches the road.

<img src="images/fig1_architecture.png" alt="Figure 1">

*Figure 1: System architecture: a closed loop in which every limit passes the safety filter before it reaches the road (simulator). Real data from KGM are used only in Mode B.*

## 2.2 Existing Prototype

The simulation team has built a working SUMO prototype of the study corridor \[20\]. It is the starting point of the product and the reference against which the final controllers are compared.

- **Corridor:** eastbound Eskişehir Yolu, Ankara, from Ümitköy to Söğütözü, 8.84 km, mostly three or four lanes (two to five in places), legal limit 82 km/h. The network was imported from OpenStreetMap and corrected in two places (lane connections at one edge and priorities at two merges). Vehicles follow fixed routes on the main road so that lower limits do not divert them to side roads. Westbound traffic runs as background traffic.

- **Segments:** 14 segments of about 500 m whose ends follow SUMO edge boundaries (Figure 2).

- **Scenario:** one hour with a peak-hour demand profile; at minute 10 an incident closes the two right lanes of a three-lane stretch at km 6.9, between ODTÜ and Söğütözü, for 15 minutes.

- **Drivers:** compliant and impatient driver profiles mixed by the kaos ratio (Section 9.4), plus trucks.

- **Controller:** a rule-based VSL controller that, every 30 s, predicts each segment’s speed with a damped trend, chooses a limit from {50, 60, 70, 82} km/h from the forecast of the next two downstream segments, and applies it through TraCI. This controller becomes the fallback controller of the product (FR-5.3).

- **Evaluation:** 30 runs (5 kaos ratios × 2 controllers (no control and the rule-based controller) × 3 seeds) with travel time, stops, speed standard deviation, fuel, CO₂, lane changes and SSM safety measures. Results are summarised in Section 9.6.

<img src="images/fig2_corridor.png" alt="Figure 2">

*Figure 2: Study corridor and its 14 segments as generated by the prototype. Segment ends follow SUMO edge boundaries, so lengths range from 0.5 to 0.8 km.*

The table below shows what the prototype already provides and what the product adds.

| **Part**              | **In the prototype**                                       | **Added by the product**                                            |
|:----------------------|:-----------------------------------------------------------|:--------------------------------------------------------------------|
| Corridor and scenario | Eskişehir Yolu network, incident scenario, driver profiles | Low, medium and high demand scenarios without incident (FR-6.5)     |
| Measurement           | Segment mean speed and vehicle count every 5 s (TraCI)     | Flow and occupancy from detectors (FR-1.3, OI-8), density           |
| Forecasting           | Damped trend, one control step ahead                       | GNN forecaster 5–15 minutes ahead (FR-3.4); LSTM/GRU for comparison |
| Control               | Rule-based controller                                      | MARL controller (FR-5.4); safety filter with operating modes        |
| Baselines             | No control                                                 | MTFC (FR-6.2); SPECIALIST-like (FR-6.15)                            |
| Results               | CSV/XML files and PNG figures                              | Web dashboard with live, replay and comparison views (FR-7)         |

## 2.3 Product Functions

| **Module**                        | **Main functions**                                                                                                               |
|:----------------------------------|:---------------------------------------------------------------------------------------------------------------------------------|
| Data collection and preprocessing | Sample segment data from SUMO, import external data, validate, smooth, aggregate to control steps, store raw and processed data  |
| Segmentation and features         | Build the road graph, split the corridor into segments, compute features and traffic states                                      |
| Short-term forecasting            | Generate training data, train and benchmark forecasters; forecast speed, flow and congestion risk per segment 5–15 minutes ahead |
| Shock-wave detection              | Detect speed drops between adjacent segments, classify moving jams and bottleneck queues, and estimate upstream propagation      |
| Speed limit control               | Compute a limit per segment with MARL or the rule-based fallback; apply the safety filter; support operator override             |
| Simulation and evaluation         | Run all controllers on identical scenarios, kaos ratios and seeds; compute and compare metrics                                   |
| Web dashboard and users           | Show live and recorded state, forecasts, limits and comparisons; log actions; manage users                                       |

## 2.4 Stakeholders

| **Stakeholder**                                                     | **Interest in the system**                                                                                                |
|:--------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|
| Traffic management authorities (e.g. Ankara traffic control centre) | Fewer stop-and-go waves, safer traffic and shorter delays on arterials such as Eskişehir Yolu                             |
| General Directorate of Highways (KGM)                               | Possible provider of anonymised segment-level traffic data for calibration (Mode B); no data-sharing agreement yet (OI-1) |
| Drivers and road users                                              | Smoother journeys, less sudden braking, lower fuel use; indirect users of the recommendations                             |
| Industrial partner                                                  | Realistic use cases, fleet and connected-vehicle applications; may provide data, domain input and validation (OI-6)       |
| Academic advisor and evaluation committee                           | A well-defined, measurable and technically sound graduation project                                                       |
| Project team                                                        | Develops, tests and documents the system                                                                                  |

## 2.5 User Classes and Characteristics

| **User class**       | **Description**                                  | **Technical level**              | **Main needs**                                                                |
|:---------------------|:-------------------------------------------------|:---------------------------------|:------------------------------------------------------------------------------|
| Traffic operator     | Authority or partner staff monitoring a corridor | Medium; knows traffic, not ML    | Clear live view of limits and alerts; accept, reject or override a limit      |
| Researcher / analyst | Project team member or traffic engineer          | High; Python, traffic theory, ML | Run experiments, train models, compare controllers, replay and export results |
| Administrator        | Maintains the deployment                         | High                             | Manage users, data sources and settings                                       |

## 2.6 Operating Environment

- **Simulation:** SUMO 1.28.0 (Flatpak) with the TraCI Python API on Ubuntu Linux; simulation step 0.5 s.

- **Back end and models:** Python 3.13, PyTorch for the GNN and MARL, pandas and matplotlib for analysis; a CUDA GPU is recommended for training.

- **Reference machine:** a laptop with at least 16 GB RAM. On 15 GB, ten parallel SUMO runs with netedit open exhausted the memory, so at most four runs are executed in parallel by default.

- **Storage:** one folder of CSV/XML files per run; a database (e.g. SQLite or PostgreSQL) for the dashboard’s history and users.

- **Web dashboard:** served by the back end and opened in current Chrome, Firefox or Edge; front-end and back-end frameworks are chosen by the web pair (OI-9).

- **Repository:** source code on GitHub; all documents on the GitHub Wiki and the project website.

## 2.7 User Documentation

A user manual, an installation guide and API documentation shall be delivered in CENG 408 and published on the GitHub Wiki and the project website.

## 2.8 Operating Modes

The controller always runs in exactly one of four modes per segment (Figure 3). The modes make the safety behaviour of the system explicit and testable: whatever fails, a segment never shows a limit that has not passed the safety filter.

<img src="images/fig3_operating_modes.png" alt="Figure 3">

*Figure 3: Operating modes of the controller for one segment. Every mode’s output passes the safety filter. When several conditions hold at once, the precedence is Override &gt; Safe &gt; Fallback &gt; Normal.*

| **Mode** | **Entered when**                                                                                                                             | **Behaviour**                                                                                                                                            |
|:---------|:---------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|
| Normal   | Start-up; model restored and validated                                                                                                       | MARL controller (FR-5.4) computes limits from measured states and GNN forecasts                                                                          |
| Fallback | MARL controller or GNN forecaster unavailable or returns invalid output; after a data gap until the forecaster has a full input window again | The prototype’s rule-based controller (FR-5.3) computes limits (FR-5.7, NFR-15)                                                                          |
| Safe     | Input data for the segment missing or invalid, and no override active                                                                        | An alert is raised and the limit moves to the legal limit at the rate allowed by NFR-9 (NFR-11, NFR-12)                                                  |
| Override | Operator enters a limit, in any mode                                                                                                         | Operator’s limit, after the safety filter, is used until cleared (FR-5.8); it is kept if the segment’s data are lost, and the data alert is still raised |

**Mode precedence.** If the conditions of several modes hold at the same time, the mode with the highest precedence is used: Override \> Safe \> Fallback \> Normal. An active override is kept when data are lost because the operator’s limit is normally lower than the legal limit and the operator may have information that the measurements do not. When an override is cleared, the mode is chosen again from the current model and data status.

## 2.9 Data Strategy

At the time of writing, no real traffic data have been approved for the project. Contact with KGM has been made, but a data-sharing agreement has not been reached (OI-1). The system is therefore specified for two data modes. Mode A is sufficient for every acceptance criterion; Mode B improves realism if real data become available.

|                          | **Mode A – Simulation-first (primary)**                                                      | **Mode B – Real-data calibration (conditional)**                                                                |
|:-------------------------|:---------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------|
| Data sources             | SUMO output of the Eskişehir Yolu corridor; METR-LA and PeMS-BAY for forecaster benchmarking | Anonymised segment-level data from KGM or a partner, in the format of DI-1                                      |
| Network and demand       | Geometry from OpenStreetMap; demand profile and driver profiles of Section 9                 | Demand and car-following parameters calibrated so that simulated segment speeds match measured speeds (FR-6.12) |
| Forecaster training data | SUMO runs with different seeds, demand levels, incident settings and kaos ratios (FR-3.11)   | Real data added to training and test sets                                                                       |
| Condition                | Always available                                                                             | Only after a data-sharing agreement is signed and the data pass FR-1.4 to FR-1.10                               |
| Role in acceptance       | All acceptance tests (Section 9.7) are run in Mode A                                         | Results are reported separately; they are not an acceptance condition                                           |

# 3 Use Cases

Three human actors (traffic operator, researcher/analyst, administrator) and one system actor (the SUMO simulator) interact with the system. Figure 4 gives an overview.

## 3.1 Use Case List

| **ID** | **Use case**                                           | **Primary actor**                      |
|:-------|:-------------------------------------------------------|:---------------------------------------|
| UC-01  | Log in                                                 | All users                              |
| UC-02  | Import traffic data                                    | Researcher / analyst, administrator    |
| UC-03  | Configure corridor and segments                        | Researcher / analyst                   |
| UC-04  | Train and benchmark forecasting models                 | Researcher / analyst                   |
| UC-05  | Monitor corridor and alerts                            | Traffic operator                       |
| UC-06  | Review, accept, reject or override a recommended limit | Traffic operator                       |
| UC-07  | Run simulation experiment                              | Researcher / analyst, SUMO             |
| UC-08  | Compare controllers                                    | Researcher / analyst, traffic operator |
| UC-09  | Export results and reports                             | Researcher / analyst, traffic operator |
| UC-10  | Manage users and system settings                       | Administrator                          |

## 3.2 Use Case Descriptions

### UC-01 Log in

| **Field**            | **Description**                                                                                                                                                                            |
|:---------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | All users                                                                                                                                                                                  |
| **Precondition**     | The user has an active account.                                                                                                                                                            |
| **Main flow**        | (1) The user enters username and password. (2) The system verifies the credentials against the stored hash. (3) The system opens the dashboard with the views allowed for the user’s role. |
| **Alternative flow** | Wrong credentials: the system shows an error; after 5 consecutive failed attempts the account is locked for 15 minutes (FR-7.11).                                                          |
| **Postcondition**    | The user is authenticated and the login is logged.                                                                                                                                         |

### UC-02 Import traffic data

| **Field**            | **Description**                                                                                                                                                                                                                                                                                                                                                                       |
|:---------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Researcher / analyst                                                                                                                                                                                                                                                                                                                                                                  |
| **Precondition**     | The user is logged in with the analyst or administrator role.                                                                                                                                                                                                                                                                                                                         |
| **Main flow**        | (1) The user selects a data source: the output folder of a SUMO run, a benchmark dataset or an external file from KGM or a partner (CSV/JSON, Mode B). (2) The system validates the format and required fields (DI-1). (3) The system shows a summary: time range, record count, number of segments and missing-value ratio. (4) The user confirms and the system stores the dataset. |
| **Alternative flow** | Invalid format or missing required fields: the system rejects the file and lists every error.                                                                                                                                                                                                                                                                                         |
| **Postcondition**    | The dataset is stored and available for preprocessing.                                                                                                                                                                                                                                                                                                                                |

### UC-03 Configure corridor and segments

| **Field**            | **Description**                                                                                                                                                                                                                                                                                                                                                                            |
|:---------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Researcher / analyst                                                                                                                                                                                                                                                                                                                                                                       |
| **Precondition**     | A SUMO network and route of the corridor (DI-2) are available; the default is the eastbound Eskişehir Yolu.                                                                                                                                                                                                                                                                                |
| **Main flow**        | (1) The user selects a corridor. (2) The user sets the nominal segment length (default 500 m), the legal limit and the allowed limit set (default {50, 60, 70, 82} km/h). (3) The system splits the route into segments at edge boundaries (14 segments for the default corridor), maps edges and detectors to them and builds the road graph. (4) The system shows the segments on a map. |
| **Alternative flow** | An edge or detector cannot be mapped to a segment: the system marks it and asks the user to assign it manually.                                                                                                                                                                                                                                                                            |
| **Postcondition**    | The segment configuration is saved and used by forecasting and control.                                                                                                                                                                                                                                                                                                                    |

<img src="images/fig4_use_cases.png" alt="Figure 4">

*Figure 4: Use case diagram: three human actors and the SUMO simulator as a system actor.*

### UC-04 Train and benchmark forecasting models

| **Field**            | **Description**                                                                                                                                                                                                                                                                                           |
|:---------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Researcher / analyst                                                                                                                                                                                                                                                                                      |
| **Precondition**     | Training data from SUMO runs (FR-3.11) or another preprocessed dataset, and a segment configuration, exist.                                                                                                                                                                                               |
| **Main flow**        | (1) The user selects models (baselines, LSTM/GRU, GNN), the horizons (5, 10, 15 min) and the train/validation/test split. (2) The system trains the models. (3) The system reports MAE, RMSE and MAPE, and accuracy and F1-score for traffic-state classification. (4) The user selects the active model. |
| **Alternative flow** | Training fails: the system logs the error and keeps the previous active model.                                                                                                                                                                                                                            |
| **Postcondition**    | A new model version is registered.                                                                                                                                                                                                                                                                        |

### UC-05 Monitor corridor and alerts

| **Field**            | **Description**                                                                                                                                                                                                                                                                                                                                                                                                            |
|:---------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Traffic operator                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Precondition**     | An active forecaster and controller exist and a SUMO simulation is running (live view).                                                                                                                                                                                                                                                                                                                                    |
| **Main flow**        | (1) The operator opens the live view of the dashboard. (2) The system shows the 14 segments coloured by current speed, with the limit, controller and operating mode of each. (3) At every control step (30 s) the system updates measurements, forecasts and limits. (4) When congestion risk exceeds the alert threshold or a shock wave is detected, the system highlights the segment and lists it in the alert panel. |
| **Alternative flow** | Input data for a segment are missing: the segment enters safe mode, its limit moves to the static legal limit and a data alert is shown (NFR-11).                                                                                                                                                                                                                                                                          |
| **Postcondition**    | The operator sees the current and forecast state of the corridor.                                                                                                                                                                                                                                                                                                                                                          |

### UC-06 Review, accept, reject or override a recommended limit

| **Field**            | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|:---------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Traffic operator                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Precondition**     | UC-05 is active.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Main flow**        | (1) The operator selects a segment. (2) The system shows the current speed, forecast speed, congestion risk and recommended limit side by side. (3) The operator accepts, rejects or enters an override limit. (4) The system applies the decision as defined in FR-5.10: *accept* confirms the limit that is already applied; *reject* keeps the segment’s current limit for this control step instead of the new value; an *override* passes the safety filter, is applied to the simulation and is kept until it is cleared, also if the segment’s data are lost (Section 2.8). |
| **Alternative flow** | The override violates a safety rule: the system rejects it and shows the violated rule.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Postcondition**    | The decision is logged with user, time and segment.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

### UC-07 Run simulation experiment

| **Field**            | **Description**                                                                                                                                                                                                                                                                                                                                                                |
|:---------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Researcher / analyst, SUMO                                                                                                                                                                                                                                                                                                                                                     |
| **Precondition**     | The SUMO network of the corridor, the scenarios and the driver profiles exist (calibrated with real data in Mode B).                                                                                                                                                                                                                                                           |
| **Main flow**        | (1) The user selects controllers (no control, SPECIALIST-like, MTFC, rule-based, MARL), scenarios (low, medium, high demand, incident), kaos ratios and seeds. (2) The system runs every combination on identical scenarios through TraCI, with at most the configured number of runs in parallel (default 4). (3) The system stores the output files and metrics of each run. |
| **Alternative flow** | SUMO stops with an error: the system aborts the run, saves partial logs and notifies the user.                                                                                                                                                                                                                                                                                 |
| **Postcondition**    | Results of all runs are available for comparison.                                                                                                                                                                                                                                                                                                                              |

### UC-08 Compare controllers

| **Field**            | **Description**                                                                                                                                                                                                                                       |
|:---------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Researcher / analyst, traffic operator                                                                                                                                                                                                                |
| **Precondition**     | At least one completed experiment exists.                                                                                                                                                                                                             |
| **Main flow**        | (1) The user selects an experiment. (2) The system shows the metrics of FR-6.7 for each controller, scenario and kaos ratio, and the percentage change versus no control. (3) The system shows time–space speed diagrams and results per driver type. |
| **Alternative flow** | –                                                                                                                                                                                                                                                     |
| **Postcondition**    | None (read-only).                                                                                                                                                                                                                                     |

### UC-09 Export results and reports

| **Field**            | **Description**                                                                                                                                                                 |
|:---------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Researcher / analyst, traffic operator                                                                                                                                          |
| **Precondition**     | At least one experiment or a monitored time range exists.                                                                                                                       |
| **Main flow**        | (1) The user selects an experiment or a time range. (2) The user selects the format: CSV for metrics, PNG or PDF for figures. (3) The system generates and downloads the files. |
| **Alternative flow** | No data in the selected range: the system shows a message and creates no file.                                                                                                  |
| **Postcondition**    | The exported files match the values shown on the dashboard.                                                                                                                     |

### UC-10 Manage users and system settings

| **Field**            | **Description**                                                                                                                                                                                                                                                                             |
|:---------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor(s)**         | Administrator                                                                                                                                                                                                                                                                               |
| **Precondition**     | The administrator is logged in.                                                                                                                                                                                                                                                             |
| **Main flow**        | (1) The administrator creates, edits or deactivates a user account and assigns a role. (2) The administrator changes global settings: control step, allowed limit set, alert threshold, number of parallel runs, data retention period. (3) The system validates the values and saves them. |
| **Alternative flow** | A setting is out of its allowed range: the system rejects it and shows the range.                                                                                                                                                                                                           |
| **Postcondition**    | The change is applied from the next control step and logged.                                                                                                                                                                                                                                |

# 4 Constraints, Assumptions and Dependencies

## 4.1 Realistic Engineering Constraints

The CENG 407/408 management plan requires realistic constraints to be stated explicitly \[4\]. The table below lists them and their effect on the requirements.

| **Category**                     | **Constraint**                                                                                                                                                                         | **Effect on the system**                                                                                                                                                   |
|:---------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Economic                         | Roadside VSL signs and sensors are costly and outside a student budget.                                                                                                                | Software prototype evaluated in simulation; only free and open-source tools (Python, PyTorch, SUMO).                                                                       |
| Environmental and sustainability | Stop-and-go driving raises fuel use and emissions.                                                                                                                                     | Fuel use and CO₂ are reported for every run (FR-6.7); the prototype already shows about 5% less fuel (Section 9.6). Supports UN SDG 11 and 13.                             |
| Safety                           | Large speed differences, sudden limit changes and flickering limits can cause rear-end collisions; SUMO does not simulate crashes.                                                     | Safety filter with bounded changes in time and space, anti-oscillation and controlled release (NFR-8 to NFR-14); safety measured with surrogate measures (TTC, DRAC).      |
| Ethical and legal                | Traffic data may contain personal data; KGM or partner data may be confidential.                                                                                                       | Personal identifiers are removed before storage and only aggregated values leave the system, in line with KVKK (FR-1.10, NFR-18, NFR-20).                                  |
| Health                           | Congestion causes driver stress and local air pollution.                                                                                                                               | Fewer stops and smoother flow are success metrics (NFR-7).                                                                                                                 |
| Social                           | Recommendations only help if drivers follow them \[16\]; in the prototype, compliant drivers slow down while impatient drivers do not, which raises risky approaches in mixed traffic. | Driver behaviour modelled by the kaos ratio (0 to 1); results reported per kaos ratio and per driver type (FR-6.4, FR-6.14); risky approaches must not increase (NFR-7).   |
| Political and regulatory         | Legal limits are set by authorities; the system cannot exceed them.                                                                                                                    | Limits drawn from a discrete set whose maximum is the legal limit of 82 km/h; output is advisory (FR-5.2, NFR-8).                                                          |
| Data                             | No real traffic data are approved for the project yet; open data such as İBB are hourly, too coarse for stop-and-go waves \[19\].                                                      | Simulation-first strategy (Section 2.9): SUMO output (Mode A) and 5-minute benchmarks (METR-LA, PeMS-BAY); minute-level KGM data only if an agreement is reached (Mode B). |
| Computational                    | The scenario matrix has 300 runs (Section 9.5). A prototype run takes about 45 s, but ten parallel runs exceeded 15 GB of RAM. MARL training needs many more runs.                     | Batch runs with configurable parallelism, default 4 (FR-6.11); a 60-minute scenario must run in under 5 minutes (NFR-4); MARL training is planned on a GPU machine.        |
| Time and team                    | Two semesters (CENG 407 design, CENG 408 implementation), team of six.                                                                                                                 | One study corridor; work split into three pairs (simulation, SRS, website and dashboard); field deployment out of scope.                                                   |

## 4.2 Design and Implementation Constraints

- The system shall be implemented mainly in Python; models in PyTorch; simulation in SUMO 1.28 with TraCI.

- The controller output is advisory in this phase: there is no direct actuation of roadside signs. In the simulation the filtered limits are applied automatically (FR-6.3).

- Limits shall be drawn from the discrete set {50, 60, 70, 82} km/h, which matches the legal limit of the corridor (configurable for other roads).

- In the simulation, a limit is applied to every edge of a segment with TraCI; vehicles keep their fixed main-road routes whatever the limits.

- KGM or partner data (Mode B) may be subject to a confidentiality agreement and must not leave approved storage.

- All code shall be versioned on GitHub; all documents shall be written in English and published as GitHub Wiki pages \[4\].

## 4.3 Assumptions

- No real traffic data are available at the time of writing; the system is developed and accepted in Mode A (Section 2.9).

- The OpenStreetMap geometry of Eskişehir Yolu, with the two corrections of the prototype, represents the real corridor well enough for a comparative evaluation.

- The legal limit of the whole corridor is 82 km/h. Three short edges carry 80 km/h in the OSM data; the prototype treats them as 82 km/h (OI-2).

- The compliant and impatient driver profiles of Section 9.4, built on SUMO’s Krauss car-following and LC2013 lane-change models, represent the range of real driver behaviour; the kaos ratio is the project’s own measure and is not an official KGM metric.

- Surrogate safety measures (TTC, DRAC) indicate crash risk, because SUMO does not generate crashes.

- If KGM or a partner provides data (Mode B), they are segment-level, at minute-level resolution or finer, and contain at least timestamp, segment ID, mean speed and flow.

## 4.4 Dependencies

- The simulation pair delivers the network, scenarios, driver profiles and run outputs in the agreed DI-1 and DI-2 formats, including flow and occupancy (OI-8).

- The web pair delivers the dashboard on the live data interface SI-4 (OI-9).

- Availability and licence terms of public datasets (METR-LA, PeMS-BAY, İBB Open Data \[19\]).

- For Mode B only: a data-sharing agreement with KGM or an industrial partner. The project’s acceptance does not depend on it.

- Correct operation of SUMO 1.28, TraCI and third-party Python libraries.

- Advisor approval of the corridor, scenarios and targets.

# 5 External Interface Requirements

## 5.1 User Interfaces

The web dashboard has three views: *Live* (connected to a running simulation), *Replay* (a completed run) and *Compare* (results of many runs).

- **UI-1** The live view shall show the corridor with its 14 segments coloured by current speed, with a legend, and the current limit of each segment.

- **UI-2** For a selected segment, the live view shall show the measured speed, the forecast speeds (5, 10, 15 min), the congestion risk, the current limit, the controller and the operating mode side by side.

- **UI-3** The live view shall let an operator accept, reject or override a limit, with the effects defined in FR-5.10, and record the action.

- **UI-4** The live view shall show an alert panel listing segments with high congestion risk, detected shock waves, limit changes and data alerts.

- **UI-5** The replay view shall play back a completed run with a time slider and show its time–space speed and limit diagrams and per-segment time series.

- **UI-6** The compare view shall show the metrics of FR-6.7 for each controller, scenario and kaos ratio, and the change versus no control.

Figure 5 is a low-fidelity wireframe of the live view. The final layout is defined by the web pair in the SDD.

<img src="images/fig5_wireframe.png" alt="Figure 5">

*Figure 5: Wireframe of the live view (illustrative values). Green line: measured speed; orange line: applied limit.*

## 5.2 Software Interfaces

- **SI-1** Simulator interface: through TraCI the system shall read the mean speed and vehicle count of every edge (and detector values when available) and set the maximum speed of every edge of a segment.

- **SI-2** Storage interface: run outputs, forecasts, limits and operator actions shall be stored with simulation time, run ID and segment ID.

- **SI-3** Model interface: GNN forecasters and MARL policies shall be loadable from versioned checkpoint files.

- **SI-4** Live data interface: at every control step the back end shall publish, for every segment, the measured speed, forecasts, risk, limit, controller, operating mode and new alerts to the dashboard (e.g. as JSON over WebSocket).

## 5.3 Data Interfaces

- **DI-1** Traffic data. (a) SUMO runs: one folder per run with a segment file (CSV, written every logging interval, default 10 s: `time_s`, `segment_id`, `start_km`, `speed_kmh`, `vehicles`, and `flow_vph`, `occupancy_pct` once detectors are added), a limit file (CSV: `time_s`, `segment_id`, `start_km`, `limit_kmh`), a speed-deviation file (CSV), SUMO’s `tripinfo`, `lanechange` and `ssm` outputs (XML) and a summary file (JSON). The prototype uses Turkish column names (`zaman`, `segment`, `bas_km`, `hiz_kmh`, `arac`, `limit_kmh`); they are mapped one to one (OI-8). (b) External files (Mode B): CSV or JSON with at least an ISO 8601 timestamp, segment ID, mean speed (km/h) and flow (veh/h).

- **DI-2** Network description: the SUMO network file, the route file with the edge list of the controlled route, and a segment table (segment ID, start and end km, edges, lanes, legal limit, upstream and downstream segment).

## 5.4 Communication Interfaces

- **CI-1** The dashboard shall communicate with the back end over HTTP(S) through a REST API, and receive live updates over WebSocket.

- **CI-2** When the dashboard is reachable from outside the team’s machines, all endpoints shall require authentication.

# 6 Functional Requirements

Priority: High = needed for the CENG 408 demo, Medium = planned, Low = if time allows. Verification: T = test, D = demonstration, I = inspection, A = analysis. All requirements are verified in Mode A (Section 2.9) unless they state otherwise. Default values are configurable.

## 6.1 Data Collection and Preprocessing (FR-1)

| **ID**  | **Requirement**                                                                                                                                                                                                                                   | **Priority** | **Verif.** |
|:--------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| FR-1.1  | The system shall import external traffic data files (KGM or partner) in the format of DI-1(b). In Mode A this is verified with sample files in that format.                                                                                       | Medium       | T          |
| FR-1.2  | The system shall import the METR-LA and PeMS-BAY benchmark datasets.                                                                                                                                                                              | Medium       | T          |
| FR-1.3  | During a SUMO run, the system shall sample every segment every measurement interval (default 5 s) through TraCI: vehicle-weighted mean speed and vehicle count, and flow and occupancy from detectors when they exist.                            | High         | T          |
| FR-1.4  | The system shall reject records with a missing time stamp or segment ID and log them.                                                                                                                                                             | High         | T          |
| FR-1.5  | The system shall flag physically impossible values (negative flow or density, speed above 200 km/h) as invalid.                                                                                                                                   | High         | T          |
| FR-1.6  | The system shall fill short gaps in external data (default up to 5 minutes) by interpolation and mark the filled values.                                                                                                                          | Medium       | T          |
| FR-1.7  | At every control step, the system shall average each segment’s samples over the step and smooth the result exponentially (default factor 0.5); a step without vehicles on a segment shall be recorded as free flow at the legal limit and marked. | High         | T          |
| FR-1.8  | The system shall show a summary of each imported dataset or run: time range, record count, number of segments and missing-value ratio.                                                                                                            | Medium       | D          |
| FR-1.9  | The system shall store raw and processed data separately so that raw data are never overwritten; a run’s output folder shall not be overwritten by a new run with the same settings.                                                              | High         | I          |
| FR-1.10 | Before storage, the system shall reject or anonymise any field of external data that identifies individual vehicles or persons (e.g. plate numbers, device IDs), in line with KVKK.                                                               | Medium       | T          |

## 6.2 Segmentation and Features (FR-2)

| **ID** | **Requirement**                                                                                                                                                                                                                                                                        | **Priority** | **Verif.** |
|:-------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| FR-2.1 | The system shall build a road graph from the network description of DI-2, with segments as nodes and upstream–downstream adjacency as edges.                                                                                                                                           | High         | T          |
| FR-2.2 | The system shall divide the controlled route into segments by adding SUMO edges in order and closing a segment at the first edge boundary at which its length reaches the nominal length (default 500 m); for the default corridor this gives 14 segments, S01 to S14.                 | High         | T          |
| FR-2.3 | The system shall assign each edge of the controlled route, and each detector, to exactly one segment.                                                                                                                                                                                  | High         | T          |
| FR-2.4 | The system shall compute, for each segment and control step: mean speed, vehicle count, density (vehicle count divided by segment length and number of lanes), flow and occupancy when available, speed standard deviation, and the change of each over the last 5, 10 and 15 minutes. | High         | T          |
| FR-2.5 | The system shall label each segment and control step with a traffic state (free flow, unstable, congested) using the thresholds of Section 9.                                                                                                                                          | High         | T          |

## 6.3 Short-Term Forecasting (FR-3)

| **ID**  | **Requirement**                                                                                                                                                                                                  | **Priority** | **Verif.** |
|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| FR-3.1  | The system shall forecast the speed and flow of every segment 5, 10 and 15 minutes ahead (configurable).                                                                                                         | High         | T          |
| FR-3.2  | The system shall provide two baseline forecasters: persistence and the prototype’s damped trend ($\hat v_{t+1} = v_t + 0.5 (v_t - v_{t-1})$).                                                                    | High         | T          |
| FR-3.3  | The system shall provide a recurrent forecaster (LSTM or GRU) for comparison.                                                                                                                                    | Medium       | T          |
| FR-3.4  | The system shall provide a GNN forecaster (STGCN \[14\], DCRNN \[13\] or Graph WaveNet \[15\]; OI-3) on the road graph of FR-2.1 as the main forecaster.                                                         | High         | T          |
| FR-3.5  | The system shall compute a congestion risk score between 0 and 1 and a predicted traffic state for every segment and horizon.                                                                                    | High         | T          |
| FR-3.6  | The system shall split data into training, validation and test sets without overlap: by time for external data (default 70/15/15) and by seed for simulation data, so that test runs are never seen in training. | High         | I          |
| FR-3.7  | The system shall report MAE, RMSE and MAPE for every forecaster and horizon, and accuracy, precision, recall and F1-score for state prediction, on the test set.                                                 | High         | A          |
| FR-3.8  | The system shall save each trained model with version, training date, parameters, training data and test metrics.                                                                                                | Medium       | I          |
| FR-3.9  | The system shall let the analyst select the active forecaster.                                                                                                                                                   | Medium       | D          |
| FR-3.10 | The system shall update the forecasts of all segments at every control step.                                                                                                                                     | High         | T          |
| FR-3.11 | The system shall generate forecaster training data from SUMO runs with different seeds, demand levels, incident settings and kaos ratios (Mode A).                                                               | High         | D          |

## 6.4 Shock-Wave Detection (FR-4)

| **ID** | **Requirement**                                                                                                                                                                                                                                                                                                        | **Priority** | **Verif.** |
|:-------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| FR-4.1 | The system shall detect a shock wave when the speed drop between a segment and its downstream neighbour exceeds a threshold (default 20 km/h).                                                                                                                                                                         | High         | T          |
| FR-4.2 | The system shall estimate the upstream propagation speed of a detected wave from flow and density ($v_{sw} = \Delta q / \Delta k$).                                                                                                                                                                                    | Medium       | T          |
| FR-4.3 | The system shall classify a detected shock wave as a moving jam if its front moves upstream by at least one segment within $N$ control steps (default $N=6$, i.e. 3 minutes), and as a bottleneck queue otherwise (Section 9.2). The SPECIALIST-like baseline (FR-6.15) shall be activated only for moving jams \[8\]. | Medium       | T          |
| FR-4.4 | In simulation, the system shall count, per vehicle, the stops (speed below 0.1 m/s, SUMO’s `waitingCount`) and the stop-and-go events (speed below 20 km/h followed by speed above 40 km/h within 120 s).                                                                                                              | High         | T          |

## 6.5 Speed Limit Control (FR-5)

| **ID**  | **Requirement**                                                                                                                                                                                                                                                                                                                                                                                                                                          | **Priority** | **Verif.** |
|:--------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| FR-5.1  | The system shall compute a limit for each controlled segment at every control step (default 30 s).                                                                                                                                                                                                                                                                                                                                                       | High         | T          |
| FR-5.2  | Limits shall be drawn from the allowed set {50, 60, 70, 82} km/h (configurable), whose maximum is the legal limit of the corridor.                                                                                                                                                                                                                                                                                                                       | High         | T          |
| FR-5.3  | The system shall provide the prototype’s rule-based controller: for each segment, take the lowest forecast speed of the next two downstream segments and choose 50 km/h if it is below 35 km/h, 60 if below 55, 70 if below 70, and the legal limit otherwise (thresholds configurable). It is the fallback controller and is also evaluated as a controller.                                                                                            | High         | T          |
| FR-5.4  | The system shall provide a MARL controller in which each segment is an agent whose actions are the allowed limits, trained with a CTDE scheme (algorithm per OI-3, e.g. MAPPO or a DQN-based method) \[10, 11\].                                                                                                                                                                                                                                         | High         | D          |
| FR-5.5  | The MARL agents’ observations shall include the GNN forecasts (FR-3.4) of their own and neighbouring segments.                                                                                                                                                                                                                                                                                                                                           | High         | T          |
| FR-5.6  | The system shall pass every limit, whatever its source (MARL, rule-based controller, safe mode or override), through the safety filter of Section 8.3 before output, and log every corrected value with the rule that caused the correction.                                                                                                                                                                                                             | High         | T          |
| FR-5.7  | The system shall switch a segment to the rule-based controller automatically if the MARL controller or the GNN forecaster is unavailable or returns invalid values.                                                                                                                                                                                                                                                                                      | High         | T          |
| FR-5.8  | The system shall let an operator override a limit in any operating mode; the override shall pass the safety filter and take precedence until cleared (Section 2.8).                                                                                                                                                                                                                                                                                      | Medium       | D          |
| FR-5.9  | The system shall record every limit with simulation time, segment, raw and filtered value, controller, operating mode and the forecast that triggered it.                                                                                                                                                                                                                                                                                                | High         | I          |
| FR-5.10 | Operator decisions on a limit shall have the following effects. *Accept*: the limit, which is applied automatically at the control step, stays in force and the confirmation is logged. *Reject*: the segment keeps its currently applied limit for that control step instead of the new value (the kept limit still passes the safety filter), and the rejection is logged; a new limit is computed at the next control step. *Override*: as in FR-5.8. | Medium       | T          |

## 6.6 Simulation and Evaluation (FR-6)

| **ID**  | **Requirement**                                                                                                                                                                                                                                                                                                                                                                                | **Priority** | **Verif.** |
|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| FR-6.1  | The system shall run the eastbound Eskişehir Yolu corridor in SUMO with the corrected OpenStreetMap network, fixed main-road routes and westbound background traffic (Mode A).                                                                                                                                                                                                                 | High         | D          |
| FR-6.2  | The system shall implement two baselines: no control (fixed legal limit) and feedback MTFC \[9\].                                                                                                                                                                                                                                                                                              | High         | T          |
| FR-6.3  | The system shall apply the filtered limits to every edge of each segment through TraCI at every control step.                                                                                                                                                                                                                                                                                  | High         | D          |
| FR-6.4  | The system shall generate the driver population of a run from the compliant and impatient profiles of Section 9.4 with a configurable kaos ratio (default levels 0, 0.25, 0.5, 0.75, 1).                                                                                                                                                                                                       | High         | T          |
| FR-6.5  | The system shall provide low, medium and high demand scenarios without an incident.                                                                                                                                                                                                                                                                                                            | Medium       | D          |
| FR-6.6  | The system shall run every controller on identical scenarios, kaos ratios and seeds (default seeds 1, 2, 3).                                                                                                                                                                                                                                                                                   | High         | I          |
| FR-6.7  | The system shall report, per run: average travel time, throughput, average number of stops, average waiting time, speed standard deviation, fuel use and CO₂ per vehicle, lane changes per vehicle, risky approaches (TTC below 1.5 s) and hard-braking situations (DRAC above 3 m/s²) per 100 vehicles, number of limit changes, and the release time of NFR-14 (definitions in Section 9.3). | High         | A          |
| FR-6.8  | The system shall report the percentage change of each metric relative to no control in the same scenario, kaos ratio and seed.                                                                                                                                                                                                                                                                 | High         | T          |
| FR-6.9  | The system shall stop a run safely, save partial outputs, mark the run as incomplete and notify the user if SUMO terminates with an error or is closed early.                                                                                                                                                                                                                                  | Medium       | T          |
| FR-6.10 | The system shall export evaluation results as CSV files and figures (PNG/PDF).                                                                                                                                                                                                                                                                                                                 | Medium       | T          |
| FR-6.11 | The system shall run the scenario matrix of Section 9.5 as one batch job with a configurable number of parallel runs (default 4) and collect all results in one report.                                                                                                                                                                                                                        | Medium       | D          |
| FR-6.12 | Mode B only: if real data are available, the system shall calibrate the demand and car-following parameters of the scenario against the measured segment speeds and flows and report the calibration error.                                                                                                                                                                                    | Medium       | A          |
| FR-6.13 | The system shall simulate an incident with configurable location, closed lanes, start time and duration (default: the two right lanes of three at km 6.9, from minute 10 for 15 minutes).                                                                                                                                                                                                      | High         | D          |
| FR-6.14 | The system shall report travel time, stops and lane changes separately for compliant drivers, impatient drivers and trucks.                                                                                                                                                                                                                                                                    | Medium       | A          |
| FR-6.15 | The system shall implement a SPECIALIST-like rule-based VSL baseline \[7\] that is activated only for moving jams (FR-4.3).                                                                                                                                                                                                                                                                    | Medium       | T          |

## 6.7 Web Dashboard, Logging and Users (FR-7)

| **ID**  | **Requirement**                                                                                                                                                     | **Priority** | **Verif.** |
|:--------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| FR-7.1  | The dashboard shall provide the live view of UI-1 and UI-2, connected to a running simulation through SI-4 and updated at every control step without a page reload. | High         | D          |
| FR-7.2  | The dashboard shall provide the replay view of UI-5 for any completed run stored in the format of DI-1.                                                             | High         | D          |
| FR-7.3  | The dashboard shall provide the compare view of UI-6.                                                                                                               | High         | D          |
| FR-7.4  | The dashboard shall provide the alert panel of UI-4.                                                                                                                | Medium       | D          |
| FR-7.5  | The system shall log every operator action, configuration change and model version change with a time stamp and the user (limits are logged by FR-5.9).             | High         | I          |
| FR-7.6  | The system shall require users to log in with a username and password.                                                                                              | Medium       | T          |
| FR-7.7  | The system shall support three roles (operator, researcher/analyst, administrator) with different permissions.                                                      | Low          | T          |
| FR-7.8  | Only analysts and administrators shall be able to import data, train models and start simulations.                                                                  | Low          | T          |
| FR-7.9  | The administrator shall be able to create, edit and deactivate user accounts.                                                                                       | Low          | D          |
| FR-7.10 | An authorised user shall be able to change global settings: control step, allowed limit set, alert threshold, number of parallel runs and data retention period.    | Medium       | D          |
| FR-7.11 | After 5 consecutive failed login attempts the system shall lock the account for 15 minutes and log the event.                                                       | Low          | T          |
| FR-7.12 | The live view shall show, for every segment, which controller and operating mode produced its current limit.                                                        | Medium       | D          |
| FR-7.13 | The project website shall link to the dashboard and to a recorded demonstration of it.                                                                              | Low          | I          |

# 7 Data Requirements

## 7.1 Logical Data Model

The system stores eight entities. The table below gives their main attributes; the physical database design is part of the SDD. All speeds are in km/h.

**Time scales.** The system uses four time scales: the simulation step (0.5 s), the measurement interval at which segment speeds are sampled (5 s, FR-1.3), the logging interval at which run files are written (10 s, DI-1) and the control step at which limits are decided (30 s, FR-5.1). Forecasts look 5–15 minutes ahead (FR-3.1).

**Time convention.** In simulation runs, time is stored as `sim_time_s`, the number of seconds since the start of the run, together with `run_id`. Time stamps of real data (Mode B) are ISO 8601 values in the Europe/Istanbul time zone.

| **Entity**     | **Main attributes**                                                                                                                              | **Created by**         |
|:---------------|:-------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------|
| Segment        | segment_id (S01–S14), start and end km, length (m), lanes, legal limit, edges, upstream and downstream segment_id                                | FR-2.1–FR-2.3          |
| Measurement    | run_id and sim_time_s (or time stamp), segment_id, mean speed, vehicle count, density, flow, occupancy, source, is_filled, is_valid, no_vehicles | FR-1.1–FR-1.7, FR-2.4  |
| Forecast       | issue time, segment_id, horizon (min), predicted speed and flow, risk score, predicted state, model_version                                      | FR-3.1, FR-3.5         |
| Limit          | time, segment_id, raw limit, filtered limit, controller, operating mode, forecast used, correcting rule (if any)                                 | FR-5.1, FR-5.6, FR-5.9 |
| OperatorAction | time, user_id, segment_id, action (accept, reject, override, clear), value                                                                       | FR-5.8, FR-7.5         |
| ModelVersion   | model_id, type (GNN, LSTM/GRU, MARL), version, training date, parameters, training data, test metrics, active flag                               | FR-3.8, FR-3.9         |
| Run            | run_id, controller, scenario (demand level, incident settings), kaos ratio, seed, data mode, start time, complete flag, metrics of FR-6.7        | FR-6.1–FR-6.15         |
| User           | user_id, username, password hash, role, active flag, last login, failed-login counter, locked-until time                                         | FR-7.6–FR-7.11         |

## 7.2 Data Requirements

| **ID** | **Requirement**                                                                                                                                             | **Priority** | **Verif.** |
|:-------|:------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| DR-1   | Every Measurement, Forecast and Limit shall reference an existing Segment; records with an unknown segment_id shall be rejected.                            | High         | T          |
| DR-2   | Run outputs and logs shall be kept at least until the end of CENG 408.                                                                                      | Medium       | I          |
| DR-3   | Each Run shall store the configuration, scenario, kaos ratio, seed, network version and model versions needed to reproduce it (NFR-28).                     | High         | I          |
| DR-4   | Filled, invalid and no-vehicle values shall stay marked in all later processing and exports.                                                                | High         | T          |
| DR-5   | Run outputs and the dashboard database shall also be stored in the project repository or a shared team drive, so that no single laptop holds the only copy. | Medium       | I          |

# 8 Non-Functional Requirements

Priorities follow Section 6; High-priority NFRs are acceptance conditions (Section 9.7). Numeric targets below are initial values. They are confirmed with the advisor after the baseline experiments in Mode A (OI-5) and, if real data become available, after their time resolution is known (OI-1). The reference machine is defined in Section 2.6.

## 8.1 Performance

| **ID** | **Requirement**                                                                                                                                                                         | **Priority** | **Verif.** |
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| NFR-1  | One full control cycle (collect, forecast, detect, control, filter, apply) for a corridor of up to 50 segments shall finish within 10% of the control step (under 3 s for a 30 s step). | High         | T          |
| NFR-2  | GNN and MARL inference for one control step shall take under 1 s on the reference machine’s CPU.                                                                                        | Medium       | T          |
| NFR-3  | The dashboard shall load within 3 s, and the live view shall show new values within 5 s of the end of a control step.                                                                   | Medium       | T          |
| NFR-4  | A 60-minute scenario with control shall run in under 5 minutes of wall-clock time on the reference machine without the GUI (the prototype takes about 45 s).                            | High         | T          |

## 8.2 Accuracy and Effectiveness

| **ID** | **Requirement**                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Priority** | **Verif.** |
|:-------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| NFR-5  | The GNN forecaster shall achieve a lower MAE and RMSE than both baseline forecasters of FR-3.2 on the test set at the 15-minute horizon.                                                                                                                                                                                                                                                                                                         | High         | A          |
| NFR-6  | State prediction shall reach an F1-score of at least 0.80 for the congested class on the test set.                                                                                                                                                                                                                                                                                                                                               | Medium       | A          |
| NFR-7  | Initial targets: in the incident scenario at a kaos ratio of 0.5, averaged over the seeds, the MARL controller shall, compared with no control, (a) reduce the speed standard deviation by at least 15%, (b) reduce the average number of stops, (c) not increase the average travel time by more than 5%, and (d) not increase risky approaches (TTC below 1.5 s). Target (d) addresses the weakness of the prototype controller (Section 9.6). | Medium       | A          |

## 8.3 Safety

| **ID** | **Requirement**                                                                                                                                                                                                                                                                                                                                                                                                                                    | **Priority** | **Verif.** |
|:-------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| NFR-8  | A limit shall never exceed the legal limit of the segment and shall always be a member of the allowed set (FR-5.2).                                                                                                                                                                                                                                                                                                                                | High         | T          |
| NFR-9  | Between two consecutive control steps, a segment’s limit shall decrease by at most 20 km/h and increase by at most one step of the allowed set. With the set {50, 60, 70, 82} km/h the allowed single-step changes are therefore 82→70; 70→60 or 50; 60→50; and 50→60, 60→70, 70→82. A first reduction from 82 km/h always goes to 70 km/h, which gives drivers a gentle first warning; this is the behaviour of the prototype. Subject to NFR-12. | High         | T          |
| NFR-10 | A segment’s limit shall be at most two steps of the allowed set above the limit of its downstream neighbour (e.g. 82 above 60 is allowed, 82 above 50 is not), so that vehicles approaching a slow zone slow down gradually; this is the behaviour of the prototype. Subject to NFR-12.                                                                                                                                                            | High         | T          |
| NFR-11 | If input data are missing or invalid for a segment and no override is active, the system shall raise an alert within one control step and move the segment’s limit to the legal limit, changing it no faster than NFR-9 allows.                                                                                                                                                                                                                    | High         | T          |
| NFR-12 | When the safety rules cannot all be met in one control step, the safety filter shall apply them in this order: (1) NFR-8; (2) NFR-10; (3) NFR-9 and NFR-13; (4) the target value of the active mode. It shall output the allowed value closest to the target that meets the higher-ranked rules and log every rule it could not meet.                                                                                                              | High         | T          |
| NFR-13 | To prevent oscillation, a limit shall be raised only after the higher target has held for 2 consecutive control steps, and a segment’s limit shall not change direction (from falling to rising or back) more than twice within any 5-minute window.                                                                                                                                                                                               | High         | T          |
| NFR-14 | Limit release: in the incident scenario, after the measured speeds of all segments downstream of a segment have stayed above 70 km/h for 2 consecutive control steps, that segment’s limit shall return to the legal limit within 5 minutes (initial target).                                                                                                                                                                                      | Medium       | A          |

## 8.4 Reliability and Availability

| **ID** | **Requirement**                                                                                                                                                                                      | **Priority** | **Verif.** |
|:-------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| NFR-15 | If the MARL controller or the GNN forecaster fails, the rule-based fallback (FR-5.7) shall take over within one control step.                                                                        | High         | T          |
| NFR-16 | If the back end crashes, the outputs of completed runs shall be preserved and an interrupted run shall be marked incomplete (FR-6.9); the back end shall be restartable with one documented command. | Medium       | D          |
| NFR-17 | The back end shall run the full scenario matrix as one batch job (FR-6.11) without crashing.                                                                                                         | Medium       | T          |

## 8.5 Security and Privacy

| **ID** | **Requirement**                                                                                                                                                                                                                 | **Priority** | **Verif.** |
|:-------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| NFR-18 | KGM and partner data (Mode B) shall be stored only on approved storage and access-controlled by role.                                                                                                                           | Medium       | I          |
| NFR-19 | Passwords shall be stored only as salted hashes (e.g. bcrypt); when the dashboard is reachable from outside the team’s machines, all traffic shall use HTTPS.                                                                   | Medium       | I          |
| NFR-20 | Exports (FR-6.10, UC-09) and dashboard views of real data shall contain only segment-level aggregated values, in line with KVKK; vehicle-level records may be exported only from simulation runs, whose vehicles are synthetic. | Medium       | T          |

## 8.6 Usability

| **ID** | **Requirement**                                                                                                       | **Priority** | **Verif.** |
|:-------|:----------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| NFR-21 | After a 15-minute introduction, an operator shall find the forecast and current limit of any segment within 3 clicks. | Low          | D          |
| NFR-22 | The dashboard shall use a colour scheme distinguishable by colour-blind users and show a legend for every colour.     | Low          | I          |

## 8.7 Maintainability, Portability and Scalability

| **ID** | **Requirement**                                                                                                                                                                                    | **Priority** | **Verif.** |
|:-------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|:-----------|
| NFR-23 | Forecasters and controllers shall implement common interfaces, so that a new one (e.g. the GNN in place of the damped trend) can be added without changing other modules.                          | Medium       | I          |
| NFR-24 | All experiment parameters (control step, allowed set, thresholds, scenarios, kaos ratios, seeds, parallel runs) shall live in configuration files, not in code.                                    | Medium       | I          |
| NFR-25 | The system shall be installable on Ubuntu 22.04 or later with SUMO 1.28 by following the README; a container setup is optional.                                                                    | Medium       | D          |
| NFR-26 | Code shall be kept in a Git repository with a README and setup instructions, follow PEP 8, and reach at least 70% unit-test coverage for the data, forecasting, control and safety-filter modules. | Medium       | I          |
| NFR-27 | New data sources (road sensors, cameras, connected vehicles, V2X) shall be addable through a new ingestion adapter without changing other modules.                                                 | Low          | I          |
| NFR-28 | Experiments shall be reproducible: the same seed, configuration, network version and model versions shall give the same results.                                                                   | High         | T          |

# 9 Verification: Metrics, Scenarios and Prototype Results

This section gives the exact definitions behind the testable requirements, so that every number in FR-2.5, FR-4, FR-6.7 and NFR-5 to NFR-14 is measured the same way by every team member. Default thresholds are initial values (OI-5).

## 9.1 Traffic State and Risk

Flow, density and speed of a segment are linked by the fundamental relation of traffic flow \[3\]:

$$q = k \cdot v$$

With $v_{\mathrm{lim}}$ the legal limit of the segment (82 km/h) and $\sigma_v$ the standard deviation of vehicle speeds in the control step, the traffic state is:

- **Free flow:** $v \ge 0.7 v_{\mathrm{lim}}$ (about 57 km/h) and $\sigma_v < 10$ km/h;

- **Congested:** $v < 0.4 v_{\mathrm{lim}}$ (about 33 km/h);

- **Unstable:** all other cases.

The congestion risk $r_i(t,h) \in [0,1]$ of segment $i$ is the probability, given by the forecaster, that the segment is congested at time $t+h$.

## 9.2 Shock Waves and Stops

A shock wave between segment $i$ and its downstream neighbour $i+1$ is detected (FR-4.1) when

$$v_i(t) - v_{i+1}(t) > \Delta v_{\mathrm{th}}, \qquad \Delta v_{\mathrm{th}} = 20~\text{km/h (default)}.$$

Its propagation speed (FR-4.2) follows from the flows and densities upstream ($a$) and downstream ($b$) of the front:

$$v_{sw} = \frac{q_b - q_a}{k_b - k_a}$$

A negative $v_{sw}$ means the wave moves upstream.

**Moving jam or bottleneck queue (FR-4.3).** The front of a detected wave is the boundary between the last uncongested and the first congested segment. If the front moves upstream by at least one segment within $N$ control steps (default $N = 6$, i.e. 3 minutes), the wave is a *moving jam*; otherwise it is a *bottleneck queue*. With segments of 0.5–0.8 km this means that the front moves upstream at roughly 10–16 km/h or faster; moving jams typically travel upstream at about 15 km/h \[17\]. The queue behind the incident of the default scenario is a bottleneck queue.

A stop (FR-4.4) is counted each time a vehicle’s speed falls below 0.1 m/s (SUMO’s `waitingCount`). A stop-and-go event is counted when a vehicle’s speed falls below 20 km/h and rises above 40 km/h again within 120 s.

## 9.3 Evaluation Metrics

Trip-based metrics are computed over the eastbound vehicles of a run; the incident vehicles and the westbound background traffic are excluded, as in the prototype.

| **Metric**                 | **Definition**                                                                                                                                                                                                     | **Unit**    | **Used in**    |
|:---------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------|:---------------|
| Travel time                | Trip duration plus departure delay, averaged over vehicles                                                                                                                                                         | s           | FR-6.7, NFR-7  |
| Throughput                 | Eastbound vehicles leaving the corridor per hour                                                                                                                                                                   | veh/h       | FR-6.7         |
| Stops                      | Average number of stops per vehicle (Section 9.2)                                                                                                                                                                  | 1/veh       | FR-6.7, NFR-7  |
| Waiting time               | Average time per vehicle with speed below 0.1 m/s                                                                                                                                                                  | s           | FR-6.7         |
| Speed standard deviation   | Standard deviation of the speeds of all eastbound vehicles on the corridor, sampled every logging interval (10 s) and averaged over the run                                                                        | km/h        | FR-6.7, NFR-7  |
| Fuel and CO₂               | SUMO emission device, averaged per vehicle                                                                                                                                                                         | g/veh       | FR-6.7         |
| Lane changes               | Lane changes per vehicle from SUMO’s lane-change output; changes made for speed gain are also reported separately                                                                                                  | 1/veh       | FR-6.7         |
| Risky approaches           | SSM conflicts (range 50 m) of an eastbound vehicle with minimum $\mathrm{TTC} < 1.5$ s, where $\mathrm{TTC} = g/(v_f - v_l)$ for a follower faster than its leader and $g$ is the gap                              | per 100 veh | FR-6.7, NFR-7  |
| Hard braking               | SSM conflicts with maximum DRAC $> 3.0$ m/s²                                                                                                                                                                       | per 100 veh | FR-6.7         |
| Limit changes              | Number of segment limit changes in a run                                                                                                                                                                           | count       | FR-6.7, NFR-13 |
| Release time               | For each segment, time from the moment all downstream segments have stayed above 70 km/h for 2 consecutive control steps to the moment its limit is back at the legal limit; the maximum over segments is reported | min         | FR-6.7, NFR-14 |
| Improvement                | $\Delta\% = (M_{\mathrm{ctrl}} - M_{\mathrm{base}})/M_{\mathrm{base}} \times 100$ against no control                                                                                                               | %           | FR-6.8         |
| Forecast error             | $\mathrm{MAE} = \frac{1}{N}\sum \lvert y-\hat y\rvert$, $\mathrm{RMSE} = \sqrt{\frac{1}{N}\sum (y-\hat y)^2}$, $\mathrm{MAPE} = \frac{100}{N}\sum \bigl\lvert\frac{y-\hat y}{y}\bigr\rvert$                        | km/h, %     | FR-3.7, NFR-5  |
| F1-score                   | $F_1 = 2PR/(P+R)$, $P$ precision and $R$ recall of the congested class                                                                                                                                             | –           | FR-3.7, NFR-6  |
| Calibration error (Mode B) | RMSE between simulated and measured segment speed and flow                                                                                                                                                         | km/h, veh/h | FR-6.12        |

## 9.4 Driver Profiles

Passenger cars are drawn from two profiles; the kaos ratio is the share of impatient drivers. The parameters are those of the prototype \[20\], using SUMO’s Krauss and LC2013 models.

| **Parameter**   | **Compliant**  | **Impatient**  | **Meaning**                                                     |
|:----------------|:---------------|:---------------|:----------------------------------------------------------------|
| speedFactor     | 1.0            | 1.15           | Desired speed relative to the limit (82 or up to about 94 km/h) |
| tau             | 1.2 s          | 0.6 s          | Time gap to the leader (about 27 m or 14 m at 82 km/h)          |
| minGap          | 2.5 m          | 1.5 m          | Gap kept when stopped                                           |
| sigma           | 0.2            | 0.7            | Driver imperfection                                             |
| accel / decel   | 2.6 / 4.5 m/s² | 3.2 / 6.0 m/s² | Normal acceleration and braking                                 |
| lcSpeedGain     | 1.0            | 8.0            | Eagerness to change lanes for speed                             |
| lcKeepRight     | 1.0            | 0.0            | Willingness to return to the right lane                         |
| lcAssertive     | 1.0            | 3.0            | Willingness to accept small gaps                                |
| lcCooperative   | 1.0            | 0.2            | Willingness to make room for others                             |
| lcOvertakeRight | 0              | 1              | Overtaking on the right                                         |

Trucks (12 m long, maximum speed 90 km/h, time gap 1.5 s) are added at 150 veh/h in every scenario.

## 9.5 Evaluation Scenario Matrix

Every controller is run on identical scenarios, kaos ratios and seeds (FR-6.6). A run lasts 60 minutes of simulated time. The incident scenario uses the prototype’s demand profile: eastbound 1,800 veh/h for the first 5 minutes (warm-up), 3,600 veh/h from minute 5 to 30 (peak) and 1,800 veh/h from minute 30 to 40, plus trucks; westbound background traffic of 2,400 veh/h. The low, medium and high demand scenarios use the same profile without the incident, with the peak scaled to levels set by the simulation pair (OI-5).

| **Factor**   | **Levels**                                                                                   | **Count** |
|:-------------|:---------------------------------------------------------------------------------------------|:----------|
| Controller   | No control; MTFC; SPECIALIST-like (Medium, FR-6.15); rule-based (prototype); MARL (proposed) | 5         |
| Scenario     | Low, medium, high demand; incident at peak demand                                            | 4         |
| Kaos ratio   | 0, 0.25, 0.5, 0.75, 1                                                                        | 5         |
| Random seeds | 1, 2, 3                                                                                      | 3         |
| Total runs   | $5 \times 4 \times 5 \times 3$                                                               | 300       |

**Computation budget.** A prototype run takes about 45 s without the GUI. With four runs in parallel (FR-6.11), the 300 runs need roughly 1–2 hours for the rule-based controllers and up to about 6 hours at the NFR-4 limit of 5 minutes per run. MARL training is done separately and needs many more runs.

## 9.6 Prototype Results

The prototype’s rule-based controller was compared with no control in the incident scenario at five kaos ratios, with 3 seeds each and about 2,050 eastbound vehicles per run. The table gives the change of the controller against no control (negative is better except for lane changes, where positive means more changes).

| **Metric (change vs no control)** | **Kaos 0** | **0.25** | **0.5** | **0.75** | **1**  |
|:----------------------------------|:-----------|:---------|:--------|:---------|:-------|
| Speed standard deviation          | −23.3%     | −24.3%   | −23.2%  | −20.4%   | −22.4% |
| Stops per vehicle                 | −21.3%     | −24.4%   | −24.6%  | −18.0%   | −30.9% |
| Travel time                       | +0.4%      | +2.2%    | +1.7%   | +0.7%    | −0.9%  |
| Fuel per vehicle                  | −5.0%      | −5.7%    | −5.6%   | −5.7%    | −5.5%  |
| Risky approaches (TTC \< 1.5 s)   | −6.0%      | +12.9%   | +13.1%  | +5.8%    | −15.4% |
| Hard braking (DRAC \> 3 m/s²)     | −36.0%     | −0.3%    | −8.7%   | −4.6%    | −28.9% |
| Lane changes per vehicle          | +45.4%     | +38.7%   | +28.3%  | +22.0%   | +16.9% |

The results show what the product must keep and what it must improve (Figure 6):

- **Keep:** about 20–24% lower speed standard deviation, 18–31% fewer stops and about 5% less fuel at every kaos ratio, with travel time within ±2.2%. The controller does not remove the bottleneck at the incident; it smooths the approach to it.

- **Improve:** limits are released late after the incident (NFR-14); some segments oscillate between 70 and 82 km/h (NFR-13); in mixed traffic (kaos 0.25–0.75) risky approaches increase by 6–13% because compliant drivers slow down while impatient drivers do not (NFR-7(d)); lane changes increase (reported by FR-6.7).

<img src="images/fig6_timespace.png" alt="Figure 6">

*Figure 6: Time–space diagrams of one prototype run pair (incident scenario, kaos ratio 0.5, seed 2). The rule-based controller lowers the limits upstream of the incident and smooths the approach to the queue, but releases the limits late and shows some 70/82 km/h oscillation near the start of the corridor.*

## 9.7 Acceptance Summary

The CENG 408 product is accepted, in Mode A, when all High-priority requirements (functional, data and non-functional) pass their verification; in particular, no run of the scenario matrix violates NFR-8, or violates NFR-9, NFR-10 or NFR-13 without a correction logged under NFR-12. Medium-priority requirements are planned; any that is not met is reported with the reason. Low-priority requirements are implemented if time allows. NFR-6, NFR-7 and NFR-14 are initial targets: the results against them are reported, and if a target is not met the gap is explained and the rule-based controller still meets the prototype results above. If the SPECIALIST-like baseline (FR-6.15) is not implemented, the scenario matrix runs with the remaining controllers. Results in Mode B, if real data become available, are reported separately and are not an acceptance condition. The table below summarises the requirements by priority.

| **Group**                                | **High** | **Medium** | **Low** | **Total** |
|:-----------------------------------------|:---------|:-----------|:--------|:----------|
| Data collection and preprocessing (FR-1) | 5        | 5          | 0       | 10        |
| Segmentation and features (FR-2)         | 5        | 0          | 0       | 5         |
| Short-term forecasting (FR-3)            | 8        | 3          | 0       | 11        |
| Shock-wave detection (FR-4)              | 2        | 2          | 0       | 4         |
| Speed limit control (FR-5)               | 8        | 2          | 0       | 10        |
| Simulation and evaluation (FR-6)         | 8        | 7          | 0       | 15        |
| Web dashboard, logging and users (FR-7)  | 4        | 4          | 5       | 13        |
| Data requirements (DR)                   | 3        | 2          | 0       | 5         |
| Non-functional (NFR)                     | 11       | 14         | 3       | 28        |
| **Total**                                | **54**   | **39**     | **8**   | **101**   |

# 10 Traceability and Open Issues

## 10.1 Project Objectives to Requirements

| **Objective (project proposal)**                          | **Requirements**                                             |
|:----------------------------------------------------------|:-------------------------------------------------------------|
| O1: Predict short-term congestion risk from traffic data  | FR-1.3, FR-1.7, FR-2.4, FR-2.5, FR-3.1–FR-3.11, NFR-5, NFR-6 |
| O2: Generate a dynamic recommended speed per segment      | FR-2.2, FR-5.1–FR-5.10, NFR-8–NFR-14                         |
| O3: Reduce stop-and-go behaviour while keeping throughput | FR-4.1–FR-4.4, FR-6.7, NFR-7, NFR-14                         |
| O4: Compare against baselines with measurable indicators  | FR-6.1–FR-6.15, UI-6, DR-3, NFR-28                           |
| O5: Scalable architecture for sensors, cameras, V2X       | DI-1, DI-2, SI-4, NFR-23, NFR-27                             |
| O6: Web-based dashboard (proposal prototype)              | FR-7.1–FR-7.13, UI-1–UI-6, SI-4, NFR-3, NFR-21, NFR-22       |

## 10.2 Use Cases to Requirements

| **Use case**                                 | **Requirements**                                                                                |
|:---------------------------------------------|:------------------------------------------------------------------------------------------------|
| UC-01 Log in                                 | FR-7.6, FR-7.11, CI-2, NFR-19                                                                   |
| UC-02 Import traffic data                    | FR-1.1–FR-1.10, DI-1                                                                            |
| UC-03 Configure corridor and segments        | FR-2.1–FR-2.3, FR-5.2, DI-2                                                                     |
| UC-04 Train and benchmark forecasting models | FR-2.4, FR-2.5, FR-3.1–FR-3.11                                                                  |
| UC-05 Monitor corridor and alerts            | FR-3.5, FR-3.10, FR-4.1, FR-5.1–FR-5.7, FR-7.1, FR-7.4, FR-7.12, UI-1, UI-2, UI-4, SI-4, NFR-11 |
| UC-06 Review / override a limit              | FR-5.8–FR-5.10, FR-7.5, UI-3, NFR-12                                                            |
| UC-07 Run simulation experiment              | FR-4.2–FR-4.4, FR-6.1–FR-6.6, FR-6.9, FR-6.11–FR-6.13, FR-6.15, SI-1                            |
| UC-08 Compare controllers                    | FR-6.7, FR-6.8, FR-6.14, FR-7.2, FR-7.3, UI-5, UI-6                                             |
| UC-09 Export results                         | FR-6.10, DR-4, NFR-20                                                                           |
| UC-10 Manage users and settings              | FR-7.5, FR-7.7–FR-7.10                                                                          |

## 10.3 Literature Review and Prototype to Requirements

| **Finding**                                                                                                                                    | **Requirements**                                  |
|:-----------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------|
| Jams can form without bottlenecks when density passes a critical value; instability must be detected early \[5\]                               | FR-3.5, FR-4.1, FR-4.4                            |
| Field VSL shows clear safety benefits, but throughput gains are not proven \[6\]                                                               | FR-6.7 (throughput measured), NFR-7, NFR-8–NFR-14 |
| SPECIALIST resolved most shock waves it was activated for in the A12 field test; activations for the wrong jam type reduce effectiveness \[8\] | FR-4.3, FR-6.15                                   |
| Feedback MTFC is an established VSL baseline \[9\]                                                                                             | FR-6.2                                            |
| MARL-based VSL has been deployed in the field; segments map naturally to agents \[10, 11\]                                                     | FR-5.4, FR-5.5                                    |
| Spatio-temporal GNNs are the state of the art in short-term forecasting \[12\]                                                                 | FR-3.4, FR-3.7, NFR-5                             |
| Driver compliance strongly affects VSL benefits on the Istanbul D-100 \[16\]                                                                   | FR-6.4, FR-6.14                                   |
| İBB open data are hourly and too coarse for stop-and-go waves \[19\]                                                                           | DI-1, Section 2.9, OI-1                           |
| Controllers must be evaluated in a simulator because they cannot be tested on public roads during the project \[3\]                            | FR-6.1, Section 2.9                               |
| Prototype: speed deviation, stops and fuel fall at every kaos ratio \[20\]                                                                     | NFR-7 (targets), FR-5.3                           |
| Prototype: late limit release and 70/82 km/h oscillation \[20\]                                                                                | NFR-13, NFR-14                                    |
| Prototype: risky approaches rise in mixed traffic; ten parallel runs exhausted 15 GB RAM \[20\]                                                | NFR-7(d), FR-6.14; FR-6.11                        |

## 10.4 Open Issues

- **OI-1** Will KGM share segment-level traffic data (Mode B), under which agreement, and with what time resolution and coverage? Until this is settled, all targets are set for Mode A.

- **OI-2** Confirm the legal limit of the whole corridor (three short edges carry 80 km/h in OSM) and the exact incident location (km 6.9 between ODTÜ and Söğütözü; prototype coordinate 39.90891, 32.79434).

- **OI-3** Final choice of the GNN model (STGCN, DCRNN or Graph WaveNet) and of the MARL algorithm (e.g. MAPPO or a DQN-based method).

- **OI-4** Confirm the surrogate safety thresholds (TTC 1.5 s, DRAC 3 m/s²).

- **OI-5** Default thresholds and targets (rule thresholds 35/55/70 km/h, risk threshold, moving-jam window, demand levels of the scenarios, targets of NFR-7 and NFR-14) and the size of the scenario matrix, to be confirmed after the baseline experiments.

- **OI-6** Will an industrial partner join the project? Contacts are ongoing.

- **OI-7** *Closed:* team responsibilities are assigned (Team Responsibilities).

- **OI-8** The simulation pair adds flow and occupancy (E1/E2 detectors or TraCI) to the run outputs and switches to the English field names of DI-1.

- **OI-9** The web pair chooses the front-end and back-end frameworks of the dashboard and agrees on the live data interface SI-4 with the simulation pair.

- **OI-10** Exact submission date (end of week 9 of the management plan) and the page structure of the GitHub Wiki, to be confirmed with the advisor.

# References

\[1\] IEEE, “IEEE Recommended Practice for Software Requirements Specifications,” IEEE Std 830-1998, 1998.

\[2\] ISO/IEC/IEEE, “Systems and software engineering—Life cycle processes—Requirements engineering,” ISO/IEC/IEEE 29148:2018, 2018.

\[3\] E. K. Çağlar, Ö. Alpşahin, G. Güler, E. Yüce, Ş. Y. Yardımcı, and B. Kavuncu, “AI-Based Dynamic Traffic Flow and Speed Management System: Literature Review,” CENG 407, Çankaya University, 2026.

\[4\] CENG 407/408 Project Coordination, “CENG 407/408 Graduation Projects Management Plan,” Çankaya University.

\[5\] Y. Sugiyama, M. Fukui, M. Kikuchi, K. Hasebe, A. Nakayama, K. Nishinari, S. Tadaki, and S. Yukawa, “Traffic jams without bottlenecks—experimental evidence for the physical mechanism of the formation of a jam,” *New Journal of Physics*, vol. 10, 033001, 2008.

\[6\] X.-Y. Lu and S. E. Shladover, “Review of variable speed limits and advisories: Theory, algorithms, and practice,” *Transportation Research Record*, vol. 2423, no. 1, pp. 15–23, 2014.

\[7\] A. Hegyi, S. P. Hoogendoorn, M. Schreuder, H. Stoelhorst, and F. Viti, “SPECIALIST: A dynamic speed limit control algorithm based on shock wave theory,” in *Proc. IEEE ITSC*, 2008, pp. 827–832.

\[8\] A. Hegyi and S. P. Hoogendoorn, “Dynamic speed limit control to resolve shock waves on freeways—Field test results of the SPECIALIST algorithm,” in *Proc. IEEE ITSC*, 2010, pp. 519–524.

\[9\] R. C. Carlson, I. Papamichail, and M. Papageorgiou, “Mainstream traffic flow control on freeways using variable speed limits,” *Transportes*, vol. 21, no. 3, pp. 56–65, 2013.

\[10\] K. Kušić, E. Ivanjko, F. Vrbanić, M. Gregurić, and I. Dusparic, “Spatial-temporal traffic flow control on motorways using distributed multi-agent reinforcement learning,” *Mathematics*, vol. 9, no. 23, 3081, 2021.

\[11\] Y. Zhang et al., “Field deployment of multi-agent reinforcement learning based variable speed limit controllers,” in *Proc. IEEE ITSC*, 2024, pp. 776–783.

\[12\] W. Jiang and J. Luo, “Graph neural network for traffic forecasting: A survey,” *Expert Systems with Applications*, 2022.

\[13\] Y. Li, R. Yu, C. Shahabi, and Y. Liu, “Diffusion convolutional recurrent neural network: Data-driven traffic forecasting,” in *Proc. ICLR*, 2018.

\[14\] B. Yu, H. Yin, and Z. Zhu, “Spatio-temporal graph convolutional networks: A deep learning framework for traffic forecasting,” in *Proc. IJCAI*, 2018.

\[15\] Z. Wu, S. Pan, G. Long, J. Jiang, and C. Zhang, “Graph WaveNet for deep spatial-temporal graph modeling,” in *Proc. IJCAI*, 2019.

\[16\] M. Sadat and H. B. Çelikoğlu, “Simulation-based variable speed limit systems modelling: An overview and a case study on Istanbul freeways,” *Transportation Research Procedia*, vol. 22, pp. 607–614, 2017.

\[17\] M. Treiber, A. Hennecke, and D. Helbing, “Congested traffic states in empirical observations and microscopic simulations,” *Physical Review E*, vol. 62, no. 2, pp. 1805–1824, 2000.

\[18\] P. A. Lopez et al., “Microscopic traffic simulation using SUMO,” in *Proc. 21st IEEE ITSC*, 2018, pp. 2575–2582.

\[19\] İstanbul Metropolitan Municipality, “Hourly Traffic Density Data Set,” İBB Open Data Portal. \[Online\]. Available: <https://data.ibb.gov.tr>

\[20\] Project team, “Eskişehir Yolu dynamic speed management prototype (eskisehir_demo): SUMO network, scenarios, driver profiles and rule-based controller,” CENG 407 project repository, Çankaya University, Nov. 2026.

# A Statement of Non-Plagiarism

We hereby declare that all information in this document has been obtained and presented in accordance with academic rules and ethical conduct, and that the work we are submitting in this document, except where we have indicated, is our own work.

| **Student name**     | **Student no.** | **Date** | **Signature** |
|:---------------------|:----------------|:---------|:--------------|
| Enes Kaan Çağlar     | 202111074       |          |               |
| Ömer Alpşahin        | 202211006       |          |               |
| Gökhan Güler         | 202311039       |          |               |
| Ege Yüce             | 202311088       |          |               |
| Şükrü Yavuz Yardımcı | 202211073       |          |               |
| Bora Kavuncu         | 202311044       |          |               |
