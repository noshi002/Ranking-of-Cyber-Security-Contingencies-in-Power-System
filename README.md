# Ranking-of-Cyber-Security-Contingencies-in-Power-System
This project presents a study on identifying and ranking critical buses in a power grid vulnerable to cyberattacks. Using IEEE 14-bus simulations in PowerFactory, network theory and fault analysis were applied to assess system resilience and prioritize nodes for enhanced cyber protection.
# Ranking of Cyber Security Contingencies in Power Systems

## Overview
This project investigates **cybersecurity vulnerabilities in modern power systems** by identifying and ranking critical nodes (buses) in an electrical network that are most susceptible to cyberattacks. Using **network theory** and **fault analysis** in the IEEE 14-bus power system, this study demonstrates a systematic approach to quantify node importance and ensure system resilience against cyber contingencies.

The research was conducted as part of the **Bachelor of Science in Electrical and Electronic Engineering** program at **Ahsanullah University of Science and Technology (AUST)** under the supervision of **Dr. Tareq Aziz**.

---

## Objectives
- Understand the importance of **cybersecurity in power systems**.
- Apply **network theory** to determine node connectivity and importance.
- Perform **contingency ranking** based on both network parameters and power system behavior.
- Validate rankings through **fault analysis** (voltage and frequency recovery).
- Propose a framework to enhance **power system resilience** against cyber threats.

---

## Methodology

### 1. Network Theory Approach
- A **weighted adjacency matrix** was developed for the IEEE 14-bus system.
- The **degree of each bus** was calculated to represent its importance in the network.
- Higher degree → more critical bus.

### 2. Fault Analysis Validation
- Fault simulations were conducted using **DigSILENT PowerFactory 15.1**.
- A **3-phase short-circuit fault** was introduced at each bus (at 2 seconds, cleared at 2.2 seconds).
- Recovery times for **voltage** and **frequency** were analyzed.
- The bus that took the **longest time to recover** was considered most critical.

### 3. Ranking Synthesis
- Results from both methods were compared.
- The consistency between network theory and fault analysis was validated.
- The **most important bus** was determined (Bus 2 in the IEEE 14-bus system).

---

## Test System
- **IEEE 14-Bus Power System**  
  - 14 buses  
  - 5 generators  
  - 11 loads  
- Simulation Environment: **DigSILENT PowerFactory 15.1**
- Analysis Parameters:  
  - Real power flow  
  - Voltage recovery  
  - Frequency recovery  

---

## Key Findings
- **Bus 2** was identified as the most critical node based on both **network theory** and **fault recovery analysis**.  
- Cyberattacks targeting high-degree buses or those with longer recovery times can cause **widespread system instability**.  
- Ranking of buses helps prioritize **protective measures** and **resource allocation** in securing smart grids.  

---

## Significance
This study highlights the growing need for **cybersecurity contingency planning** in smart grids.  
By establishing a ranking system, operators can:
- Identify the **most vulnerable points** in the grid.  
- Develop **targeted defense mechanisms**.  
- Optimize **economic and security trade-offs** in critical infrastructure protection.  

---

## Tools & Technologies
| Tool / Framework | Purpose |
|------------------|----------|
| **DigSILENT PowerFactory 15.1** | Load flow & fault simulations |
| **MATLAB / Excel** | Data processing & matrix calculations |
| **IEEE 14-Bus Test System** | Standard network model |
| **Network Theory Algorithms** | Degree and adjacency matrix analysis |

---

## 🧩 System Diagram
