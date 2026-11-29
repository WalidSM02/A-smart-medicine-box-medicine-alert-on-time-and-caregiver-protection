# Smart Medicine Box with Integrated Adherence Monitoring, Caregiver Alert System, and Modular Health Tracking

[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()
[![Platform](https://img.shields.io/badge/Platform-ESP32%20%7C%20Android%20%7C%20Firebase-blue.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Official repository for the **Smart Medicine Box and Adherence Monitoring System**. This project presents an affordable, IoT-enabled smart medicine box designed to improve medication compliance for chronic disease management through automated compartment-level reminders, real-time sensor verification, ML-driven prescription OCR, cloud synchronization, and caregiver alerting.

---

## 📌 Abstract

Medication non-adherence remains one of the most persistent challenges in chronic disease management, contributing significantly to treatment failure, avoidable hospitalizations, and increased healthcare costs. Despite advances in digital health, most existing medication management systems either provide simple reminders or are too expensive for household use (often ranging from $18,000 to $40,000 per unit for hospital-grade smart cabinets). 

This project bridges the gap by delivering a low-cost ($18–$25 base BOM) smart medicine box that integrates adherence monitoring, caregiver alerting, and optional health tracking into a unified system. The proposed device combines real-time medication reminders with compartment-level visual and auditory indicators, along with sensor-based verification of drawer access. Furthermore, the architecture supports modular integration of Bluetooth/Wi-Fi-enabled health monitoring devices, allowing time-synchronized correlation between medication adherence and physiological measurements such as heart rate and oxygen saturation.

---

## 🏗️ System Architecture

The Smart Medicine Box system is developed using a modular, decentralized, three-tier IoT architecture consisting of an Edge Node (ESP32 microcontroller), Cloud Infrastructure (Google Firebase), and a Client Application (Android native application). 

![Overall Architecture](overall%20idea.png)
*(High-level conceptual overview showing patient, mobile app, nurse module, and physician interaction).*

This topology guarantees elevated fault tolerance, asynchronous communication, and real-time synchronization. The system is designed for offline operation to ensure reliability in low-connectivity environments while maintaining cloud synchronization when available.

![Overall Workflow](overall%20workflow.png)
*(Detailed operational flowchart of the ESP32 controller, demonstrating the dual-core FreeRTOS multitasking and triple-input modalities).*

---

## ⚙️ Hardware Design & Integration

At the core of the system lies the **ESP32-WROOM** microcontroller, selected for its dual-core processor which allows parallelized high-frequency biometric sampling without interrupting asynchronous Wi-Fi communication. The hardware logic operates at 3.3V logic levels and interfaces with physical switches, LED indicators, and biometric sensors.

### Physical Prototype & Hardware Layout
![Overall Box](overall%20box.PNG)
*(Assembled multi-compartment medicine storage unit with tactile switches and bi-color LED indicators).*

![Core Hardware](core%20hardware.PNG)
*(Experimental breadboard layout and microcontroller wiring integration with the MAX30102 sensor).*

### Circuit Schematics
To prevent current draw from exceeding the ESP32's maximum limit, compartment indicator LEDs are placed in series with $220\Omega$ current-limiting resistors. Furthermore, the hardware utilizes the ESP32's internal `INPUT_PULLUP` circuitry for the mechanical lid switches to monitor patient compliance.

![Hardware Schematics](hardware%20schematics.PNG)
*(Circuit schematics detailing ESP32 pinouts, physical switch connections, and LED matrices).*

![Sensor Schematics](schematics.PNG)
*(Internal circuit diagram for the MAX30102 high-sensitivity pulse oximeter and heart rate sensor module).*

---

## 📱 Mobile Application (`Smart Med Alert`)

The Android companion application provides a comprehensive interface for patients and caregivers to manage prescriptions, monitor inventory, receive alerts, and log daily health vitals.

### 1. Setup & Dashboard
The app features a secure login and an intuitive home dashboard for navigating medication schedules and patient records.

![App Setup](android_app_setup.png)
![Home Dashboard](home.PNG)

### 2. Machine Learning Prescription Extraction (OCR)
To eradicate manual data entry errors, the app incorporates an ML-driven prescription extraction workflow using Google ML Kit. It parses numerical dosages, ingestion times, and matches extracted text against a local JSON medical lexicon using Levenshtein distance calculations.

![Prescription Scanning](scan.png)
![Medicine Database](medicine%20database.PNG)

### 3. Caregiver Alerts & Inventory Oversight
The system maintains a cloud-based ledger of pharmaceutical inventory. When a pill is consumed, the edge hardware records the NTP timestamp and updates Firebase. The app issues Low Stock Alerts and physical alarm notifications (incorporating Android's `AlarmManager` to bypass Doze Mode latency).

![App Notifications](notofication.PNG)
![Caregiver Alerts](alert.PNG)

### 4. Vitals Monitoring & Clinical Reporting
The app synchronizes live vitals directly from the ESP32's MAX30102 sensor (Heart Rate and $\text{SpO}_2$). It consolidates this data alongside adherence history to generate exportable CSV/Excel reports for healthcare professionals to review.

![Heart Monitoring](heart%20monitoring.PNG)
![Output Results](output%20results.PNG)

---

## 💰 Bill of Materials (BOM) & Cost Comparison

| Component | Base Model (USD) | Premium Model (USD) |
| :--- | :---: | :---: |
| ESP32 Microcontroller | $5.56 | $10.00 |
| Drawer Detection (Reed Switches ×4) | $2.00 | $2.00 |
| LEDs & Resistors | $1.00 | $1.00 |
| MAX30102 Sensor | $5.00 | $5.00 |
| Power Supply & Battery | $14.00 | $14.00 |
| Enclosure | $5.00 | $5.00 |
| **Total Bill of Materials** | **$32.56** | **$37.00** |

---

## 📂 Repository File Structure

```text
├── Final - Smart Medicine Box...docx   # Complete technical research document & specification
├── Mobile_App/                         # Android Studio source files for Smart Med Alert
├── download/                           # Auxiliary firmware binaries and dependencies
├── alert.png                           # Caregiver alert and escalation UI
├── android_app_setup.png               # Complete app flowchart mapping
├── core hardware.png                   # Prototype wiring and sensor interface
├── hardware schematics.png             # Core logic and compartment circuitry
├── heart monitoring.png                # Live biometric polling interface
├── home.png                            # Main mobile application dashboard
├── medicine database.png               # Daily history and dose tracking logic
├── notofication.png                    # Inventory overview and manual override UI
├── output results.png                  # Data consolidation and Excel CSV export
├── overall box.png                     # Assembled physical prototype
├── overall idea.png                    # High-level communication architecture
├── overall workflow.png                # Firmware execution and decision flowchart
├── scan.png                            # OCR-based prescription digitizer
└── schematics.png                      # MAX30102 optical sensor schematic
