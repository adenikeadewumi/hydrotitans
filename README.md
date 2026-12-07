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
- [Getting Started](#-getting-started)
- [Impact & SDGs](#-impact--sustainable-development-goals)
- [Team](#-team)
- [License](#-license)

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

> 📸 *Add photos or a demo video of the prototype here.*
>
> ```md
> ![Prototype](docs/images/prototype.jpg)
> ```

## 🚀 Getting Started

> ⚠️ *The slides don't include code or wiring details, so the sections below are a template to complete.*

### Prerequisites

- Arduino IDE (or PlatformIO)
- Arduino Uno and the components listed above
- Required libraries: *(list any, e.g., NewPing for HC-SR04)*

### Installation

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd hydrotitans

# 2. Open the sketch in Arduino IDE
#    File → Open → src/hydrotitans.ino

# 3. Select board: Arduino Uno, choose the correct port, then Upload
```

### Wiring

*Add a pin-mapping table and a circuit diagram (e.g., Fritzing) here.*

| Component | Arduino Pin |
|-----------|-------------|
| HC-SR04 Trig | `D?` |
| HC-SR04 Echo | `D?` |
| Water sensor | `A?` |
| Solenoid valve (via relay/driver) | `D?` |
| Pump (via relay/driver) | `D?` |
| Buzzer | `D?` |
| LED | `D?` |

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

- *Name 1*: role
- *Name 2*: role
- *Name 3*: role

## 📄 License

*Add a license (e.g., MIT) and a `LICENSE` file.*

---

<p align="center"><i>Real-time Monitoring. Intelligent Automation. Clean Water. Always.</i></p>
