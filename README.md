# Phase-Locked Loop (PLL) and Double Sampling PLL Design

This repository contains the design, analysis, and simulation results of a **Phase-Locked Loop (PLL)** operating at **1.84 GHz** with a lock time of **less than 1.2 µs**.  
The ongoing work extends the conventional PLL to a **Double Sampling PLL (DS-PLL)** architecture targeting **9.6 GHz** frequency operation with enhanced **phase noise** and **jitter** performance.

---

## 🔍 Project Overview

### Conventional PLL
- **Target Frequency:** 1.84 GHz  
- **Lock Time:** < 1.2 µs  
- **Architecture:** Type-II, 3rd Order  
- **Key Components:**
  - Phase Frequency Detector  
  - Drain-Switched Charge Pump  
  - Ring Oscillator–based VCO  
  - Divide-by-48 circuit using TSPC DFFs  

### Double Sampling PLL (DS-PLL)
- **Target Frequency:** 9.6 GHz  
- **Lock Time Goal:** < 5 µs  
- **Jitter Target:** < 500 fs  
- **Objective:** To reduce phase noise and jitter using a double sampling phase detector and improved charge pump design.  

---

## ⚙️ Design Tools and Environment
- **Cadence Virtuoso** for schematic design and layout  
- **SpectreRF / ADE XL** for transient, phase noise, and jitter simulations  
- **MATLAB / Python** for data processing and performance analysis  

---

## 📊 Simulation Results (Planned / Completed)
| Parameter              | Conventional PLL | Double Sampling PLL (Target) |
|------------------------|------------------|-------------------------------|
| Frequency              | 1.84 GHz         | 9.6 GHz                       |
| Lock Time              | < 1.2 µs         | < 5 µs                        |
| Jitter (RMS)           | —                | < 500 fs                      |

---
