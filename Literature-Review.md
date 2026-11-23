
# Literature Review

**AI-Based Dynamic Traffic Flow and Speed Management System**  
**Çankaya University — Department of Computer Engineering**  
**CENG 407 | Academic Year 2026–2027**

**Authors:** Enes Kaan Çağlar, Ömer Alpşahin, Gökhan Güler, Ege Yüce, Şükrü Yavuz Yardımcı, Bora Kavuncu

> **Official document:** [View or download the Literature Review (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Literature_Review.pdf)
>
> This Wiki page presents the project's literature review in a web-readable format. The PDF is the original academic document. Figures and tabular content below are adapted for Markdown display.

---

## Contents

1. [Introduction](#1-introduction)
2. [Traffic Flow Fundamentals](#2-traffic-flow-fundamentals-shock-waves-and-stop-and-go-traffic)
3. [Variable Speed Limits and Speed Harmonization](#3-variable-speed-limits-and-speed-harmonization)
4. [Short-Term Traffic Forecasting](#4-short-term-traffic-forecasting)
5. [Proposed System Architecture](#5-proposed-system-architecture)
6. [Candidate Models and Methods](#6-candidate-models-and-methods)
7. [Datasets and Simulation Tools](#7-datasets-and-simulation-tools)
8. [Deployment Challenges and Solutions](#8-deployment-challenges-and-solutions)
9. [Top Papers](#9-top-papers-in-speed-harmonization-and-traffic-forecasting)
10. [Similar Systems](#10-similar-systems)
11. [Conclusion](#11-conclusion)
12. [References](#references)

---

## Abstract

Peak-hour congestion on signal-free arterial roads is driven not only by high demand but also by unstable driving behaviour: repeated acceleration and braking amplifies small disturbances into backward-propagating stop-and-go waves that reduce effective capacity, increase travel time and raise fuel consumption.

This literature review surveys the research our project builds on. We first summarise the traffic flow theory that explains shock waves and phantom jams. We then review Variable Speed Limit (VSL) and speed harmonization strategies, from rule-based and feedback controllers to model predictive control and multi-agent reinforcement learning, together with their field test results.

Next, we review short-term traffic forecasting, from classical time-series models to spatio-temporal graph neural networks. We also cover vehicle-based approaches such as Lagrangian control and jam-absorption driving, studies and open data from Turkey, and the datasets and simulators used in the field.

Finally, we compare similar deployed systems and identify the research gap that our project addresses: coupling a learned short-term congestion forecast with proactive, segment-level speed recommendations.

---

## 1. Introduction

Traffic congestion is commonly explained by the number of vehicles exceeding road capacity. Empirical and experimental research shows a second, equally important mechanism: when vehicle density passes a critical value, traffic flow becomes unstable, and small speed fluctuations grow into stop-and-go waves that travel upstream against the direction of traffic [1].

Once flow breaks down, the discharge rate from the queue is lower than the capacity before the breakdown, so the road effectively loses throughput exactly when it is needed most.

Variable Speed Limits (VSL), also called speed harmonization, aim to prevent or dissolve these waves by temporarily lowering and equalising speeds upstream of a disturbance.

VSL systems have been operated in Europe for decades and have produced clear safety benefits, while their effect on traffic efficiency remains debated [2, 3].

At the same time, advances in deep learning have made accurate short-term traffic forecasting possible [4, 5], and reinforcement learning has emerged as a data-driven alternative for designing VSL controllers [6, 7].

Our project, the **AI-Based Dynamic Traffic Flow and Speed Management System**, combines these two directions.

It divides a signal-free arterial road into segments, predicts short-term congestion risk from speed, density, flow and occupancy data, and converts these predictions into safe and practical speed recommendations for each segment.

This review is organised as follows:

- Section 2 covers traffic flow fundamentals.
- Section 3 reviews VSL control.
- Section 4 reviews short-term forecasting.
- Section 5 presents the proposed architecture.
- The remaining sections cover models, datasets, deployment challenges, key papers, similar systems and our conclusions.

---

## 2. Traffic Flow Fundamentals: Shock Waves and Stop-and-Go Traffic

### 2.1 Macroscopic Models

The classical Lighthill–Whitham–Richards (LWR) model treats traffic as a compressible fluid described by flow **q**, density **k** and speed **v**, with:

**q = k × v**

When two traffic states meet, a shock wave forms whose speed is:

$$
v_{sw} = \frac{q_b - q_a}{k_b - k_a}
$$

Where **b** and **a** denote the states before and after the change.

A negative value means that the wave travels upstream, which is the typical behaviour of a congestion front.

Discretised versions of this theory, such as the Cell Transmission Model and METANET, are the prediction models most often used inside VSL controllers [10].

### 2.2 Microscopic Models

Car-following models describe each vehicle's acceleration as a function of its speed, gap and the speed of the leading vehicle.

The Intelligent Driver Model (IDM) [11] is widely used in simulators such as SUMO and is able to reproduce the formation of stop-and-go waves.

Microscopic models are essential for our project, because the evaluation of speed recommendations requires simulating how individual drivers respond to them.

### 2.3 Phantom Jams and Capacity Drop

Sugiyama et al. placed 22 vehicles on a circular track and asked drivers to travel at a constant speed [1].

Although the road had no bottleneck, a jam cluster formed and propagated backwards, showing that a bottleneck is only a trigger and not the essential origin of a jam.

This result motivates our project directly: if jams emerge from unstable flow, then detecting instability early and harmonising speeds can delay or prevent breakdown.

For this reason, we choose speed variance and stop-and-go frequency, not only average speed, as success metrics.

---

## 3. Variable Speed Limits and Speed Harmonization

VSL systems display dynamic speed limits on variable message signs.

Two main functions are identified in the literature:

1. **Speed Homogenisation:** Reduces speed differences between vehicles and lanes.
2. **Prevention of Traffic Breakdown:** Keeps the density at a bottleneck below its critical value [2].

A third concept, **Mainstream Traffic Flow Control (MTFC)**, uses VSL upstream of a bottleneck as a mainline metering device to regulate the arriving flow [12].

### 3.1 Evidence on Effectiveness

Lu and Shladover reviewed simulation studies, field tests and combinations of VSL with ramp metering [2].

European practices generally reported benefits for both safety and flow, with safety being more significant, while United States practices showed clear safety improvements but controversial effects on traffic flow.

Papageorgiou et al. analysed real data from a European motorway and found no clear evidence of improved efficiency in operational VSL systems.

However, VSL changed the flow–occupancy relationship, shifting the critical occupancy to higher values [3].

These findings suggest that our project should treat flow stability and safety as primary goals and throughput as a quantity to be maintained.

### 3.2 Rule-Based and Feedback Controllers

The SPECIALIST algorithm uses shock wave theory to decide where and how long to lower the speed limit in order to resolve a moving jam [13].

It was tested from September 2009 to February 2010 on a 14 km stretch of the Dutch A12 freeway [14].

When activated for shock waves, it resolved them in nearly 80% of cases.

About half of the activations, however, occurred for other jam types, where effectiveness dropped to 40–50%.

This shows that reliable detection of the jam type is as important as the control law itself.

Carlson et al. compared optimal control and local feedback control for MTFC and found the feedback scheme suitable for immediate practical application, with low sensitivity to its parameters [12].

### 3.3 Model Predictive Control

Hegyi et al. formulated the coordination of VSL and ramp metering as a model predictive control (MPC) problem over a METANET model [10].

MPC optimises a cost such as total time spent over a rolling horizon and can include constraints on how fast speed limits may change.

It is a natural choice for an optimization-based control layer, but its performance depends on the accuracy of the underlying traffic model.

### 3.4 Reinforcement Learning Approaches

Reinforcement learning (RL) learns a control policy by interacting with a simulated environment.

Li et al. applied Q-learning to VSL at freeway recurrent bottlenecks [15].

Wu, Tan and Ran proposed a deep actor-critic controller for differential VSL, where different limits are set per lane, and compared reward signals based on:

- Total travel time
- Bottleneck speed
- Emergency braking
- Emissions

Han et al. designed an RL-based VSL controller that targets freeway jam waves specifically [16].

Multi-agent RL (MARL) treats each controlled segment as an agent.

Kušić et al. used distributed W-learning with four agents in SUMO, allowing agents to adjust the position and length of VSL zones as well as the limits [7].

In 2024, MARL-based VSL controllers were deployed in the field on Interstate 24 in the United States [17].

Since every road segment in our system can be modelled as an agent, a centralized-training, decentralized-execution (CTDE) MARL design is a promising extension of the rule-based baseline.

---

## 4. Short-Term Traffic Forecasting

Short-term traffic forecasting predicts speed, flow or travel time a few minutes to an hour ahead.

Vlahogianni et al. reviewed the field and listed ten open challenges, including responsiveness to non-recurrent events and the integration of forecasts with control [4].

Early work used ARIMA and other statistical time-series models; later work introduced recurrent neural networks such as LSTM.

Because a road network is naturally a graph, graph neural networks (GNNs) have become the leading approach since 2018.

Jiang and Luo surveyed more than 200 GNN-based traffic forecasting papers [5].

Representative models include:

- **DCRNN:** Combines diffusion convolution with a recurrent encoder–decoder [18].
- **STGCN:** Uses graph convolutions with gated temporal convolutions [19].
- **Graph WaveNet:** Learns an adaptive adjacency matrix [20].

The DL-Traff benchmark provides open implementations of these models on standard datasets [21].

Our proposal frames congestion prediction partly as a classification problem, evaluated with F1, while most of the literature performs regression on speed or flow, evaluated with MAE, RMSE and MAPE.

We will therefore predict segment speeds and derive a congestion-risk label by thresholding, so that results can be reported with both groups of metrics.

---

## 5. Proposed System Architecture

Figure 1 in the PDF presents the proposed processing pipeline.

Raw traffic data is cleaned and transformed into features such as:

- Mean speed
- Density
- Traffic flow
- Lane occupancy
- Recent traffic changes

A forecasting model then estimates the future state of each road segment.

A control layer converts the estimates into safe speed recommendations, considering maximum changes between adjacent segments and consecutive control steps.

The output can be displayed on a dashboard.

### Proposed Processing Pipeline

**Traffic Data → Pre-processing & Features → AI Traffic Prediction → Speed Optimization → Dynamic Speed Recommendation**

*Figure 1: Pipeline of the proposed dynamic speed management system. Text adaptation of the diagram in the original PDF.*

---

## 6. Candidate Models and Methods

Based on the literature above, we plan to benchmark the following methods.

### 6.1 Statistical Baselines

Historical average and ARIMA/SARIMA, which remain strong for short horizons and are required for a fair comparison.

### 6.2 Gradient Boosting

XGBoost and LightGBM are fast tabular models trained on lagged features and are useful when data is limited.

### 6.3 Recurrent Neural Networks

LSTM and GRU models capture temporal patterns for individual road segments.

### 6.4 Spatio-Temporal Graph Neural Networks

STGCN, DCRNN and Graph WaveNet capture the influence of upstream and downstream segments.

### 6.5 Rule-Based Variable Speed Limits

SPECIALIST-style control uses shock-wave-based rules as a control baseline.

### 6.6 Feedback Mainstream Traffic Flow Control

Occupancy-based feedback control provides a simple and robust approach.

### 6.7 MPC or MARL Controller

Optimization-based or learning-based controllers use forecasts proactively to generate speed recommendations.

---

## 7. Datasets and Simulation Tools

Forecasting models are commonly benchmarked using real-world measurements.

Controllers need a calibrated simulation environment because they cannot be experimentally deployed on public roads as part of this project.

The literature review identifies the following relevant resources:

| Resource | Type | Potential Use |
|---|---|---|
| METR-LA, PEMS-BAY | Loop detector speeds at five-minute intervals | Standard forecasting benchmarks [5] |
| PeMSD4, PeMSD8 | Loop detector flows | Flow forecasting benchmarks |
| highD [22] | Drone-based vehicle trajectories (110,000 vehicles) | Car-following behavior calibration |
| IBB Traffic Graph Data [23] | 2,451 Istanbul sensors; hourly records over four years | Turkey-specific forecasting benchmark |
| IBB Open Data [24] | Hourly speed and vehicle counts by geohash | Exploring local traffic patterns |
| Industrial partner data (if available) | Anonymized telemetry | Potential local data source if sufficiently fine-grained |
| SUMO + TraCI | Microscopic simulator and Python interface | Testing controllers and reinforcement learning |

**Table 1:** Datasets and simulation tools identified in the literature review.

---

## 8. Deployment Challenges and Solutions

### 8.1 Driver Compliance

**Challenge:** Speed recommendations are only effective when drivers follow them.

The review cites an Istanbul D-100 study on the importance of compliance [25].

**Proposed Solution:** Simulate varying driver compliance levels, such as 50%, 75% and 100%.

### 8.2 Data Resolution and Quality

**Challenge:** Stop-and-go waves can develop over minutes, while some public datasets are available only at hourly resolution.

**Proposed Solution:** Use finer-resolution data when available, with missing-value imputation and outlier filtering.

### 8.3 Correct Detection of Congestion Type

**Challenge:** The SPECIALIST field test suggests that applying a controller to the wrong traffic jam type reduces its effectiveness [14].

**Proposed Solution:** Distinguish moving shock waves from stationary bottleneck queues.

### 8.4 Safety of Recommendations

**Challenge:** Large differences in adjacent or consecutive speed recommendations may introduce additional traffic disturbances or safety risks.

**Proposed Solution:** Apply maximum temporal and spatial speed changes, along with discrete speed increments such as 10 km/h.

### 8.5 Simulation-to-Reality Gap

**Challenge:** Learned behavior in a simulation environment may not transfer directly to real traffic conditions.

**Proposed Solution:** Use simulation calibration, a rule-based fallback and lessons from published field deployments [17].

---

## 9. Top Papers in Speed Harmonization and Traffic Forecasting

The literature review discusses eight particularly relevant publications.

### 9.1 Traffic Jams Without Bottlenecks

**Authors:** Yuki Sugiyama, Minoru Fukui, Macoto Kikuchi, et al.

**Reference:** [1]

A 22-vehicle circular-track experiment demonstrates that congestion waves can arise without an external bottleneck.

### 9.2 Review of Variable Speed Limits and Advisories

**Authors:** Xiao-Yun Lu and Steven E. Shladover

**Reference:** [2]

A synthesis of VSL algorithms, simulations and field deployments across Europe and the United States.

### 9.3 Dynamic Speed Limit Control to Resolve Shock Waves

**Authors:** Andreas Hegyi and Serge P. Hoogendoorn

**Reference:** [14]

Field testing of the SPECIALIST approach on the Dutch A12 motorway.

### 9.4 Differential Variable Speed Limits Control

**Authors:** Yuankai Wu, Huachun Tan and Bin Ran

**Reference:** [6]

A deep actor-critic approach to setting lane-specific variable speed limits in simulations.

### 9.5 Spatial-Temporal Traffic Flow Control

**Authors:** Krešimir Kušić, Edouard Ivanjko, Filip Vrbanić, Martin Gregurić and Ivana Dusparic

**Reference:** [7]

Distributed multi-agent learning for variable-length and variable-position VSL zones in SUMO.

### 9.6 Short-Term Traffic Forecasting

**Authors:** Eleni I. Vlahogianni, Matthew G. Karlaftis and John C. Golias

**Reference:** [4]

A review of forecasting research and future methodological challenges.

### 9.7 Graph Neural Network for Traffic Forecasting

**Authors:** Weiwei Jiang and Jiayun Luo

**Reference:** [5]

A broad survey of graph neural network forecasting methods and datasets.

### 9.8 A Review of Stop-and-Go Traffic Wave Suppression Strategies

**Authors:** Zhengbing He, Jorge Laval, Yu Han, Andreas Hegyi, Ryosuke Nishi and Cathy Wu

**Reference:** [27]

A comparison of variable speed limits with jam-absorption driving.

---

## 10. Similar Systems

### 10.1 Dutch A12 Dynamic Speed Limits

Field trials examined responsive speed limits during congestion and rainfall, reporting throughput and safety benefits [28].

### 10.2 United Kingdom M25 Variable Speed Control

An early deployment adjusting displayed speed limits based on traffic demand [29].

### 10.3 CIRCLES Project — I-24 Nashville

A November 2022 field experiment involving 100 specially equipped vehicles highlighted the possibility of smoothing stop-and-go waves even with a small fraction of controlled vehicles [30, 31].

### 10.4 Multi-Agent Reinforcement Learning VSL on I-24

A reported field deployment of MARL-based speed management [17].

### 10.5 Istanbul D-100 Studies

Simulation studies on a 5.2 km corridor compared different variable speed control strategies using Istanbul traffic data [25, 26].

---

## 11. Conclusion

The literature shows that stop-and-go waves arise from unstable flow at high density, that VSL is an established way to suppress them, and that the safety benefits of VSL are clearer than its throughput benefits.

Rule-based and feedback controllers such as SPECIALIST and MTFC are proven in the field and serve as strong baselines.

Reinforcement learning, and especially multi-agent RL, has recently moved from simulation to field deployment.

In parallel, spatio-temporal graph neural networks have become the state of the art for short-term traffic forecasting.

These two research lines are, however, usually studied separately: forecasting papers rarely close the loop with control, and most VSL controllers react to the current state rather than to a learned forecast.

In addition, the literature focuses mainly on freeways, while signal-free urban arterials and Turkish traffic conditions are covered by only a few studies.

Our project addresses this gap by combining a learned short-term congestion forecast with proactive, segment-level speed recommendations, evaluated in a calibrated simulation against established baselines, with an architecture that can later integrate connected-vehicle and V2X data.

---

## References

[1] Y. Sugiyama, M. Fukui, M. Kikuchi, K. Hasebe, A. Nakayama, K. Nishinari, S. Tadaki, and S. Yukawa, "Traffic jams without bottlenecks—experimental evidence for the physical mechanism of the formation of a jam," New Journal of Physics, vol. 10, 033001, 2008.

[2] X.-Y. Lu and S. E. Shladover, "Review of variable speed limits and advisories: Theory, algorithms, and practice," Transportation Research Record, vol. 2423, no. 1, pp. 15–23, 2014.

[3] M. Papageorgiou, E. Kosmatopoulos, and I. Papamichail, "Effects of variable speed limits on motorway traffic flow," Transportation Research Record, no. 2047, pp. 37–48, 2008.

[4] E. I. Vlahogianni, M. G. Karlaftis, and J. C. Golias, "Short-term traffic forecasting: Where we are and where we're going," Transportation Research Part C, vol. 43, pp. 3–19, 2014.

[5] W. Jiang and J. Luo, "Graph neural network for traffic forecasting: A survey," arXiv:2101.11174, 2021 (rev. 2022).

[6] Y. Wu, H. Tan, and B. Ran, "Differential variable speed limits control for freeway recurrent bottlenecks via deep actor-critic algorithm," Transportation Research Part C, 102649, 2020.

[7] K. Kušić, E. Ivanjko, F. Vrbanić, M. Gregurić, and I. Dusparic, "Spatial-temporal traffic flow control on motorways using distributed multi-agent reinforcement learning," Mathematics, vol. 9, no. 23, 3081, 2021.

[8] M. J. Lighthill and G. B. Whitham, "On kinematic waves II. A theory of traffic flow on long crowded roads," Proc. Royal Society A, vol. 229, pp. 317–345, 1955.

[9] P. I. Richards, "Shock waves on the highway," Operations Research, vol. 4, no. 1, pp. 42–51, 1956.

[10] A. Hegyi, B. De Schutter, and H. Hellendoorn, "Model predictive control for optimal coordination of ramp metering and variable speed limits," Transportation Research Part C, vol. 13, no. 3, pp. 185–209, 2005.

[11] M. Treiber, A. Hennecke, and D. Helbing, "Congested traffic states in empirical observations and microscopic simulations," Physical Review E, vol. 62, pp. 1805–1824, 2000.

[12] R. C. Carlson, I. Papamichail, and M. Papageorgiou, "Mainstream traffic flow control on freeways using variable speed limits," Transportes, vol. 21, no. 3, pp. 56–65, 2013.

[13] A. Hegyi, S. P. Hoogendoorn, M. Schreuder, H. Stoelhorst, and F. Viti, "SPECIALIST: A dynamic speed limit control algorithm based on shock wave theory," in Proc. 11th IEEE ITSC, Beijing, 2008, pp. 827–832.

[14] A. Hegyi and S. P. Hoogendoorn, "Dynamic speed limit control to resolve shock waves on freeways—Field test results of the SPECIALIST algorithm," in Proc. 13th IEEE ITSC, Madeira, 2010, pp. 519–524.

[15] Z. Li, P. Liu, C. Xu, H. Duan, and W. Wang, "Reinforcement learning-based variable speed limit control strategy to reduce traffic congestion at freeway recurrent bottlenecks," IEEE Trans. Intelligent Transportation Systems, vol. 18, no. 11, pp. 3204–3217, 2017.

[16] Y. Han, A. Hegyi, L. Zhang, Z. He, E. Chung, and P. Liu, "A new reinforcement learning-based variable speed limit control approach to improve traffic efficiency against freeway jam waves," Transportation Research Part C, vol. 144, 103900, 2022.

[17] Y. Zhang, Z. Zhang, M. Quiñones-Grueiro, W. Barbour, C. Weston, G. Biswas, and D. Work, "Field deployment of multi-agent reinforcement learning based variable speed limit controllers," in Proc. 27th IEEE ITSC, 2024, pp. 776–783.

[18] Y. Li, R. Yu, C. Shahabi, and Y. Liu, "Diffusion convolutional recurrent neural network: Data-driven traffic forecasting," in Proc. ICLR, 2018.

[19] B. Yu, H. Yin, and J. Zhu, "Spatio-temporal graph convolutional networks: A deep learning framework for traffic forecasting," in Proc. IJCAI, 2018.

[20] Z. Wu, S. Pan, G. Long, J. Jiang, and C. Zhang, "Graph WaveNet for deep spatial-temporal graph modeling," in Proc. IJCAI, 2019.

[21] R. Jiang et al., "DL-Traff: Survey and benchmark of deep learning models for urban traffic prediction," in Proc. CIKM, 2021.

[22] R. Krajewski, J. Bock, L. Kloeker, and L. Eckstein, "The highD dataset: A drone dataset of naturalistic vehicle trajectories on German highways for validation of highly automated driving systems," in Proc. 21st IEEE ITSC, 2018.

[23] E. Oluğ, K. Kaya, R. Tugay, and Ş. Gündüz Öğüdücü, "IBB traffic graph data: Benchmarking and road traffic prediction model," in Proc. IEEE CAMAD, Athens, 2024.

[24] Istanbul Metropolitan Municipality, "Hourly traffic density data set," İBB Open Data Portal. [Online]. Available: https://data.ibb.gov.tr/en/dataset/hourly-traffic-density-data-set

[25] M. Sadat and H. B. Çelikoğlu, "Simulation-based variable speed limit systems modelling: An overview and a case study on Istanbul freeways," Transportation Research Procedia, vol. 22, pp. 607–614, 2017.

[26] M. Sadat, I. M. Abuamer, M. A. Silgu, and H. B. Çelikoğlu, "A comparative performance analysis of variable speed limit systems control methods using microsimulation: A case study on D100 freeway, Istanbul," in EUROCAST 2017, LNCS vol. 10672, Springer, 2018, pp. 462–469.

[27] Z. He, J. Laval, Y. Han, A. Hegyi, R. Nishi, and C. Wu, "A review of stop-and-go traffic wave suppression strategies: Variable speed limit vs. jam-absorption driving," arXiv:2504.11372, 2025.

[28] E. Jonkers, I. R. Wilmink, H. Stoelhorst, M. Schreuder, and S. Polderdijk, "Results of field trials with dynamic speed limits in the Netherlands: Improving throughput and safety on the A12 freeway," in Proc. 14th IEEE ITSC, 2011.

[29] G. Rose, "Variable speed control on freeways: A review of recent European experiences," ITS Australia, 1997.

[30] CIRCLES Consortium, "CIRCLES: Congestion Impacts Reduction via CAV-in-the-loop Lagrangian Energy Smoothing," Vanderbilt University. [Online]. Available: https://csl.isis.vanderbilt.edu/projects/circles/

[31] A. Hayat et al., "Traffic smoothing using explicit local controllers: Experimental evidence for dissipating stop-and-go waves with a single automated vehicle in dense traffic," IEEE Control Systems, vol. 45, no. 1, pp. 95–110, 2025.

---

[Back to Wiki Home](Home) | [Original Literature Review PDF](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Literature_Review.pdf)
