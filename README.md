# Fire Fighter Robot — Autonomous Fire Detection & Suppression

> An autonomous robot capable of detecting and extinguishing fires using sensor-based navigation and real-time response.

---

## Overview

The **Fire Fighter Robot** is an autonomous ground robot designed to detect fire sources and deploy a suppression response without human intervention. It uses a combination of flame sensors, temperature sensors, and autonomous navigation to locate and extinguish fires.

---

## Features

- **Autonomous fire detection** — multi-sensor array for reliable flame identification
- **Real-time navigation** — obstacle avoidance while moving toward fire source
- **Suppression mechanism** — automated pump/fan activation upon fire confirmation
- **Fail-safe design** — stops operation if no fire detected within defined range

---

## System Architecture

```
Fire Fighter Robot
├── Sensing Layer
│   ├── Flame Sensor (IR)       → detects fire direction
│   ├── Temperature Sensor      → confirms heat source
│   └── Ultrasonic Sensors      → obstacle avoidance
│
├── Decision Layer
│   └── Microcontroller (Arduino) → sensor fusion + control logic
│
└── Actuation Layer
    ├── DC Motors + L298N       → differential drive
    └── Pump / Fan Module       → fire suppression
```

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Controller | Arduino |
| Sensing | IR Flame sensor, DHT, Ultrasonic |
| Motor Driver | L298N H-Bridge |
| Language | C (Arduino) |
| Power | LiPo battery pack |

---

## Control Logic

```
Loop:
  Read flame sensors (Left / Center / Right)
  IF flame detected:
    Navigate toward flame source
    IF distance < threshold:
      Activate suppression pump
      Stop motors
  ELSE:
    Scan environment (rotate)
```

---

## Documentation

📊 **[Project Presentation](fire%20figther%20presentation.pdf)**

---

## Academic Context

Developed at **ENICarthage** — Mechatronics Engineering Program
