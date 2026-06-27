# CubicChaos Cube Firmware

## Overview
This firmware runs on a CubicChaos smart cube built around an **ESP32-S3**. The cube is an active game element: it senses which face is up, determines whether it is stable, renders the current game state with LEDs, plays identify tones, and exchanges live telemetry with the Field Management System (FMS) over ESP-NOW.

The sketch is structured around five major subsystems:
- IMU sensing and face detection
- LED rendering and game-state visuals
- identify audio generation
- ESP-NOW pairing and link management
- top-level application orchestration

## Cube Architecture Diagram
```mermaid
flowchart TD
    Loop["CubeApp loop()"]
    Link["EspNowLink\nPairing + Poll Response + Commands"]
    Queue["RxQueue\nISR-safe packet buffer"]
    IMU["ImuManager\nMPU6050 sampling + face detect"]
    LEDs["LedManager\n18-pixel renderer"]
    Sound["IdentifySound\nLEDC beeps"]
    State["Current command state\nsysState + color"]
    FMS["FMS over ESP-NOW"]

    FMS --> Queue
    Queue --> Link
    Link --> State
    IMU --> Loop
    Link --> Loop
    State --> LEDs
    IMU --> LEDs
    Loop --> Link
    Loop --> IMU
    Loop --> Sound
    Loop --> LEDs
```

## Hardware Used By This Firmware
### Pin map
- `SCL_PIN = 1`
- `SDA_PIN = 2`
- `MPU_INT_PIN = 3`
- `PIEZO_PIN = 4`
- `LED_PIN = 5`

### Per-cube hardware
- ESP32-S3
- MPU6050 IMU on I2C
- 18 addressable LEDs
- piezo speaker

### LED layout
- `NUM_FACES = 6`
- `FACE_LEDS = 3`
- `NUM_LEDS = 18`

Each face has three LEDs, which lets the firmware show different patterns for white, level 1, level 2, flashing unstable states, and endgame overlays.

## Shared Protocol And State Model
The cube speaks protocol version `5` and understands the same game states as the FMS:
- `SYS_STANDBY`
- `SYS_GAME_START`
- `SYS_IN_GAME`
- `SYS_TIME_GATE`
- `SYS_END_GAME`
- `SYS_RESET`

Packet types handled by the cube:
- `MSG_PAIR_REQ`
- `MSG_PAIR_ACK`
- `MSG_POLL`
- `MSG_STATUS`
- `MSG_CMD`

## Code Walkthrough
### 1. Receive queue and radio safety
The `RxQueue` class is an ISR-safe ring buffer for inbound ESP-NOW packets.

Why it matters:
- the ESP-NOW receive callback stays short and safe
- packet parsing is deferred to normal runtime code
- queue drops can be counted for debugging if traffic gets too heavy

Major behavior:
- `push_isr()` stores packets from the receive callback
- `pop()` hands packets to the main link layer during `loop()`

### 2. Identify sound output
`LedcToneOut` and `IdentifySound` manage the piezo output.

Major features:
- supports the ESP32 Arduino 2.x and 3.x LEDC API shapes
- plays short 3000 Hz identify beeps
- schedules a short repeating identify pattern without blocking the main loop

Operator-visible effect:
- when the FMS sends an identify command, the cube emits a sequence of quick beeps to help locate it physically

### 3. IMU sensing and face detection
`ImuManager` owns the MPU6050 setup and orientation logic.

Major features:
- configures the MPU6050 over I2C
- uses the IMU interrupt line when data-ready events arrive
- falls back to timed reads if needed
- averages multiple acceleration samples
- normalizes the acceleration vector and chooses the dominant axis as the active face
- marks the cube stable only when the face is comfortably within the threshold

Important runtime behavior:
- `primeFace()` samples orientation on boot before pairing
- `detectFace20_()` picks the best face and updates `stable20_`
- `decideDesiredFmsByStartupFace()` uses the startup face to choose which FMS the cube should seek

This means the cube can be physically oriented at power-up to choose between field controllers without reflashing.

### 4. LED rendering system
`LedManager` is responsible for all visual behavior.

Major features:
- drives the 18-pixel layout with FastLED
- renders patterns by face rather than by raw strip index
- updates at high rate while avoiding unnecessary `show()` calls
- preserves entry state for the endgame effect
- overlays disconnect and identify states on top of game visuals

Major visible behaviors by state:
- `SYS_STANDBY`: two-pixel roaming rainbow pattern across opposite positions
- `SYS_GAME_START`: solid green
- `SYS_IN_GAME`:
  - white cubes show two lit pixels per face with center off
  - alliance cubes show level-based patterns
  - unstable cubes flash their current pattern instead of showing it continuously
- `SYS_TIME_GATE`:
  - brief rainbow burst when entering the gate
  - then normal team/level rendering
- `SYS_END_GAME`:
  - first 2 seconds solid red
  - then red moving overlay on top of the saved entry display
- `SYS_RESET`: solid purple
- disconnected link: red center LED overlay on every face
- identify active: flashing green/purple override

This section is the main place to edit if you want to change how the cube looks during play.

### 5. ESP-NOW link and pairing
`EspNowLink` handles all wireless coordination with the FMS.

Major features:
- starts in station mode on a default channel
- broadcasts `MSG_PAIR_REQ` packets until a matching FMS answers
- accepts `MSG_PAIR_ACK` only when the nonce and desired FMS match
- rebuilds ESP-NOW peers when the FMS assigns the channel
- tracks link freshness with `lastFmsMs_`
- falls back to pairing mode if the link stays lost too long
- replies to polls with a status packet containing face, stability, and uptime
- receives color and system-state commands from the FMS

Typical flow:
1. Cube boots.
2. Startup face selects desired FMS.
3. Pair requests are broadcast with retry backoff.
4. Matching FMS responds and the cube stores its MAC and channel.
5. FMS sends `MSG_POLL`.
6. Cube responds with `MSG_STATUS`.
7. FMS sends `MSG_CMD` updates that drive LEDs and identify audio.

### 6. Top-level application loop
`CubeApp` ties everything together.

`begin()`:
- starts serial logging
- initializes sound, LEDs, IMU, and link layer
- primes the startup face
- sets the desired FMS from that face

`loop()`:
- services ESP-NOW traffic
- consumes identify triggers
- updates the IMU
- updates identify sound timing
- copies the latest FMS command state
- tracks time-gate entry timing
- decides whether the FMS link is alive
- renders LEDs accordingly
- prints periodic debug status when `CUBE_DEBUG` is enabled

## Major Features Summary
### Autonomous startup and field selection
The cube decides which FMS to seek based on its startup face. This gives you a simple physical way to choose the field side or controller target.

### Poll-driven telemetry
The cube does not spam status continuously. It answers FMS polls with a compact status packet, which keeps radio traffic predictable and low-latency.

### Stability-aware visuals
When the cube is unstable during gameplay, patterns flash instead of remaining solid. That gives players and operators immediate feedback that the cube is moving or not settled yet.

### Link-loss resilience
If the cube stops hearing the FMS for too long, it drops pairing state and returns to pairing mode automatically.

### Endgame display logic
The firmware saves the cube's entry state when `SYS_END_GAME` begins, then layers a moving red effect on top of that state after the initial red hold. This gives a more informative and dramatic endgame appearance.

## Debugging Notes
- `CUBE_DEBUG` enables periodic serial logging
- `rxq_.drops()` can reveal packet pressure on the receive queue
- `lastFmsMs()` and `linkedNow()` help explain disconnect behavior
- identify sound is triggered by `beep_hz == 3000` in an incoming command packet

## Build Notes
This sketch was compiled and validated with an ESP32-S3 target.

Typical board selection:
- Arduino IDE / CLI target: `esp32:esp32:esp32s3`

## Relationship To The FMS
This firmware depends on the FMS for:
- pairing approval
- match state
- alliance color assignment
- identify requests

The cube owns sensing and local rendering, but the FMS remains the source of truth for game flow.
