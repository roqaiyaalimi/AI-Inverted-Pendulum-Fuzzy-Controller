
# AI Inverted Pendulum Fuzzy Controller

### Artificial Intelligence | C++ | Fuzzy Logic | Intelligent Control Systems

![C++](https://img.shields.io/badge/C++-Programming-blue)
![AI](https://img.shields.io/badge/Artificial_Intelligence-Fuzzy_Logic-purple)
![Sugeno](https://img.shields.io/badge/Inference-Zero_Order_Sugeno-green)
![Excel](https://img.shields.io/badge/Excel-Data_Visualisation-darkgreen)

## Project Overview

An intelligent fuzzy logic controller designed to stabilise an inverted pendulum mounted on a moving cart.

The controller uses mathematical modelling, fuzzy membership functions, rule-based decision-making and zero-order Sugeno inference to calculate the control force required to balance the pendulum while maintaining the cart within platform boundaries.

| Category | Details |
|---|---|
| Project Type | Individual Academic AI Project |
| University | Massey University |
| Course | Artificial Intelligence |
| Year | 2026 |
| Programming Language | C++ |
| AI Technique | Fuzzy Logic |
| Inference Method | Zero-order Sugeno |
| Controller Design | Yamakawa Combined-Input Design |
| Fuzzy Rules | 25 |
| Visualisation | Microsoft Excel |

## Key Features

- Intelligent rule-based pendulum control.
- Mathematical modelling of physical system inputs.
- Four physical variables combined into two fuzzy inputs.
- Five membership functions per combined input.
- Complete 25-rule fuzzy decision matrix.
- Zero-order Sugeno fuzzy inference.
- Minimum-based rule firing strength.
- Weighted-average defuzzification.
- Division-by-zero protection.
- Controller calibration and parameter optimisation.
- Boundary-condition testing.
- Membership function visualisation.
- Three-dimensional control surface analysis.

## System Architecture

```mermaid
flowchart TD
    A[Pendulum and Cart State] --> B[Physical Input Variables]
    B --> C[Combined Input X]
    B --> D[Combined Input Y]
    C --> E[Fuzzification]
    D --> E
    E --> F[25-Rule Fuzzy Rule Base]
    F --> G[Sugeno Inference]
    G --> H[Weighted Average Defuzzification]
    H --> I[Control Force]
    I --> J[Pendulum Simulation]
    J --> A
```

## Mathematical Input Model

The controller uses Yamakawa's combined-input approach.

Four physical variables are transformed into two fuzzy inputs:

```text
X = 55.0 × theta + 1.56 × theta_dot

Y = 1.4 × x + 1.68 × x_dot
```

| Variable | Description | Coefficient |
|---|---|---:|
| theta | Pole angle in radians | 55.0 |
| theta_dot | Pole angular velocity | 1.56 |
| x | Cart position | 1.4 |
| x_dot | Cart velocity | 1.68 |

## Fuzzy Membership Functions

Both combined inputs use five fuzzy sets.

| Set | Meaning | Membership Type |
|---|---|---|
| NL | Negative Large | Left shoulder |
| NS | Negative Small | Triangular |
| ZE | Zero | Triangular |
| PS | Positive Small | Triangular |
| PL | Positive Large | Right shoulder |

### Membership Function Parameters

| Set | a | b | c | d |
|---|---:|---:|---:|---:|
| NL | -4 | -2 | 0 | 0 |
| NS | -4 | -2 | -2 | 0 |
| ZE | -2 | 0 | 0 | 2 |
| PS | 0 | 2 | 2 | 4 |
| PL | 2 | 4 | 0 | 0 |

## Fuzzy Rule Base

The final controller contains 25 rules.

The original 13 Yamakawa rule mappings were retained, with 12 additional mappings completing the 5 × 5 decision matrix.

| Y / X | NL | NS | ZE | PS | PL |
|---|---|---|---|---|---|
| NL | NL | NM | NS | ZE | PS |
| NS | NL | NM | NS | PS | PM |
| ZE | NM | NS | ZE | PS | PM |
| PS | NM | NS | PS | PM | PL |
| PL | NS | ZE | PS | PM | PL |

### Singleton Output Forces

| Output | Force |
|---|---:|
| NL | -365 |
| NM | -185 |
| NS | -180 |
| ZE | 0 |
| PS | 180 |
| PM | 185 |
| PL | 365 |

## Fuzzy Inference and Defuzzification

The controller implements zero-order Sugeno inference.

Each rule's firing strength is calculated using the minimum membership degree of its two inputs.

The final control force is calculated using a weighted average of the singleton rule outputs.

```text
Force = Sum(weight × singleton output) / Sum(weight)
```

When no rule has a meaningful firing strength, the controller returns zero to prevent division by zero.

## Controller Calibration

The controller was calibrated by adjusting:

- Combined-input coefficients.
- Singleton output forces.

Increasingly difficult initial pendulum angles were tested while monitoring pole stability and cart platform boundaries.

## Experimental Results

The following results were recorded at an initial cart position of x = 1.

| Test Condition | Result |
|---|---|
| Initial angle +45° | Successful recovery |
| Initial angle +46° | Failed |
| Initial angle -59° | Successful recovery |
| Initial angle -60° | Failed |

### Final Reported Recovery Range

**-59° to +45°**

The controller successfully recovered from the reported boundary angles without dropping the pole or exceeding the platform limits.

These results apply to the documented simulation conditions and do not represent a formal stability guarantee for all possible initial states.

## Data Visualisation

The project includes two analytical visualisations:

### Fuzzy Membership Functions

Visual representation of the five membership functions used for both combined inputs.

### Three-Dimensional Control Surface

Visual representation of the relationship between pole angle, angular velocity and the generated control force.

These visualisations support analysis of the controller's mathematical behaviour and decision-making process.

## Individual Technical Contributions

- Configured the combined-input mathematical model.
- Defined fuzzy membership function parameters.
- Extended the original rule mappings into a complete 25-rule matrix.
- Configured singleton output forces.
- Applied zero-order Sugeno inference.
- Calibrated controller parameters.
- Conducted recovery and boundary-condition experiments.
- Analysed simulation results.
- Produced membership function and control surface visualisations.
- Documented the final controller configuration and experimental findings.

## Technical Competencies Demonstrated

- C++ programming
- Artificial intelligence
- Fuzzy logic
- Rule-based decision systems
- Mathematical modelling
- Intelligent control systems
- Fuzzy inference
- Defuzzification
- Parameter calibration
- Algorithmic problem-solving
- Numerical calculations
- Simulation-based experimentation
- Boundary-condition testing
- Data analysis
- Scientific data visualisation
- Technical documentation

## Future Enhancements

- Automated controller parameter optimisation.
- Comparison with alternative control strategies.
- Testing across additional initial cart positions.
- Robustness testing under external disturbances.
- Automated regression testing.
- Formal stability analysis.


## Project Visualisations

### Fuzzy Membership Functions

<img src="fuzzy-membership-functions.png" width="800">

Five fuzzy membership functions used for both combined inputs X and Y.

### 3D Control Surface

<img src="control-surface.png" width="800">

Three-dimensional visualisation of the relationship between pole angle, angular velocity and generated control force.


## Acknowledgements

This academic project uses a university-provided simulation framework and is based on Yamakawa's fuzzy controller design.

The supplied framework is not claimed as original work. Individual contributions focus on controller configuration, rule-base extension, calibration, experimentation and analysis.

## Repository Purpose

This repository documents the intelligent controller's design, mathematical implementation and experimental results as part of my software engineering portfolio.

University-provided source code is excluded from public distribution unless publication permission is confirmed.

## Author

**Roqaiya Alimi**

Computer Science Graduate | Software Engineering Student

[GitHub](https://github.com/roqaiyaalimi) | [LinkedIn](https://www.linkedin.com/in/roqaiya-alimi-b9556a252)

*Engineering reliable solutions. Driving innovation. Pursuing excellence.*
