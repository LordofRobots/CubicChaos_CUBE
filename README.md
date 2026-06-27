# CubicChaos Firmware System

## Overview
CubicChaos is a distributed game system built around two cooperating embedded programs:
- an **FMS controller** running on an ESP32
- one or more **smart cubes** running on ESP32-S3 hardware

The FMS manages the match, web UI, scoring, Wi-Fi access, and ESP-NOW coordination. Each cube senses its orientation, renders game feedback with LEDs and audio, and reports live status back to the FMS.

This repository is organized around those two firmware targets:
- [`FMS_2512280013`](C:/Users/daveb/Desktop/LoR%20Firmware/CubicChaos_CUBE/FMS_2512280013/README.md): central field controller firmware
- [`Cubes_2512280012`](C:/Users/daveb/Desktop/LoR%20Firmware/CubicChaos_CUBE/Cubes_2512280012/README.md): smart cube firmware

## System Architecture Diagram
```mermaid
flowchart LR
    Operator["Operator Browser"]
    WiFi["Field Wi-Fi\nSSID: minibot_fms"]
    FMS["FMS Controller\nESP32"]
    UI["Web UI + API + SSE"]
    Engine["Match Engine\nTimeline + Scoring"]
    Radio["ESP-NOW Scheduler\nPairing + Polling + Commands"]
    Cube1["Cube A\nESP32-S3"]
    Cube2["Cube B\nESP32-S3"]
    CubeN["Cube N\nESP32-S3"]
    Sense["IMU Face Detection"]
    Render["LED + Audio Feedback"]

    Operator --> UI
    WiFi --> FMS
    FMS --> UI
    FMS --> Engine
    FMS --> Radio
    Radio --> Cube1
    Radio --> Cube2
    Radio --> CubeN
    Cube1 --> Sense
    Cube1 --> Render
    Cube2 --> Sense
    Cube2 --> Render
    CubeN --> Sense
    CubeN --> Render
```

## System Goals
The project is designed to turn physical cubes into active game objects that can:
- detect which face is up
- know whether they are stable or moving
- pair automatically with the correct field controller
- react instantly to game state changes
- contribute directly to live scoring and operator feedback

## High-Level Architecture
### FMS controller
The FMS is the system hub. It:
- joins the field Wi-Fi network
- accepts and tracks cube pair requests
- polls cubes over ESP-NOW
- sends per-cube command packets
- runs the match timeline and scoring logic
- hosts the browser-based control and diagnostics pages

### Smart cubes
Each cube is a self-contained game device. It:
- reads an MPU6050 IMU to determine face orientation
- drives 18 WS2812 LEDs across 6 faces
- plays identify tones through a piezo
- exchanges telemetry and commands with the FMS
- applies visual behavior that matches current game state

## Communication Model
The system uses protocol version `5` over **ESP-NOW**.

Main packet types:
- `MSG_PAIR_REQ`: cube asks to join an FMS
- `MSG_PAIR_ACK`: FMS confirms pairing and channel
- `MSG_POLL`: FMS asks a cube for fresh status
- `MSG_STATUS`: cube replies with face, stability, and uptime
- `MSG_CMD`: FMS sends system state, color, and optional identify beep

Typical runtime flow:
1. FMS boots and joins Wi-Fi.
2. Cube boots and determines its preferred FMS from startup orientation.
3. Cube repeatedly broadcasts pair requests until accepted.
4. FMS registers the cube as an ESP-NOW peer.
5. FMS polls each connected cube in a fast event-driven loop.
6. Cube returns telemetry.
7. FMS updates score, UI, health state, and outbound commands.

## Match States
Both firmwares share the same state model:
- `SYS_STANDBY`
- `SYS_GAME_START`
- `SYS_IN_GAME`
- `SYS_TIME_GATE`
- `SYS_END_GAME`
- `SYS_RESET`

These states drive:
- cube LED patterns
- cube audio behavior
- match timing
- alliance color assignment
- scoring and operator display

## Major Features By Firmware
### FMS firmware
Major capabilities in the FMS code:
- robust Wi-Fi station connection and reconnect logic
- mDNS hostname publishing for easy browser access
- support for up to 16 cubes
- event-driven polling scheduler with timeout tracking
- live snapshot generation for browser clients
- web pages for scoreboard, control, and diagnostics
- score calculation based on cube color assignments
- onboard sound and diagnostic LED feedback

### Cube firmware
Major capabilities in the cube code:
- IMU-based face detection with stability thresholding
- startup face selection of preferred FMS
- robust ESP-NOW pairing and link-loss recovery
- ISR-safe packet queueing for radio traffic
- rich LED animations for each system state
- identify beeps and disconnect indication
- endgame visual overlay behavior

## Hardware Summary
### FMS hardware
- ESP32
- Wi-Fi station connection
- piezo output
- diagnostic LED ring
- FMS ID select input

### Cube hardware
- ESP32-S3
- MPU6050 IMU
- 18 WS2812 LEDs
- piezo output

## Build and Upload Notes
Typical board profiles used during testing:
- FMS: `ESP32 Dev Module`
- Cube: `ESP32-S3` board profile

The exact upload port depends on the connected hardware. During current bring-up:
- FMS was flashed successfully to `COM4`
- Cube was flashed successfully to `COM5`

## Where To Start
If you are new to the project, read in this order:
1. [`FMS_2512280013/README.md`](C:/Users/daveb/Desktop/LoR%20Firmware/CubicChaos_CUBE/FMS_2512280013/README.md) to understand match control and scoring.
2. [`Cubes_2512280012/README.md`](C:/Users/daveb/Desktop/LoR%20Firmware/CubicChaos_CUBE/Cubes_2512280012/README.md) to understand cube sensing, pairing, and rendering.

Together, these two sketches form the complete CubicChaos field system.
