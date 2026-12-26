# Simulation Results — Categories 1 to 5

**983 recorded SUMO runs | 30 of 78 catalogue scenarios | Status: December 26, 2026**

| Category | Scenarios | Topic | Runs | Main result |
|---|---|---|---:|---|
| 1 | 1.1–1.7 | Main road, normal traffic (with the chaos sweep) | 94 | Hardly any congestion without a trigger; sudden braking creates backward waves |
| 2 | 2.1–2.6 | Accidents and blocked lanes | 210 | In heavy traffic a one-lane crash builds a queue of 7.1–7.6 km; the middle lane is the worst one to lose |
| 3 | 3.1–3.6 | Junctions and side roads | 205 | Heavy side-road inflow raises the mean delay from 29 to 558 s |
| 4 | 4.1–4.6 | Ramps, weaving and lane drop | 238 | A drop from three lanes to two raises the mean delay from 85 to 245 s |
| 5 | 5.1–5.5 | Demand that changes over time | 236 | The same vehicles cost far more delay when they are concentrated in time or in one direction |
| **Total** | **30** | | **983** | |

Main scenarios run with 10 random seeds. From Category 2 on they are compared with a twin: the same traffic without the effect under study. Categories 1–4 are in the `main` branch. Category 5 is in the branch [`sim/cat5-time-varying-demand`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/tree/sim/cat5-time-varying-demand) and not merged yet.

## Category 5 — Demand That Changes over Time

Mean delay per vehicle without speed control, 10 seeds:

| Scenario | Twin (s) | Scenario (s) |
|---|---:|---:|
| 5.1 Morning, traffic grows | 15 | 35 |
| 5.2 Evening, traffic falls | 15 | 68 |
| 5.3 Vehicles arrive in platoons | 34 | 39 |
| 5.4 Ten-minute interruption, then return | 57 | 67 |
| 5.5 One direction full, the other quiet | 13 | 77 |

- Category 5 uses a new road map: Ümitköy to Konya Yolu, 10.3 km per direction, seven interchanges and four lanes per direction. Its numbers are not directly comparable with Categories 1–4.
- Platoons dissolve on the way: the fluctuation of the flow falls from about 35% to 17% of the mean within 4 km.

## Rule-Based Speed Control

- Measured against the legal limit, the rule-based control saves no travel time in Categories 3–5. In Category 5 it raises the mean delay in all five scenarios.
- **Correction:** the original result papers of Categories 3 and 4 reported a lower delay with control. They used SUMO's `timeLoss`, which counts from the limit shown at that moment and hides the slowdown caused by the lowered limit.
- The effect on safety is mixed: in 4.3 moving collisions fell by 25%, at the lane drop (4.5) they rose by 34%.
- The planned MARL controller must therefore beat the road **without control**, for travel time and for safety.

## Learning Tables

One row is one minute of one road segment. The split is by seed: 1–7 training, 8 validation, 9–10 test.

| Table | Runs | Rows |
|---|---:|---:|
| Category 3 | 205 | 610,200 |
| Category 4 | 238 | 616,680 |
| Category 5 | 236 | 876,960 |
| **Total** | **679** | **2,103,840** |

The tables and raw outputs are not stored in Git. The outputs of Categories 1–4 are on Google Drive ([instructions](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/website/README.md)). The Category 5 outputs are not on Drive yet; they can be simulated again from the branch.

## Limitations

- The simulation is not calibrated with real traffic counts. Side-road volumes, exit shares and demand curves are assumptions.
- Collisions and near misses are used to compare scenarios, not to predict real accidents.
- All drivers are assumed to follow the displayed limit in the controlled runs.

## Details

- [Simulation README, Categories 2–4 (main)](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/simulation/sumo-eskisehir-road/README.md)
- [Simulation README with Category 5 (branch)](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/sim/cat5-time-varying-demand/simulation/sumo-eskisehir-road/README.md)
- [CENG 407 Project Presentation](Project-Presentation)
