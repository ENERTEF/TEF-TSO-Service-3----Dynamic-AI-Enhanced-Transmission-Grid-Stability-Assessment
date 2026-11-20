# Dynamic AI-Enhanced Transmission Grid Stability Assessment

**Service:** Dynamic AI-Enhanced Transmission Grid Stability Assessment  
**Author:** IJS, COMS  
**Version:** v1.2  
**Last Updated:** 2026-11-20  

---

# 1. Business Context & Definitions

The Dynamic AI-Enhanced Transmission Grid Stability service is designed for transmission system operators (TSO), distribution system operators (DSO), grid operators, and research & development entities building analytical or operational capabilities on top of grid data.

Modern power systems operate under continuously changing operating conditions, where disturbances, topology changes, and equipment limitations may lead to dynamic instability or fault propagation. Early identification of potentially dangerous grid states is critical for maintaining system security, operational reliability, and resilience.

The objective of the service is to estimate threats associated with the current grid state and provide data-driven situational awareness by identifying historically similar grid conditions and summarizing their observed outcomes. The system does not perform forward simulation; instead, it relies on similarity search across previously observed or simulated grid states.

The service is intended for operational and analytical usage where deterministic, traceable, and reproducible behavior is required.

---

## Key Terms (Power System Domain)

- **Energy Grid:** Electrical network composed of power buses, transmission lines, generators, and loads operating under physical constraints.  
- **Energy Grid State:** A snapshot of the grid describing topology and physical quantities (voltages, currents, angles, power injections, statuses, loads).  
- **Generators / Power Lines / Power Buses:** Physical components forming the grid model whose operational states influence system stability.  
- **Transient Stability:** Ability of synchronous machines in a power system to remain in synchronism after a disturbance.  
- **CCT (Critical Clearing Time):** Transient rotor-angle stability metric defined as the maximum duration a fault can persist before causing loss of synchronism.  
- **RoCoF (Rate of Change of Frequency):** Time derivative of system frequency.  
- **Frequency Drift:** Deviation of system frequency from nominal values over time.  

## Key Terms (AI / ML Domain)

- **Features:** Numerical and/or categorical representation of grid state variables.  
- **Embeddings:** Numeric-only representation of curated grid state variables.  
- **Similarity Search:** Procedure for identifying historically comparable grid states.  
- **Distance Metric:** Numerical comparison measure between states.  
- **Distance-Derived Score:** Quantitative similarity/reliability indicator.  
- **Likelihood Score:** Ratio of stable vs unstable retrieved states.  
- **Deterministic Behaviour:** Identical outputs for identical inputs and configuration.  

---

# 2. Problem Statement

The service provides a production-grade analytical capability that evaluates the current grid snapshot and retrieves historically similar grid states to support fault detection, classification, and stability assessment.

Unlike simulation-based tools, the system:

- Operates on pre-fault state snapshots, not time series  
- Does not extrapolate or predict unseen dynamics  
- Performs data-driven similarity retrieval (e.g., k-Nearest Neighbors)  

The output consists of what-if scenario insights derived from similar states, including disturbance outcomes and stability-related metrics such as CCT.

The service prioritizes:

- Determinism and reproducibility  
- Stable behavior across repeated requests  
- Low-latency response suitable for operational workflows  

Time horizons are not defined in conventional forecasting terms, as computation is based on instantaneous grid state representations.

---

# 3. Data Description

## 3.1 Data Sources

The service may ingest grid state representations originating from:

- SCADA systems (primary operational telemetry)  
- PMU streams (optional high-resolution phasor measurements)  
- Historical databases, including:  
  - Offline simulations  
  - Curated real-world disturbance records  
  - Validated stability studies  

The historical repository forms the authoritative reference space for similarity search.

---

## 3.2 Logical Entities

Grid states encode physical and operational properties of:

- Power buses (voltages, angles)  
- Generators (active/reactive power, status)  
- Loads (power consumption)  
- Transmission lines (operational status)  
- Short-circuit contributions and derived metrics  

---

## 3.3 Feature Representation

Input vectors consist of structured features describing topology, electrical quantities, and component statuses.

Representative feature groups include:

- Bus voltages and phase angles  
- Generator active/reactive power  
- Load injections  
- Component operational flags  
- Short-circuit indicators  
- Fault descriptors (in historical records)  

Target / outcome descriptors include:

- Critical Clearing Time (CCT)  
- Fault type and location  
- Critical generator identification  

The service assumes consistent feature ordering and physical interpretation across datasets.

---

## 3.4 Known Data Limitations

Operational behavior may be influenced by:

- Grid states not represented in historical space  
- States with large feature-space distance  
- Imperfections in simulation datasets  
- Measurement noise or incomplete telemetry  

The service does not guarantee meaningful neighbor retrieval for previously unobserved operating regimes.

---

## 3.5 Data Dictionary

| Name | Type | Unit | Description |
|---|---|---|---|
| ID | numeric | / | Row identifier |
| U_Bus <int> | numeric | V/V | Relative voltage to the reference bus |
| Phi_Bus <int> | numeric | °/° | Electrical angle relative to reference bus |
| P_G | numeric | MW | Generator active power |
| Q_G | numeric | MVar | Generator reactive power |
| P_Load | numeric | MW | Load active power |
| Q_Load | numeric | MVAr | Load reactive power |
| Oserve_Line <int>-<int> | bool | / | Transmission line status (0 operating, 1 not operating) |
| oserv_G <int> | bool | / | Generator status (0 operating, 1 not operating) |
| Sk_Bus_<int> | numeric | MVA | Short-circuit contribution |
| CCT | numeric | s | Critical clearing time |
| Type | category | / | Fault type |
| Crit_Gen | label | / | Generator losing synchronism |
| Location | label | / | Fault location |
| Terminal | label | / | Bus near disturbance |
| State | integer | / | Grid state identifier |
| Experiment | integer | / | Experiment identifier |

---

# 4. Analytics, Scope & Update Frequency

## Computation Trigger

Grid state evaluation is triggered periodically or via system-level scheduling mechanisms.

## Analytical Scope

For each evaluated grid snapshot, the service:

1. Constructs feature-space representation  
2. Performs similarity search  
3. Retrieves nearest neighbors  
4. Computes similarity and likelihood indicators  
5. Produces summarized outcomes and visual artefacts  

## Output

- Ranked neighboring grid states  
- Stability and disturbance outcomes  
- Generator-level visualizations  
- Traceability metadata  

## Latency Characteristics

Response times are significantly lower than physics-based simulation workflows and near-instantaneous under normal conditions.

---

# 5. Evaluation Protocols & Metrics

The service is evaluated as an operational analytical system, focusing on deterministic behavior, retrieval consistency, and metric stability.

---

## 5.1 Power System Metrics

- **CCT Consistency:** Agreement between retrieved outcomes and expected stability  
- **ROCOF Sensitivity:** Representation of frequency disturbance indicators  

---

## 5.2 ML / Statistical Metrics

- Similarity Score  
- Stability Likelihood Score  
- Median Absolute Error (MedAE)  
- Median Absolute Deviation (MAD)  

Metric selection depends on dataset composition and validation procedures.

---

## 5.3 Determinism Requirements

For identical inputs:

- Retrieved neighbors must remain identical  
- Similarity scores must remain stable  
- Output ordering must remain consistent  
- No randomness allowed in operational mode  

---

# 6. Deliverables & Submissions

## 6.1 Reporting & Operational Visibility

System outputs are exposed via dashboards providing:

- Retrieval diagnostics  
- Stability indicators  
- Operational statistics  
- Model and repository metadata  

---

## 6.2 Deployment Model

The service is deployed using containerized artefacts ensuring reproducibility.

Characteristics:

- No dependency on external analytical services  
- Self-contained environment  
- Version-controlled configuration  

---

## 6.3 Configuration & Versioning

The provider shall maintain:

- Explicit model and repository versions  
- Traceable configuration parameters  
- Reproducible build artefacts  

---

## 6.4 Security & Data Handling

The system operates only on authorized datasets. Data protection, access control, and integration constraints are governed by deployment-specific policies.


# 7. License

This repository is a project-specific fork of [SensorLab/AI-ASSIST](https://github.com/sensorlab/AI-ASSIST).

Unless otherwise specified, this repository follows the license terms of the upstream AI-ASSIST repository. See [LICENSE](./LICENSE) for the local copy of the license.

For the original upstream repository, see: <https://github.com/sensorlab/AI-ASSIST>

---

# 8. Contact and Acknowledgement

For project-specific inquiries, contact the maintainers of this repository.

This repository is based on work originally developed by **SensorLab**, a laboratory at the **Jožef Stefan Institute (JSI)**, as part of the AI-ASSIST project.

The original AI-ASSIST project was carried out with contributions from:

- **SensorLab**, Jožef Stefan Institute (JSI)
- **Laboratory of Electric Power Supply**, Faculty of Electrical Engineering, University of Ljubljana, which provided support with power-system data and simulations
- **ELES**, the Slovenian Transmission System Operator (TSO)

For the original upstream AI-ASSIST project, see:

- Upstream repository: <https://github.com/sensorlab/AI-ASSIST>
- [SensorLab contact page](https://sensorlab.ijs.si/about/)

---

# 9. Citation

If you use this software, please cite the original AI-ASSIST repository, <https://github.com/sensorlab/AI-ASSIST>, using the metadata in its [CITATION.cff](https://github.com/sensorlab/AI-ASSIST/blob/main/CITATION.cff).
