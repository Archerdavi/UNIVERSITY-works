# University Works: MSc Electronic Engineering, UniPD

I am Davide Berlose, an MSc student in Electronic Engineering at the University of Padova.
This repository collects my lab reports, presentations and homework from four courses on analog, radio-frequency and microwave design.

All results come from calculations and simulations, not from measurements on fabricated hardware.

## Contents

| Course | Topics | Tools | Team |
|---|---|---|---|
| 🟦 [Analog Integrated Circuit Design](#-analog-integrated-circuit-design) | Current mirrors, OTAs, bandgap reference | Cadence | Pair project |
| 🟩 [Integrated Circuits for Signal Processing](#-integrated-circuits-for-signal-processing) | Analog filters, sigma-delta ADC | Cadence, MATLAB, Simulink | Group project |
| 🟧 [Microwave Devices](#-microwave-devices) | Waveguides, matching networks, couplers | MATLAB, CST | Individual |
| 🟪 [RF Integrated Circuit Design](#-rf-integrated-circuit-design) | Passives, LNA, power amplifier, oscillator | Cadence, UMC 130 nm RF CMOS | Pair project |

## 🟦 Analog Integrated Circuit Design

![AICD](https://img.shields.io/badge/course-AICD-1f6feb?style=for-the-badge)

[Laboratory report (34 pages)](Analog%20Integrated%20Circuit%20Design/Analog_Integrated_Circuit_Design_Report.pdf), covering four CAD labs:

1. CMOS current mirrors, basic and wide-swing cascode
2. Fully differential current-mirror OTA, including Monte Carlo offset analysis
3. Capacitive-feedback amplifier based on a two-stage OTA
4. Low-voltage bandgap voltage reference

## 🟩 Integrated Circuits for Signal Processing

![ICSP](https://img.shields.io/badge/course-ICSP-2ea043?style=for-the-badge)

| Report | What it is about |
|---|---|
| [Real amplifier and MOS-C filter](Integrated%20Circuit%20for%20Signal%20Processing/1%20Real%20Amplifier%20and%20MOS-C%20filter.pdf) | Effect of a real op-amp and of MOS transistors used as resistors: response, noise, linearity, area |
| [Gm-C filter](Integrated%20Circuit%20for%20Signal%20Processing/2%20Gm-C%20Filter.pdf) | 4th-order low-pass filter with a 10 MHz pass band, from ideal to real transconductors |
| [Switched-capacitor filter](Integrated%20Circuit%20for%20Signal%20Processing/3%20Switched-Caps%20Filters.pdf) | 2nd-order Butterworth biquad (fs = 20 MHz), with ideal and MOS switches |
| [Sigma-delta ADC](Integrated%20Circuit%20for%20Signal%20Processing/4%20SigmaDelta%20-%20ADC.pdf) | 5th-order, 1-bit, 16-bit target audio modulator and the impact of circuit non-idealities |

## 🟧 Microwave Devices

![Microwaves](https://img.shields.io/badge/course-Microwaves-f0883e?style=for-the-badge)

| Homework | What it is about |
|---|---|
| [HW1](Microwaves%20Devices/Berlose_Davide_2025_HW1.pdf) | Modes and fields in a rectangular waveguide |
| [HW2](Microwaves%20Devices/Berlose_Davide_2025_HW2.pdf) | Single-stub impedance matching and S-parameters |
| [HW3](Microwaves%20Devices/Berlose_Davide_2025_HW3.pdf) | Branch-line coupler analysis and design |
| [HW4](Microwaves%20Devices/Berlose_Davide_2025_HW4.pdf) | L-networks and multi-section matching transformers |

## 🟪 RF Integrated Circuit Design

![RFICD](https://img.shields.io/badge/course-RFICD-8957e5?style=for-the-badge)

| Lab | What it is about | Highlight (simulated) |
|---|---|---|
| [1. Inductors and capacitors](RadioFrequency%20Integrated%20Cicuit%20Design/RFICD%201%20%E2%80%93%20%20Quality%20Factor%20Inductor%20Capacitor%20.pdf) | Inductor modelling, quality factor, L-matching | |
| [2. 5 GHz cascode LNA](RadioFrequency%20Integrated%20Cicuit%20Design/RFICD%202%20%E2%80%93%20%205%20GHz%20Cascode%20LNA.pdf) | Inductively degenerated low-noise amplifier | Meets the S11, gain and noise figure limits with real passive models |
| [3. 2.4 GHz power amplifier](RadioFrequency%20Integrated%20Cicuit%20Design/RFICD%203%20%E2%80%93%202.4%20GHz%20Power%20Amplifier.pdf) | Class-A design compared with class-AB | PAE at 1 dB compression: 31.6% (A), 48.9% (AB) |
| [4. 7 GHz LC oscillator](RadioFrequency%20Integrated%20Cicuit%20Design/RFICD%204%20%E2%80%93%207%20GHz%20LC%20Oscillator.pdf) | Differential LC oscillator | Phase noise of -143.7 dBc/Hz at 20 MHz offset |

## Note

This is coursework, shared to document what I studied and designed. If you are taking the same courses, please do not submit it as your own.
