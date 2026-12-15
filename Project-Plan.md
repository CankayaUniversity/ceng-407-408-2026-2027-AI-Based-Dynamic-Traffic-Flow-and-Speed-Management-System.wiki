## Project Gantt Chart

```mermaid
gantt
    title CENG 407-408 Project Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    todayMarker off

    section Management
    WP1 - Management and Requirements :wp1, 2026-10-01, 2027-06-30

    section Simulation and Data
    WP2 - SUMO Simulation :wp2, 2026-10-01, 2027-03-31
    WP3 - Dataset and Preprocessing :wp3, 2026-11-01, 2027-02-28

    section Artificial Intelligence
    WP4 - GNN Forecasting :wp4, 2026-12-01, 2027-03-31
    WP5 - MARL and Safety Filter :wp5, 2026-12-01, 2027-04-30

    section Web Development
    WP6 - Website and Dashboard :wp6, 2026-11-01, 2027-05-31

    section Evaluation
    WP7 - Testing and Validation :wp7, 2027-03-01, 2027-05-31

    section Reporting
    WP8 - CENG 407 Report and Demo :wp8a, 2026-12-01, 2026-12-28
    WP8 - CENG 408 Report and Demo :wp8b, 2027-04-01, 2027-06-30

    section Milestones
    Literature Review :milestone, m1, 2026-11-15, 0d
    SRS :milestone, m2, 2026-11-25, 0d
    Dataset Documentation :milestone, m3, 2026-11-29, 0d
    Work Plan and Methodology :milestone, m4, 2026-12-13, 0d
    Final Report 407 :milestone, m6, 2026-12-25, 0d
    Presentation 407 :milestone, m7, 2026-12-28, 0d
    Midterm Demo 408 :milestone, m10, 2027-04-15, 0d
    Final Presentation 408 :milestone, m12, 2027-06-05, 0d
```

## Work Packages and Responsibilities

| WP | Work Package | Responsibilities | Team Members | Period |
|---|---|---|---|---|
| WP1 | Project Management | Project coordination, requirements, documentation and GitHub management | Enes Kaan Çağlar, Ömer Alpşahin, Şükrü Yavuz Yardımcı | Oct 2026 – Jun 2027 |
| WP2 | Traffic Simulation | SUMO road network, driver profiles and 78-scenario catalogue | Enes Kaan Çağlar, Gökhan Güler | Oct 2026 – Mar 2027 |
| WP3 | Dataset and Preprocessing | Data generation, validation, feature engineering and dataset preparation | Gökhan Güler, Ömer Alpşahin | Nov 2026 – Feb 2027 |
| WP4 | Traffic Forecasting | GNN models, congestion prediction and shock-wave detection | Enes Kaan Çağlar, Şükrü Yavuz Yardımcı | Dec 2026 – Mar 2027 |
| WP5 | Dynamic Speed Control | MARL training, baseline controllers and safety filter | Enes Kaan Çağlar, Gökhan Güler | Dec 2026 – Apr 2027 |
| WP6 | Website and Dashboard | Web development, simulation replay, REST API and live visualization | Ege Yüce, Bora Kavuncu | Nov 2026 – May 2027 |
| WP7 | Testing and Validation | Comparative experiments, performance metrics and system verification | Ömer Alpşahin, Şükrü Yavuz Yardımcı, Gökhan Güler, Bora Kavuncu | Mar – May 2027 |
| WP8 | Reporting and Presentation | Academic reports, poster, promotional video and project demonstrations | All team members | Dec 2026 / Apr – Jun 2027 |

## Project Dependencies

```mermaid
flowchart LR
    WP2[Simulation] --> WP3[Dataset]
    WP3 --> WP4[GNN Forecasting]
    WP4 --> WP5[MARL Control]
    WP5 --> WP7[Validation]
    WP7 --> WP8[Final Delivery]
    WP3 --> WP6[Dashboard]
    WP5 --> WP6
    WP6 --> WP7
```

## Academic Documentation

The detailed academic project work plan includes
work package definitions, milestone schedules,
responsibility assignments, risk management,
sustainability objectives and evaluation criteria.

- [Project Work Plan V1.0 (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Project_Work_Plan.pdf)

> Spring 2027 milestone dates are tentative and subject
> to the official CENG 408 academic schedule.
