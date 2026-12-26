# CENG 407 Final Project Report

**AI-Based Dynamic Traffic Flow and Speed Management System** — CENG 407 | Fall 2026 | Version 1.0 | 44 pages

[View the Final Project Report — PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Final_Project_Report.pdf)

![Final Project Report, cover page](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/images/final_report_cover.jpg)

## Summary

The report summarises the CENG 407 semester. It brings together the literature review, SRS V2.1, Dataset Description & Preprocessing V2.1, the Project Work Plan and the Methodology, and adds the results obtained so far:

- A parametric Eclipse SUMO/TraCI model of Eskişehir Road in both directions (38 segments, about 18.85 km).
- **D1:** rule-based VSL prototype compared with no control in an incident scenario.
- **D3:** 94 fixed-limit runs of seven normal-traffic scenarios and a driver-aggressiveness sweep.
- **v2:** a second-generation simulator with an 11-class vehicle mix, rubbernecking and late merging, and 210 accident runs (scenarios 2.1–2.6).
- The project website and the offline recorded-results dashboard with vehicle-by-vehicle replay.

GNN forecasting, MARL control, the SRS V2.1 safety filter and live dashboard integration are specified but not yet trained or implemented; they are the main work of CENG 408. All results come from simulation and are not field measurements.

## Contents

| Chapter | Topic |
|---|---|
| 1 | Introduction: problem statement, research gap, objectives O1–O6, scope |
| 2 | Literature review |
| 3 | Requirements summary (SRS V2.1) |
| 4 | Study corridor and simulation environment |
| 5 | Dataset description and preprocessing (D1, D2, D3, v2) |
| 6 | Methodology: closed-loop architecture, GNN forecasting, CTDE MARL, baselines, safety filter, experimental protocol |
| 7 | Results obtained in CENG 407 |
| 8 | Project website and simulation dashboard |
| 9 | Work plan, milestones, GitHub workflow, individual contributions, risks |
| 10 | Realistic constraints and UN Sustainable Development Goals |
| 11 | Discussion and limitations |
| 12 | Conclusion and CENG 408 plan |
| Appendix A | Mandatory Project Report Supplement Form |

## Key Results

### D1 — Rule-based VSL vs. no control (incident scenario)

| Change vs. no control | Range over five chaos ratios |
|---|---|
| Speed standard deviation | −20.4% to −24.3% |
| Stops per vehicle | −18.0% to −30.9% |
| Fuel per vehicle | −5.0% to −5.7% |
| Travel time | −0.9% to +2.2% |
| Risky approaches (TTC < 1.5 s) | −15.4% to +13.1% (increase in mixed traffic) |

The controller smooths the approach to the incident but releases limits late, oscillates between 70 and 82 km/h on some segments and increases risky approaches in mixed traffic. These weaknesses shape the reward design of the planned MARL controller.

### D3 — Uncontrolled reference (mean of 10 seeds)

| Scenario | Mean trip speed (km/h) | Time loss (s/veh) | Congestion events | Backward waves |
|---|---:|---:|---:|---:|
| 1.1 Calm drivers, low demand | 78.0 | 17.5 | 0.0 | 0.0 |
| 1.2 Aggressive drivers, low demand | 92.4 | 12.3 | 0.0 | 0.0 |
| 1.3 Normal traffic, calm drivers | 76.0 | 29.2 | 0.0 | 0.0 |
| 1.4 Normal traffic, mixed drivers | 80.0 | 32.8 | 0.0 | 0.0 |
| 1.5 Heavy traffic, calm drivers | 69.1 | 73.9 | 1.6 | 0.0 |
| 1.6 Heavy traffic, aggressive drivers | 84.9 | 43.4 | 0.1 | 0.0 |
| 1.7 Sudden braking and traffic waves | 77.0 | 49.2 | 22.4 | 5.3 |

Scenario 1.7 is the main uncontrolled reference for wave-damping experiments. In the chaos sweep, a higher share of aggressive drivers reduces wave counts but sharply increases emergency braking and near misses.

![Time–space diagram of scenario 1.7](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/images/final_report_1_7_timespace.jpg)

![Effect of the chaos ratio](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/images/final_report_chaos_sweep.jpg)

### v2 — Accident scenarios (Category 2, 21 scenarios × 10 seeds)

A crash blocks one or two eastbound lanes 5.25 km after Ümitköy; every crash run is compared with the same seed without a crash.

| Scenario | Max queue (km) | Extra delay, crash side (veh·h) |
|---|---|---|
| 2.1 One lane, light traffic | 0.01–0.09 | 2–9 |
| 2.2 One lane, medium demand | 3.85–4.62 | 411–717 |
| 2.3 One lane, aggressive drivers | 0.15–0.35 | 16–36 |
| 2.4 One lane, heavy mixed traffic | 7.14–7.57 | 1,250–1,603 |
| 2.5 Two lanes, 45 min | 10.88–10.99 | 1,956–2,060 |
| 2.6 Staged clearance | 6.85–6.87 | 1,198–1,350 |

- Traffic volume decides the cost of a crash; in heavy traffic the queue disappears 41–45 minutes after clearance, after a two-lane crash not before the end of the run.
- The middle lane is the worst lane to lose in dense traffic.
- Rubbernecking builds a 3.5–4.2 km queue on the opposite carriageway in heavy traffic.

![Queue length behind the crash over time](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/images/final_report_category2_queue.jpg)

**Update after the report (December 26, 2026):** the v2 simulator is now in the repository and Categories 3–5 have been simulated as well. See [Simulation Results](Simulation-Results).

### Dashboard

![Simulation Replay in the dashboard](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/images/final_report_dashboard_replay.jpg)

## CENG 408 Plan

1. Raw-archive audit, leakage-safe ML pipeline and frozen splits (February 2027).
2. Category 1 rerun with the v2 vehicle mix; Categories 3–10 of the scenario catalogue.
3. Forecasting models (Persistence, Damped Trend, LSTM/GRU, STGCN, DCRNN, Graph WaveNet) and online shock-wave detector.
4. SRS V2.1 safety filter, baseline controllers and CTDE MARL controller.
5. Live dashboard over REST and WebSocket.
6. Staged 372-run matched benchmark, 78-case verification, final report, poster, video and jury demo.

---

[Download the CENG 407 Final Project Report (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Final_Project_Report.pdf)
