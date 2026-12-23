# Wireless Security Detector – 4-Layer PCB Design

![Altium Designer](https://img.shields.io/badge/ECAD-Altium%20Designer-A5915F?style=flat-square&logo=altiumdesigner&logoColor=white)
![Layers](https://img.shields.io/badge/Layers-4--Layer%20PCB-00599C?style=flat-square)
![Status](https://img.shields.io/badge/Status-Design%20Completed-success?style=flat-square)

A 4-layer printed circuit board (PCB) designed in **Altium Designer** for a Wi-Fi-enabled wireless security detector. The system operates directly from 220V AC (50Hz) mains power, provides regulated 12V and 5V DC user outputs, integrates motion/temperature sensing and RTC capabilities, and supports USB communication along with custom firmware reprogramming.

---

## 📸 3D Preview

| **VIEW** |
| :-------------------------------: |
| ![PCB View](docs/SS.png) |

---

## 📋 Design Requirements & Specifications

The hardware architecture was developed to meet the following system requirements:

| # | Requirement | Implemented Solution / Notes |
| :---: | :--- | :--- |
| 1 | 220V AC 50Hz mains input compatibility | `[e.g., Isolated AC-DC Converter + Fuse/MOV protection]` |
| 2 | User-accessible 12V DC and 5V DC outputs | `[e.g., Buck regulator / LDO stages with terminal blocks]` |
| 3 | USB interface for PC connection and data transfer | `[e.g., USB-to-UART bridge / Native USB + ESD protection]` |
| 4 | Real-Time Clock (RTC) functionality | `[e.g., DS3231 / External RTC IC with backup battery]` |
| 5 | Real-time ambient temperature monitoring | `[e.g., I2C/1-Wire temperature sensor]` |
| 6 | Motion detection and data transmission | `[e.g., PIR sensor interface]` |
| 7 | Audible and/or visual alert upon motion detection | `[e.g., Active buzzer & status LEDs]` |
| 8 | Security camera form-factor compatibility | Mechanical enclosure constraints considered in board outline |
| 9 | Wi-Fi connectivity for wireless data transmission | `[e.g., ESP32 / ESP8266 module]` |
| 10 | User-modifiable embedded firmware | Dedicated programming/debug header (`[e.g., UART / SWD]`) |[cite: 1]

---

## 🧱 Layer Stackup (4-Layer)

| Layer | Type | Description |
| :---: | :--- | :--- |
| **L1 (Top)** | Signal | High-speed signals, components, RF/Wi-Fi section, short power traces |
| **L2 (Mid 1)** | Plane (GND) | Solid, uninterrupted reference ground plane for EMI/EMC performance |
| **L3 (Mid 2)** | Plane (PWR) | Split power planes (`+12V`, `+5V`, `+3.3V`) |
| **L4 (Bottom)** | Signal | Secondary routing, decoupling capacitors, and thermal relief |

*(Update layer assignments and copper weights—e.g., 1 oz—if your stackup differs.)*

---

## 📂 Repository Structure

```text
├── docs/                  # Schematic/PCB PDF exports, 3D renders, SaturnPCB calculations
├── hardware/              # Altium Designer source files (.PrjPcb, .SchDoc, .PcbDoc, .OutJob)
├── outputs/
│   ├── gerber/            # Fabrication outputs (Gerber & NC Drill .zip)
│   └── assembly/          # Assembly files (BOM & Pick-and-Place / CPL)
└── README.md
