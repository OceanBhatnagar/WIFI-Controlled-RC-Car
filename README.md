<div align="center">

# WiFi-Controlled RC Car

**4-Wheel Differential-Drive RC Car Controlled Over Wi-Fi via a NodeMCU ESP8266 HTTP Server**

![Platform](https://img.shields.io/badge/Platform-NodeMCU%20ESP8266-1F4E79?style=for-the-badge&logo=espressif&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-Arduino%20IDE-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-HTTP%20over%20SoftAP-2E7D32?style=for-the-badge)
![Motor Driver](https://img.shields.io/badge/Motor%20Driver-Dual%20L298N-B71C1C?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-F9A825?style=for-the-badge)

[Overview](#overview) • [Hardware & Pinout](#hardware--pinout) • [Architecture & Protocol](#architecture--protocol) • [Setup & Flashing](#setup--flashing) • [Repository Structure](#repository-structure)

</div>

---

## Overview

This project implements a wireless, Wi-Fi-controlled 4WD RC car built around a **NodeMCU ESP8266** microcontroller and dual **L298N** H-bridge motor drivers. Developed as part of **Team i5 – IoT and Embedded Systems** (Intel OneAPI Student Club at USAR, GGSIPU), the vehicle hosts its own Wi-Fi Access Point (`WIFI_AP`) and runs an embedded HTTP server on port `80` to translate mobile app `State` query commands into differential drive, arc steering, and 10-step PWM speed control across four Johnson DC motors.

<div align="center">

<img src="Project%20Photograph/Project%20Photograph.jpg" alt="WiFi-Controlled RC Car Hardware Prototype" width="640" />

*Assembled 4-wheel MDF chassis showing the NodeMCU ESP8266 on a mini breadboard, dual L298N motor drivers, and 12V battery pack.*

</div>

---

## At-a-Glance Specifications

| Parameter | Specification |
| :--- | :--- |
| **Microcontroller** | NodeMCU ESP8266 |
| **Wi-Fi Mode** | SoftAP (`WiFi.mode(WIFI_AP)`, default SSID `"WIFI NAME"`) |
| **HTTP Server** | `ESP8266WebServer` listening on TCP port `80` |
| **Control Interface** | HTTP requests (`/` and fallback routes) with `?State=<cmd>` query parameter |
| **Motor Drivers** | 2x L298N dual H-bridge modules (Right & Left channels) |
| **Actuators** | 4x Johnson DC geared motors (4WD chassis) |
| **Power Source** | 1x 12V battery pack |
| **PWM Speed Range** | 10-bit ESP8266 `analogWrite` (`400`–`1023`, default `800`) |
| **Arc Turn Coefficient** | `speed_Coeff = 3` (reduces inner-side PWM to `speedCar / 3`) |
| **Serial Debug Baud** | `115200` bps |

---

## Architecture & Protocol

The NodeMCU initializes a local Wi-Fi SoftAP at boot and starts an HTTP server (`ESP8266WebServer` on port `80`). A mobile controller app connects directly to the ESP8266 access point and sends HTTP requests carrying the `State` query parameter (for example, `http://192.168.4.1/?State=F`). Both `/` and `onNotFound` route to `HTTP_handleRoot()`, which logs `State` over Serial and returns HTTP `200`, while `loop()` dispatches motor direction and PWM speed updates.

```mermaid
flowchart LR
    App["Mobile App (Wi-Fi Client)"] -- "HTTP GET /?State=cmd" --> AP["NodeMCU ESP8266 (SoftAP + Port 80)"]
    AP -- "Serial 115200 bps" --> Debug["Serial Monitor (AP IP & State)"]
    AP -- "IN_1 / IN_2 + PWM ENA (D5)" --> RightDriver["L298N Driver (Right Motors)"]
    AP -- "IN_3 / IN_4 + PWM ENB (D6)" --> LeftDriver["L298N Driver (Left Motors)"]
    Battery["12V Battery Pack"] --> RightDriver
    Battery --> LeftDriver
    RightDriver --> RightMotors["Right Johnson Motors"]
    LeftDriver --> LeftMotors["Left Johnson Motors"]
```

### Command Dispatch & Motion State Flow

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant ESP as NodeMCU ESP8266
    participant L298N as Dual L298N Drivers

    App->>ESP: Connect to SoftAP ("WIFI NAME")
    App->>ESP: HTTP Request with ?State=6
    ESP-->>App: HTTP 200 OK ("text/html")
    ESP->>ESP: Set speedCar = 820
    App->>ESP: HTTP Request with ?State=F
    ESP-->>App: HTTP 200 OK ("text/html")
    ESP->>L298N: IN_1=HIGH, IN_2=LOW, ENA=820 / IN_3=HIGH, IN_4=LOW, ENB=820
    App->>ESP: HTTP Request with ?State=I
    ESP->>L298N: Right ENA = speedCar / 3, Left ENB = speedCar (Forward-Right Arc)
    App->>ESP: HTTP Request with ?State=S
    ESP->>L298N: IN_1..IN_4=LOW, ENA=0, ENB=0 (Stop)
```

---

## Hardware & Pinout

### Bill of Materials

- **NodeMCU ESP8266** — Wi-Fi SoC and HTTP command parser (`Code/WIFICAR_APP2.ino`)
- **2x L298N Motor Drivers** — Dual H-bridge power stages driving left and right motor banks
- **4x Johnson Motors** — High-torque DC motors mounted on the four-wheel chassis
- **1x 12V Battery** — Main traction power supply
- **1x Mini Breadboard** — Signal distribution between NodeMCU GPIO pins and motor drivers
- **1x Car Chassis** — 4-wheel MDF platform

### NodeMCU GPIO to L298N Pin Mapping

Derived directly from `Code/WIFICAR_APP2.ino`:

| Firmware Macro | ESP8266 GPIO | NodeMCU Pin | L298N Signal | Function |
| :--- | :---: | :---: | :--- | :--- |
| `ENA` | `GPIO14` | `D5` | `ENA` | PWM speed control — Right motors |
| `ENB` | `GPIO12` | `D6` | `ENB` | PWM speed control — Left motors |
| `IN_1` | `GPIO15` | `D8` | `IN1` | Direction input 1 — Right motors |
| `IN_2` | `GPIO13` | `D7` | `IN2` | Direction input 2 — Right motors |
| `IN_3` | `GPIO2` | `D4` | `IN3` | Direction input 3 — Left motors |
| `IN_4` | `GPIO0` | `D3` | `IN4` | Direction input 4 — Left motors |

> [!NOTE]
> `GPIO15` (`D8`), `GPIO2` (`D4`), and `GPIO0` (`D3`) are ESP8266 boot-strapping pins. Ensure L298N inputs do not pull `D8` HIGH or `D3`/`D4` LOW during power-on reset/flashing, or temporarily disconnect motor driver jumpers if uploading fails.

### HTTP `State` Command Reference

#### Motion Commands

| `State` | Handler | Right Motors (`IN_1`, `IN_2`, `ENA`) | Left Motors (`IN_3`, `IN_4`, `ENB`) | Action |
| :---: | :--- | :--- | :--- | :--- |
| `F` | `goAhead()` | `HIGH`, `LOW`, `speedCar` | `HIGH`, `LOW`, `speedCar` | Drive forward |
| `B` | `goBack()` | `LOW`, `HIGH`, `speedCar` | `LOW`, `HIGH`, `speedCar` | Drive backward |
| `R` | `goRight()` | `HIGH`, `LOW`, `speedCar` | `LOW`, `HIGH`, `speedCar` | Rotate / pivot right |
| `L` | `goLeft()` | `LOW`, `HIGH`, `speedCar` | `HIGH`, `LOW`, `speedCar` | Rotate / pivot left |
| `I` | `goAheadRight()` | `HIGH`, `LOW`, `speedCar / 3` | `HIGH`, `LOW`, `speedCar` | Forward-right arc |
| `G` | `goAheadLeft()` | `HIGH`, `LOW`, `speedCar` | `HIGH`, `LOW`, `speedCar / 3` | Forward-left arc |
| `J` | `goBackRight()` | `LOW`, `HIGH`, `speedCar / 3` | `LOW`, `HIGH`, `speedCar` | Backward-right arc |
| `H` | `goBackLeft()` | `LOW`, `HIGH`, `speedCar` | `LOW`, `HIGH`, `speedCar / 3` | Backward-left arc |
| `S` | `stopRobot()` | `LOW`, `LOW`, `0` | `LOW`, `LOW`, `0` | Stop all motors |

#### Speed Commands

| `State` | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` | `8` | `9` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PWM Duty (`speedCar`)** | `400` | `470` | `540` | `610` | `680` | `750` | `820` | `890` | `960` | `1023` |

---

## Setup & Flashing

### Prerequisites

1. Install **Arduino IDE** with the **ESP8266 Board Package** (`esp8266` by ESP8266 Community).
2. Ensure the bundled ESP8266 libraries are available:
   - `ESP8266WiFi.h`
   - `WiFiClient.h`
   - `ESP8266WebServer.h`

### Build & Upload Steps

1. Open `Code/WIFICAR_APP2.ino` in the Arduino IDE.
2. Customize the SoftAP SSID in `Code/WIFICAR_APP2.ino` if desired:
   ```cpp
   const char* ssid = "WIFI NAME";
   ```
   *(Note: `WiFi.softAP(ssid)` currently starts an open access point without a password; pass a second password argument `WiFi.softAP(ssid, password)` before deploying in shared environments.)*
3. Select **Tools → Board → ESP8266 Boards → NodeMCU 1.0 (ESP-12E Module)** and choose the active **Port**.
4. Click **Upload** to flash the firmware.
5. Open the **Serial Monitor** at **`115200` baud** to confirm the SoftAP IP address (typically `192.168.4.1`).
6. Connect your mobile device to the ESP8266 Wi-Fi network and point your Wi-Fi RC controller app to the printed AP IP address on port `80` (sending `?State=F`, `B`, `L`, `R`, `I`, `G`, `J`, `H`, `0`–`9`, `S`).

---

## Repository Structure

```text
WIFI-Controlled-RC-Car/
├── Code/
│   └── WIFICAR_APP2.ino               # NodeMCU ESP8266 SoftAP + HTTP motor control firmware
├── Project Photograph/
│   └── Project Photograph.jpg         # Hardware assembly photograph
├── .gitignore                         # Arduino build, IDE, and OS ignore rules
├── LICENSE                            # MIT License
└── README.md                          # Project documentation
```

---

## Engineering Highlights & Roadmap

- **Zero-Router SoftAP Operation:** Operates independently in `WIFI_AP` mode without external Wi-Fi infrastructure.
- **Smooth Arc Turning:** Uses `speed_Coeff = 3` on `ENA`/`ENB` for diagonal commands (`I`, `G`, `J`, `H`) instead of abrupt stop-and-pivot turns.
- **10-Level Granular Throttle:** Maps single-character `0`–`9` commands linearly across `400`–`1023` PWM duty cycles to keep motors above stall torque.

### Planned Enhancements

- Add optional WPA2 passphrase configuration for `WiFi.softAP()`.
- Implement a watchdog/failsafe timeout in `loop()` to call `stopRobot()` if no command is received within a threshold window.
- Serve an embedded mobile-friendly HTML/JS control pad directly from `HTTP_handleRoot()` so any smartphone browser can drive the car without a separate app.

---

<div align="center">

Developed by **Ocean Bhatnagar** • Team i5 – IoT and Embedded Systems (Intel OneAPI Student Club, USAR, GGSIPU)

</div>
