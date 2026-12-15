# Agent-Based Simulation of Infectious Disease Spread and Preventive Measures Using NetLogo

## Course
ISP623 – Multi-Agent Systems

## Project Overview

This project develops an agent-based simulation of infectious disease transmission using NetLogo. It implements the SEIRD disease model, heterogeneous autonomous agents, adaptive behaviour and preventive policies.

## System Features

- Student, worker and elderly agent groups
- Local sensing and autonomous decision-making
- SEIRD disease progression
- Adaptive behavioural feedback
- Mask-wearing and social distancing policies
- Quarantine policy
- Interactive simulation controls
- Real-time graphs and monitors
- Automated BehaviorSpace experiments
- Statistical analysis with 95% confidence intervals

## Software and Tools

- NetLogo 7.0.4
- Google Colab
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- GitHub

## How to Run the Simulation

1. Download and install NetLogo.
2. Open the simulation model in the model folder.
3. Set the simulation parameters using the sliders and switches.
4. Click SETUP to initialize the population.
5. Click GO to run the simulation.
6. Click GO ONCE to execute a single simulation tick.
7. Observe the disease progression and preventive behaviour graphs.

## Default Parameters

| Parameter | Value |
|---|---|
| Population | 200 |
| Initial infected | 5 |
| Transmission rate | 15% |
| Mask policy strength | 0% |
| Distancing policy strength | 0% |
| Mortality rate | 2% |
| Adaptive behaviour | ON |
| Quarantine policy | OFF |
| Simulation duration | 200 ticks |

## Experimental Design

A total of 530 simulation runs were conducted:

- Preventive policy experiment: 450 runs
- Adaptive behaviour OFF experiment: 50 runs
- Transmission sensitivity experiment: 30 runs

## Main Findings

- Adaptive behaviour reduced mean cumulative infections by 53.92%.
- Full mask-wearing and social distancing policies reduced mean cumulative infections by 77.54%.
- Higher preventive policy strengths generally reduced disease transmission within the simulated environment.

## Statistical Analysis

The experimental datasets were analysed using Python in Google Colab. The analysis includes descriptive statistics, confidence intervals, time-series graphs, parameter sweep heatmaps and outbreak probability analysis.

## Group Members

| Name | Student ID | Contribution |
|---|---|---|
| Insert name | Insert ID | Insert actual contribution |
| Insert name | Insert ID | Insert actual contribution |
| Insert name | Insert ID | Insert actual contribution |
| Insert name | Insert ID | Insert actual contribution |

## AI Assistance Disclosure

Generative AI (ChatGPT) was used to assist with code development, debugging guidance, statistical analysis code and technical documentation. The group executed the simulation, conducted experiments and reviewed the resulting outputs. The use of AI assistance is disclosed in accordance with the applicable course requirements.

## Disclaimer

This simulation is developed for educational purposes. Its results are based on simplified model assumptions and should not be interpreted as real-world epidemiological predictions.
