<div align="center">

<h1>AUTOMATED SPROCKET CHAIN LUBRICATION SYSTEM</h1>

<p><b>An automated lubrication system for sprocket chains, with a SolidWorks mechanical design and a Simulink control simulation.</b></p>

![Domain](https://img.shields.io/badge/Domain-Mechatronics-89CFF0?style=for-the-badge&labelColor=0d1117)
![Design](https://img.shields.io/badge/Design-SolidWorks-89CFF0?style=for-the-badge&labelColor=0d1117)
![Simulation](https://img.shields.io/badge/Simulation-Simulink_·_Stateflow-89CFF0?style=for-the-badge&labelColor=0d1117)
![Developer](https://img.shields.io/badge/Developer-Munaxxe-89CFF0?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117)

[Overview](#-overview) · [Design](#-design) · [Simulation](#-simulation) · [Quick Start](#-quick-start) · [Structure](#-repository-structure) · [Author](#-author)

</div>

---

## // OVERVIEW

Chains and sprockets need regular lubrication to limit wear. This project automates it: a nozzle and oil sensor stand sit over the chain, and the lubrication cycle is controlled automatically instead of by hand.

The mechanical side is designed in SolidWorks. The control logic is modelled and simulated in Simulink with Stateflow.

| CATEGORY | DETAILS |
|---|---|
| Project | Automated Sprocket Chain Lubrication System |
| Type | Mechatronics / industrial maintenance |
| Mechanical design | SolidWorks assembly |
| Control model | Simulink and Stateflow |
| Model file | `AutomatedLubricationMachine.slx` |
| Developer | Munashe Walter Jojo |

---

## // DESIGN

<div align="center">

![SolidWorks assembly of the automated sprocket chain lubrication system](automatedlubmachine.PNG)

</div>

The assembly shows the chain running over the sprocket, with the oil sensor stand and nozzle mounted above it.

---

## // SIMULATION

The Simulink model contains two Stateflow charts and the blocks that drive and display them.

| BLOCK | ROLE |
|---|---|
| **LUBRICATION CYCLE CHART** | Stateflow chart that moves through the lubrication cycle in timed stages. |
| **PUMP STATUS CHART** | Stateflow chart that tracks the pump condition (0 or 1). |
| **Ramp** | Time signal that drives the cycle chart. |
| **Pulse Generator** | Discrete pulse source. |
| **Scope** | Displays the simulation signals. |

The cycle chart advances through stages in windows of about 30 time units, covering 0 to 240.

---

## // QUICK START

```bash
git clone https://github.com/Munaxxe/Automated-Sprocket-Chain-Lubrication-System.git
cd Automated-Sprocket-Chain-Lubrication-System
```

1. Open `AutomatedLubricationMachine.slx` in MATLAB.
2. Run the simulation.
3. Open the **SCOPE** block to watch the signals.

---

## // REPOSITORY STRUCTURE

```text
Automated-Sprocket-Chain-Lubrication-System/
├── AutomatedLubricationMachine.slx   # Simulink and Stateflow model
├── automatedlubmachine.PNG           # SolidWorks assembly screenshot
└── README.md                         # documentation
```

---

## // REQUIREMENTS

| REQUIREMENT | DETAILS |
|---|---|
| MATLAB | With Simulink and Stateflow |

---

## // AUTHOR

**Munashe Walter Jojo**
Industrial Electronics Engineer | Software Development | Embedded Systems
Harare, Zimbabwe

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Munaxxe-89CFF0?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117)](https://github.com/Munaxxe)
[![Portfolio](https://img.shields.io/badge/Portfolio-munaxxe.co.zw-89CFF0?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0d1117)](https://munaxxe.co.zw)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Munashe_Walter_Jojo-89CFF0?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117)](https://linkedin.com/in/munashe-walter-jojo)

</div>

---

<div align="center">

Released as a software development project by **MUNAXXE**.
If you find it useful, consider giving the repository a star.

<img src="https://capsule-render.vercel.app/api?type=rect&color=89CFF0&height=3&section=footer" width="100%" />

<br/>

**MUNASHE WALTER JOJO**

<sub>© 2026 MUNAXXE · ALL RIGHTS RESERVED</sub>
