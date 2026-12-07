# 💧 HydroTitans: Smart Water Management and Automated Distribution System

> *Intelligent water control for safer, more reliable living.*

Built by **Team HydroTitans**, an Arduino-based system that automates household water storage and distribution, monitors water quality, and alerts users, with minimal human supervision.

---

## 📖 Table of Contents

- [The Problem](#-the-problem)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Hardware Components](#-hardware-components)
- [Working Prototype](#-working-prototype)
- [Impact & SDGs](#-impact--sustainable-development-goals)
- [Team](#-team)

---

## 🚰 The Problem

Everyday water challenges in Nigerian homes:

- **Unpredictable electricity supply** makes water pumping difficult.
- **Tanks overflow** when pumps are left running.
- **Stored water quality is rarely monitored.**
- **Manual taps** contribute to water wastage and wear out over time.

As a result, households lose water, electricity, time, and confidence in the safety of their water supply.

## 💡 Our Solution

An intelligent water management system that automates water storage and distribution. It makes decisions independently using sensor data, reducing the need for constant human supervision.

## ✨ Key Features

- **Automatic tank filling**: pumping is controlled by sensor readings, so tanks don't overflow and water is available when power is restored.
- **Real-time water quality monitoring**: unsafe water is detected before it is stored or used.
- **Contactless water dispensing**: touch-free, more hygienic, and reduces tap wear.
- **Instant user alerts and status updates**: via buzzer and LED indicators on the prototype.

## 🏗 System Architecture

```
   Mains power ──► Voltage regulator (buck converter) ──► Arduino Uno
                                                              ▲   ▲
                          Water sensor ───────────────────────┘   │
                          Ultrasonic sensor + flow/quality sensor ┘
                                                              │
                                                              ▼
                              Solenoid valve · Pump · Buzzer · LED
```

| Layer | Role |
|-------|------|
| **Power** | Mains supply stepped down through a voltage regulator to power the Arduino |
| **Inputs (sensors)** | Water-detection sensor, HC-SR04 ultrasonic sensor, and an additional water sensor module |
| **Controller** | Arduino Uno, which reads sensor data and makes control decisions |
| **Outputs (actuators/alerts)** | Solenoid valve, small water pump, buzzer, and LED |

## 🔧 Hardware Components

| Component | Purpose |
|-----------|---------|
| Arduino Uno | Main microcontroller |
| HC-SR04 ultrasonic sensor | Measures water level in the tank |
| Water level/detection sensor | Detects the presence of water |
| Water flow / quality sensor *(confirm exact model)* | Monitors flow and water quality |
| Solenoid valve | Controls water flow for filling/dispensing |
| Mini water pump | Moves water through the system |
| Buzzer | Audible alerts |
| LED | Visual status indicator |
| DC-DC buck converter | Steps mains-derived supply down to a safe voltage |

> 📝 *Please replace or confirm model numbers (e.g., exact quality sensor, converter, pump rating).*

## 🛠 Working Prototype

>
> ```md
> ![HydroTitans working prototype](prototype_img.jpg)
> ```


## 🌍 Impact & Sustainable Development Goals

- Ensures water is available when power is restored
- Reduces water loss from overflow and unnecessary pumping
- Prevents the storage and use of unsafe water
- Improves hygiene through touch-free dispensing
- Reduces daily manual effort and improves convenience

| SDG | How we contribute |
|-----|-------------------|
| **SDG 6**: Clean Water and Sanitation | Ensures safer water storage and promotes efficient water use |
| **SDG 3**: Good Health and Well-being | Reduces the risk of exposure to contaminated water |
| **SDG 11**: Sustainable Cities and Communities | Supports resilient and efficient household infrastructure |
| **SDG 12**: Responsible Consumption and Production | Minimizes water and energy waste through automation |

## 👥 Team

**Team HydroTitans**

- Adenike Adewumi: Technical Group Leader and firmware Engineer
- Emmanuel Onakoya: Hardware Engineer
- Glory Akanbi: Embedded System's Engineer



<p align="center"><i>Real-time Monitoring. Intelligent Automation. Clean Water. Always.</i></p>
