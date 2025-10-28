# THE NEUROSPIKE CIRCUIT

This repository contains the **eSim (IIT Bombay)** simulation files, libraries, and documentation for **THE NEUROSPIKE CIRCUIT** project.

---

## 🧠 Overview
**The Neurospike Circuit** is based on the **Leaky-Integrate-and-Fire (LIF)** neuron model, a fundamental building block of **Spiking Neural Networks (SNNs)**.  
Unlike traditional artificial neural networks that use continuous activations, SNNs communicate using **spike trains** — discrete electrical pulses.  
Here, the **timing between spikes** encodes information, making them closer to biological neural computation.

This project implements an analog hardware realization of the LIF neuron using standard circuit components simulated in **eSim (IIT Bombay)**.  
The simulation demonstrates how charge accumulation, leakage, and threshold firing can be represented electronically.

---

## 📁 Repository Contents
| File | Description |
|------|--------------|
| `THENEUROSPIKECIRCUIT.zip` | Complete eSim project folder containing schematic, netlist, and library files |
| `THE_NEUROSPIKE_CIRCUIT_REPORT.pdf` | Detailed project report and analysis |
| `abstract_Neurospikecircuit.pdf` | Project abstract summarizing the design and objectives |
| `README.md` | Overview and instructions for this repository |

---

## ⚙️ How to Use
1. **Download and extract** `THENEUROSPIKECIRCUIT.zip`.  
2. Open **eSim (IIT Bombay)**.  
3. Load the schematic file (`*.sch`) from the extracted folder.  
4. Run the **Ngspice simulation** within eSim.  
5. View the output waveforms to observe neuron spiking behavior.

---

## 🧩 Requirements
- [eSim (IIT Bombay)](https://esim.fossee.in/)
- Ngspice (included with eSim)
- Optional: Python for waveform analysis and plotting

---

## 🧾 Documentation
For detailed circuit explanation and results:
- See **THE_NEUROSPIKE_CIRCUIT_REPORT.pdf**
- Read **abstract_Neurospikecircuit.pdf** for a concise overview

---

## 📜 License
This project is open-source and intended for educational and research purposes.  
Please credit **FOSSEE, IIT Bombay** and the project author(s) if reused or modified.

---

> **Author:** THARUN D GOWDA  
> **Tool Used:** eSim (IIT Bombay)  
> **Project:** THE NEUROSPIKE CIRCUIT  
