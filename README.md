# Second Zone Accelerated Distance Protection of Transmission Lines

## Project overview

This project implements a non-pilot accelerated Zone-2 distance protection scheme for transmission lines using PSCAD/EMTDC. Conventional Zone-2 protection operates with an intentional time delay to maintain relay coordination. The implemented method aims to reduce this delay by detecting Remote Circuit Breaker Operation (RCBO) using the apparent impedance angles of healthy phases, without requiring communication between substations.

## Objectives

- Develop a two-source transmission line model with Mho-based distance protection.
- Implement ATI-based remote circuit breaker operation detection.
- Develop an adaptive counter for accelerated Zone-2 tripping.
- Analyse relay performance under different fault types and locations.
- Study protection sensitivity and security against unwanted tripping.

## System configuration

| Parameter | Specification |
|---|---|
| Simulation software | PSCAD/EMTDC |
| Transmission line length | 100 km |
| System frequency | 50 Hz |
| Distance relay characteristic | Mho |
| Zone-1 reach | 80% |
| Zone-2 reach | 120% |
| Zone-1 test fault location | 40 km |
| Zone-2 test fault location | 85 km |
| Conventional Zone-2 delay | 300 ms |
| Healthy-phase ATI range | −100° to −80° |
| Adaptive counter threshold | 20 |
| Communication channel | Not required |

## Working principle

The Acceleration Trip Index (ATI) is calculated using the phase difference between locally measured voltage and current phasors.

$$ATI = \angle V-\angle I$$

Following remote circuit breaker opening, the healthy phases become open-ended and exhibit predominantly capacitive behaviour due to transmission line shunt capacitance. Consequently, their apparent impedance angles approach −90°.

The controller identifies this behaviour and updates an adaptive counter according to the number of qualified healthy phases.

| Number of qualified healthy phases | Counter increment |
|---|---:|
| 0 | −2 |
| 1 | +1 |
| 2 | +3 |

Accelerated tripping is initiated when Zone-2 pickup is active and the counter reaches its threshold.

$$Z2_{Accel}=Z2\land(C\geq20)$$

The conventional delayed Zone-2 protection is retained as a backup.

## Protection algorithm

```mermaid
flowchart TD
    A[Three-phase voltage and current measurement] --> B[Phasor estimation]
    B --> C[ATI calculation]
    C --> D[Healthy-phase detection]
    D --> E[Adaptive counter]
    E --> F{Counter threshold reached?}
    F -->|No| D
    F -->|Yes| G{Zone-2 pickup active?}
    G -->|Yes| H[Accelerated trip command]
    G -->|No| I[Block acceleration]
    H --> J[Local circuit breaker operation]
```

## Fault analysis

The following fault conditions are considered in the protection study:

- Single line-to-ground fault (AG)
- Line-to-line fault (AB)
- Double line-to-ground fault (ABG and BCG)
- Three-phase fault (ABC)
- Three-phase-to-ground fault (ABCG)
- Normal operating condition

## Simulation results

For an AG fault at 85 km, the simulated ATI values show close agreement with the reference healthy-phase impedance angle signature.

| Phase | Pre-fault ATI | Reference post-RCBO ATI | Simulated post-RCBO ATI |
|---|---:|---:|---:|
| A (Faulted) | +33° | +77° | +79° |
| B (Healthy) | +33° | −83° | −83° |
| C (Healthy) | +33° | −95° | −94° |

The healthy-phase ATI values fall within the selected detection band, demonstrating the physical principle used for RCBO detection.

## Sensitivity and security analysis

The evaluation framework includes the following additional cases:

- Fault resistance variation: 0, 50 and 100 Ω.
- External faults on adjacent transmission lines.
- Load switching of 80 MW.
- Capacitor bank switching of 50 MVAr.

These cases are intended to assess protection sensitivity and resistance to false accelerated tripping. Further simulation validation is required for these conditions.

## Tools and technical concepts

- PSCAD/EMTDC
- Electromagnetic transient simulation
- Mho distance relay characteristics
- Voltage and current phasor estimation
- Symmetrical components
- Ground impedance compensation
- Adaptive protection algorithms
- Digital logic and signal processing
- Transmission line modelling

## Limitations and future scope

- Direct ATI-based acceleration is limited for symmetrical faults because no healthy phase remains.
- Acceleration depends on successful remote circuit breaker opening.
- Low charging current may affect healthy-phase angle estimation.
- Further validation is required under power swings, external faults and switching disturbances.
- Hardware-in-the-loop testing and practical digital relay implementation can be considered for future development.

## Conclusion

The PSCAD model reproduces the characteristic capacitive behaviour of healthy phases following remote circuit breaker opening. The ATI-based detection method, combined with adaptive counting and Zone-2 supervision, provides a means of reducing conventional protection delays without requiring a communication channel.
