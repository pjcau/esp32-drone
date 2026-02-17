# CLAUDE.md — ESP32 Drone Project

## Project Overview

This project aims to build a **DIY quadcopter drone powered by an ESP32 microcontroller**, targeting a total component cost under $15. The drone is controlled via a smartphone app over Wi-Fi and uses an MPU6050 IMU for flight stabilization.

**Current Status:** Research & information gathering phase. No code or hardware has been produced yet.

## Project Scope

- Build a functional, low-cost quadcopter using off-the-shelf components
- Use **ESP32-WROOM-32** as the flight controller (handles PID loop, sensor reading, Wi-Fi communication)
- Use **MPU6050** for gyroscope and accelerometer data
- Drive 4 brushed coreless motors directly via **SI2302DS MOSFETs** (no ESC modules)
- Control the drone from a smartphone app connected over Wi-Fi
- Use a **custom PCB** that doubles as the drone's structural frame

## Tech Stack

- **Microcontroller:** ESP32-WROOM-32
- **IMU Sensor:** MPU6050 (I2C — GPIO21 SDA, GPIO22 SCL)
- **Firmware:** Based on [espressif/esp-drone](https://github.com/espressif/esp-drone) (ESP-IDF framework)
- **PCB Design:** EasyEDA Pro
- **Flashing Tool:** ESP Launchpad (web-based)
- **Language:** C (ESP-IDF) — may include Arduino framework code depending on firmware choice

## Key Design Decisions

1. **No ESCs** — Motors are driven directly by N-channel MOSFETs to save cost and weight
2. **Custom PCB as frame** — Reduces weight vs. using separate modules wired together on a generic frame
3. **Smartphone as transmitter** — Eliminates the need for a dedicated RC transmitter/receiver pair
4. **MPU6050 at PCB center** — Placed at the exact center of the board for optimal stabilization

## Reference Materials

| Resource                 | Link                                                             |
| ------------------------ | ---------------------------------------------------------------- |
| YouTube build tutorial   | https://www.youtube.com/watch?v=X3m5shEr6eY                      |
| Written guide (ESC Labs) | https://www.esclabs.in/how-to-make-a-cheap-esp32-drone-under-15/ |
| Schematic + BOM (GitHub) | https://github.com/EDISON-SCIENCE-CORNER/ESP32-DRONE             |
| ESP-Drone firmware       | https://github.com/espressif/esp-drone                           |
| ESP Launchpad flasher    | https://espressif.github.io/esp-launchpad/                       |

## Repository Structure (Planned)

```
esp32-drone/
├── README.md              # Project overview and build guide
├── CLAUDE.md              # This file — AI assistant context
├── docs/                  # Research notes, datasheets, images
├── hardware/
│   ├── schematic/         # Circuit diagrams
│   ├── pcb/               # Gerber files, EasyEDA project
│   └── bom/               # Bill of materials
├── firmware/              # ESP32 flight controller code
│   ├── main/
│   └── components/
└── app/                   # Smartphone controller app (if customized)
```

## Conventions

- All documentation and code comments are written in **English**
- Hardware schematics should be exported as both PDF and native EasyEDA format
- Firmware follows ESP-IDF project structure conventions
- Commit messages in English, using conventional commits format

## Important Notes for AI Assistants

- This project is in its **early research phase** — no firmware or PCB files exist yet
- When generating code, target **ESP-IDF framework** (C language) unless otherwise specified
- Motor control uses **PWM via MOSFETs**, not traditional ESC protocols
- The drone has **4 brushed motors** (not brushless), arranged in standard quadcopter X configuration
- Battery must be **3.7V Li-Po with at least 25C discharge rating** — this is critical for flight
- The **55mm propellers** yielded the best results in reference builds
- PID tuning will need to be done empirically after the first build
