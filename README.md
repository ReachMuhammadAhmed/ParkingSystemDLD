# Smart Parking Management System Using ESP32

An IoT-based smart parking system built around the **ESP32** microcontroller. It automatically detects vehicle entry/exit, counts vehicles, enforces password-protected gate access, and publishes live parking status to a web dashboard for remote monitoring. The project was designed and validated in **Proteus** as part of a Digital Logic Design course.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Objective](#objective)
- [Features](#features)
- [Why ESP32](#why-esp32)
- [System Components](#system-components)
- [Architecture & Data Flow](#architecture--data-flow)
- [Web Monitoring](#web-monitoring)
- [Getting Started](#getting-started)
- [Future Enhancements](#future-enhancements)
- [License](#license)

---

## Overview

Traditional parking systems struggle with poor slot visibility, manual vehicle counting, weak access control, no remote monitoring, and complex multi-floor coordination. This project solves those problems with a connected ESP32 system that combines sensors, digital logic circuits, and a live web dashboard to automate entry/exit tracking and secure access.

**Flow:** `Vehicle → Sensor → ESP32 → Display / Web Page`

## Problem Statement

Key challenges in conventional parking systems:

- Unknown slot availability
- Manual counting errors
- Unauthorized access risk
- No remote status updates

## Objective

Build a connected system that monitors parking, counts vehicles automatically, enforces password access, and provides a web interface for remote management.

## Features

- **Automatic entry/exit detection** — LDR sensors signal vehicle presence; the ESP32 processes events and updates counts in real time.
- **Password access control** — 8-bit logic states form a password verified via a comparator; correct input opens the gate.
- **Real-time vehicle counting** — up/down counter tracks vehicles currently inside.
- **Multi-floor coordination** — per-floor slot availability and status tracking.
- **Live web dashboard** — the ESP32 hosts a web page showing current IN/OUT counts, slot availability, floor status, and access alerts.
- **Local displays** — LCD and seven-segment displays show slot and floor information on site.

## Why ESP32

The ESP32 was selected because its built-in WiFi allows live parking data to be displayed on a web page without external modules.

| Feature | ESP32 | Arduino Uno |
|---|---|---|
| WiFi | Built-in | External module required |
| Bluetooth | Built-in | No |
| Processing speed | 240 MHz (dual-core) | 16 MHz |
| GPIO pins | More | Limited |
| IoT support | Excellent | Basic |
| Cost | Low | Moderate |

## System Components

- **ESP32** — controller and web server
- **LDR sensors** — vehicle detection
- **LCD + two 7-segment displays** — slot and floor indication
- **74LS193** — up/down counter
- **74LS85** — comparator (password verification)
- **Logic gates, LEDs, buzzer, gate actuator**

## Architecture & Data Flow

Sensor inputs and password logic feed into the ESP32, which acts as the system hub. The controller validates inputs, updates the local displays, and pushes real-time state to the hosted web page.

```
            ┌──────────────┐
LDR Sensors │              │  Local Displays (7-seg + LCD)
Keypad Input│   ESP32      │  Web Dashboard (real-time state)
   ───────► │  System Hub  │ ──────►
Update Logic│              │  Detection / Validation
            └──────────────┘
```

The circuit was validated in **Proteus**, with ESP32 firmware handling sensor polling, display updates, password logic, and the HTTP server.

## Web Monitoring

The ESP32 hosts a lightweight web page with real-time metrics:

- Live counts (IN / OUT)
- Per-floor availability
- Access attempt logs & alerts
- URL accessible on the local network via the ESP32 IP

## Getting Started

> Update the steps below to match your actual toolchain and wiring.

### Prerequisites

- ESP32 development board
- Arduino IDE (or PlatformIO) with the ESP32 board package installed
- LDR sensors, LCD, 7-segment displays, 74LS193, 74LS85, logic gates, buzzer, gate actuator
- (Optional) Proteus for circuit simulation

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/smart-parking-esp32.git
   cd smart-parking-esp32
   ```
2. Open the firmware in the Arduino IDE and install the ESP32 board package via Board Manager.
3. Set your WiFi credentials (`ssid` / `password`) in the firmware.
4. Select your ESP32 board and port, then upload.
5. Open the Serial Monitor to find the ESP32 IP address.
6. Open `http://<esp32-ip>/` in a browser on the same network to view the dashboard.

## Future Enhancements

- Integrate IR & ultrasonic sensors for higher reliability
- Add automatic payment and reservation features
- Build a mobile app for drivers and operator dashboards
- Scale to smart-city parking networks with analytics




---

*Built as a Digital Logic Design course project demonstrating digital logic, sequential circuits, ESP32 system design, and IoT-based web monitoring.*
