# Aadepu Sathish Kumar | Control Systems Engineer Portfolio

**MATLAB · Simulink · Stateflow · Flight Dynamics · Control Law Development · V&V**

This repository presents my engineering background and selected, reproducible learning demonstrations in control systems and modeling & simulation.

> **Important scope note:** Professional experience below is summarized from my resume. The MATLAB examples in this public repository are independently written, generic demonstrations; they are not source code, models, test data, or deliverables from CSIR-NAL or DRDO. No confidential or export-controlled information is included.

## Profile

Control Systems / Flight Control Systems Engineer with around eight years of experience across aerospace and defence engineering. My work includes aircraft and airship model linearization, stability and control analysis, classical flight-control law design, Stateflow-based autopilot mode logic, 6-DOF Engineer-in-the-Loop (EIL) validation, system integration, and verification documentation.

### Core technical skills

- **Tools:** MATLAB, Simulink, Stateflow, Control System Toolbox, Simulink Control Design, AutoCAD
- **Control & dynamics:** flight dynamics, linearization, longitudinal and lateral-directional stability, eigenvalue analysis, root locus, Bode methods, control-law development
- **Simulation & assurance:** 6-DOF simulation, EIL, test-case development, verification and validation, system integration, QTP/ATP documentation

## Professional experience

### Principal Project Associate — CSIR-National Aerospace Laboratories (CSIR-NAL), Bengaluru
**March 2023 – Present**

- **RTA:** Performed aircraft model linearization and stability/control analysis across the operational flight envelope; designed and implemented longitudinal and lateral-directional flight control laws using classical control techniques.
- **SARAS:** Developed Stateflow-based autopilot mode-transition logic and integrated it with the Simulink autopilot and Mode Selection Panel (MSP).
- Authored verification test cases and validated autopilot functions using a 6-DOF aircraft model in an Engineer-in-the-Loop real-time simulation environment.
- Generated and maintained verification documentation, test reports, and project artifacts.
- **HAA:** Performed airship model linearization and stability/control analysis across the operating envelope; designed longitudinal and lateral-directional control laws using classical methods including root-locus and Bode techniques.

### Contract Engineer — DRDO, Research Centre Imarat (RCI), Hyderabad
**September 2021 – February 2023; March 2017 – March 2020**

- Supported integration, verification, and validation of aerospace/defence systems and subsystems with multidisciplinary teams.
- Supported flight-test campaigns, including planning, pre-flight preparation, execution support, and post-flight technical assessment.
- Prepared Qualification Test Procedures (QTPs) and Acceptance Test Procedures (ATPs); supported qualification, functional testing, verification, and acceptance activities.
- Earlier assignment included operation and maintenance of electrical power and radar systems, and verification of electrical bills of materials.

## Selected engineering work

| Area | Work represented | Repository material |
|---|---|---|
| Aircraft model analysis | Linear state-space model, eigenvalues, modal stability checks | [01 — Linear model analysis](01_Linear_Model_Analysis/) |
| Control law fundamentals | Pitch-attitude feedback demonstration using a generic plant | [02 — Pitch control demo](02_Pitch_Control_Demo/) |
| Guidance logic | Generic waypoint/loiter heading-command example | [03 — Waypoint and loiter](03_Waypoint_Loiter_Guidance/) |
| Mode management | State-machine design concept and transition requirements | [04 — Stateflow mode management](04_Stateflow_Mode_Management/) |

These examples are educational demonstrations, not representations of any employer's actual aircraft, airship, missile, or autopilot implementation.

## Engineering workflow

```mermaid
flowchart TD
 A[Requirements and operating conditions] --> B[Nonlinear system model]
 B --> C[Trim and linearization]
 C --> D[Stability and control analysis]
 D --> E[Control-law design]
 E --> F[MATLAB / Simulink implementation]
 F --> G[Simulation and verification cases]
 G --> H[6-DOF / EIL validation]
 H --> I[Results, reports and design updates]
 I -. feedback .-> D
```

## How to run the MATLAB examples

1. Install MATLAB. Some optional plotting/control-design functionality may require Control System Toolbox.
2. Clone or download this repository.
3. Open the relevant project folder in MATLAB and run its `run_demo.m` script.
4. Review each folder's README for assumptions, inputs, outputs, and limitations.

The scripts use generic illustrative parameters. Replace them only with data you are authorized to use.

## Education

- **PG Diploma, Control and Instrumentation Engineering** — National Institute of Electronics and Information Technology (NIELIT), Calicut, 2014
- **B.Tech, Electrical and Electronics Engineering** — Jawaharlal Nehru Technological University, Hyderabad, 2012

## Training

- Self-paced training course on MATLAB & Simulink — MathWorks
- Apprenticeship Training — Electronics Corporation of India Limited (ECIL)

## Contact

- **Email:** sathishiasd47@gmail.com
- **Location:** Bengaluru, Karnataka, India
- **LinkedIn:** https://www.linkedin.com/in/aadepusathishkumar/

---

*This portfolio is intended to demonstrate engineering methods, technical communication, and independently reproducible examples. All professional project descriptions are high-level summaries; no proprietary details are disclosed.*
