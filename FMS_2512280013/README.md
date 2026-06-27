# CubicChaos Field Management System (FMS)

## Overview
This firmware runs on the **ESP32-based field controller** for CubicChaos. It is the central authority for match timing, cube coordination, scoring, operator control, diagnostics, and browser-based monitoring.

The FMS sketch brings together these major responsibilities:
- robust Wi-Fi connectivity
- ESP-NOW pairing and cube polling
- game-state and timeline control
- score calculation from cube state
- browser UI hosting and live updates
- onboard sound and diagnostic LED feedback

## FMS Architecture Diagram
```mermaid
flowchart TB
    Browser["Operator Browser"]

    subgraph Network["Network Layer"]
        WiFi["Wi-Fi + mDNS"]
        Web["AsyncWebServer\nPages + API + SSE"]
    end

    subgraph Control["Control Layer"]
        Engine["Game Engine\nTimeline + Score + State"]
        Snapshot["Snapshot Builders\nJSON + Diag + Wi-Fi"]
    end

    subgraph Device["Device Coordination Layer"]
        Comms["ESP-NOW Comms\nPairing + Polling + Commands"]
        Peers["Peer Table\nHealth + Presence + Color"]
    end

    subgraph LocalIO["Local Feedback"]
        Sound["FmsSoundSystemLEDC"]
        Diag["DiagLedSystem"]
    end

    Cubes["Connected Cubes"]

    Browser --> Web
    WiFi --> Web
    WiFi --> Comms
    Web --> Snapshot
    Snapshot --> Engine
    Engine --> Comms
    Comms --> Peers
    Peers --> Snapshot
    Comms --> Cubes
    Engine --> Sound
    Engine --> Diag
```

## Interface Screenshots
Representative screenshots of the FMS web interface are included below. These images use realistic example field data so the layout and operator workflow are easy to understand even when hardware is offline.

### Scoreboard view
![FMS scoreboard](assets/fms-scoreboard.png)

The scoreboard page is the fast readout for match time, alliance scores, current FMS ID, connected cube count, and a direct link to the control page.

### Control view
![FMS control page](assets/fms-control.png)

The control page is the main operator surface during a match. It combines:
- live orange and blue scores
- the match timer and current state
- large `START` and `STOP` controls
- compact per-cube health cards with identify buttons

### Diagnostics view
![FMS diagnostics page](assets/fms-diagnostics.png)

The diagnostics page is the detailed technical view. It exposes Wi-Fi status, ESPNOW channel context, freshness of live data feeds, and a full cube table for troubleshooting.

## User Guide
This section is written for the person running the field during setup, test, or live operation.

### 1. Power on the FMS
Before opening the UI:
- power the FMS controller
- make sure the `FMS_SEL_PIN` boot input is in the intended position for FMS ID 1 or FMS ID 2
- allow the controller to join the `minibot_fms` Wi-Fi network

Once booted, the firmware will:
- play a startup sound
- light the local diagnostic LEDs
- connect to Wi-Fi
- start mDNS and the web server
- begin accepting cube pair requests over ESP-NOW

### 2. Open the web interface
You can reach the FMS from a browser using either:
- the scoreboard page at `/`
- the control page at `/control`
- the diagnostics page at `/diag`

Typical hostnames:
- `http://cubic-fms-1.local/`
- `http://cubic-fms-2.local/`

If mDNS is not available on the client device, use the IP shown by the FMS serial output or the local display workflow.

### 3. Verify system readiness
Before starting a match, confirm the following on the control or diagnostics page:
- the FMS ID matches the intended field side
- the controller has a valid IP address
- the connected cube count looks correct
- cube cards or rows show healthy communication where expected
- the current state is `standby` or `reset`

The diagnostics page is especially useful here because it shows:
- Wi-Fi connection health
- current ESPNOW channel
- snapshot freshness
- per-cube health, uptime, protocol version, face, and color state

### 4. Start a match
From the control page:
- press `START`

What happens next:
- the match timeline begins
- the FMS transitions through `game start` into `in game`
- cubes start receiving updated system-state and color commands
- the scoreboard begins counting down from 90 seconds
- scores update as cube state changes are processed

### 5. Watch the scoreboard during play
The scoreboard page is designed to be the easiest page to leave visible to players or field staff.

During a live match it shows:
- remaining time
- orange alliance score
- blue alliance score
- current state
- connected cube count
- FMS ID and control-page link

This is the best page for at-a-glance field awareness.

### 6. Use the control page for active operations
The control page is the main live operations surface.

Use it to:
- confirm current score and state
- watch compact cube cards for health and presence
- identify a specific cube by pressing its `IDENTIFY` button
- access `/diag` quickly when something looks wrong

When you press `IDENTIFY` for a cube:
- the FMS sends an identify beep command
- the cube plays its audible locate pattern
- the UI marks the cube as identified briefly

### 7. Use the diagnostics page for troubleshooting
Open `/diag` when you need deeper information than the control page provides.

It is most useful for:
- checking whether Wi-Fi is connected and has a valid IP
- confirming the active channel seen by the FMS
- verifying SSE/snapshot freshness
- comparing cube health across the full table
- checking protocol versions and uptime trends
- reading raw `/api/diag` text and raw `/api/state` JSON

Use this page first when:
- a cube is missing
- scores are not changing as expected
- the web UI looks stale
- Wi-Fi or ESPNOW behavior seems inconsistent

### 8. Stop or reset the field
From the control page:
- press `STOP`

That triggers the reset path and returns the field toward a clean state for the next run. In practice this is the normal way to end a test cycle, clear temporary game state, and prepare for another match.

### 9. Recommended operator workflow
A simple field-side workflow is:
1. Boot the FMS and confirm the correct FMS ID.
2. Power the cubes and wait for pairing.
3. Open `/control` and `/diag` on an operator device.
4. Confirm cube count and health.
5. Start the match.
6. Watch `/` or `/control` during play.
7. Use `IDENTIFY` or `/diag` if troubleshooting is needed.
8. Press `STOP` at the end of the run.
## Hardware Used By This Firmware
### Main pins
- `SOUND_PIN = 32`
- `DIAG_LED_PIN = 33`
- `FMS_SEL_PIN = 36`

### Attached hardware
- ESP32
- piezo or buzzer on the sound pin
- 4-pixel diagnostic LED ring/strip
- boot-time FMS select input on GPIO 36

### FMS identity selection
`GPIO 36` is sampled at boot to choose the active FMS identity.

Current behavior:
- one switch state selects FMS ID 1
- the other selects FMS ID 2
- if the state changes after boot, the controller reboots to avoid running with the wrong identity

This allows the same firmware image to support more than one field identity.

## Shared Protocol And State Model
The FMS speaks protocol version `5` and controls these system states:
- `SYS_STANDBY`
- `SYS_GAME_START`
- `SYS_IN_GAME`
- `SYS_TIME_GATE`
- `SYS_END_GAME`
- `SYS_RESET`

Packet types used by the FMS:
- `MSG_PAIR_REQ`
- `MSG_PAIR_ACK`
- `MSG_POLL`
- `MSG_STATUS`
- `MSG_CMD`

## Code Walkthrough
### 1. Wi-Fi bring-up and recovery
The first major responsibility is normal network access.

Important functions:
- `connectWiFiRobust_()`
- `ipIsValid_()`
- `resyncEspNowChannelAndPeers_()`

Major behavior:
- connects in station mode to the configured SSID
- retries several times before giving up
- rejects a "connected" state if the IP address is still invalid
- caches the assigned IP string for the UI
- reinitializes ESP-NOW peers if Wi-Fi reconnects or the channel changes
- restarts the device if recovery fails repeatedly

This keeps the controller reachable and keeps radio coordination aligned with the current Wi-Fi channel.

### 2. Peer tracking and cube health
The `Peer` structure is the heart of cube tracking.

For each cube, the FMS records:
- MAC address and formatted ID
- latest face and stability state
- uptime reported by the cube
- current game color assignment
- poll sequence and slot state
- rolling health history across the last 20 results
- presence timing
- identify status
- last protocol version seen

Supporting helpers such as `recordResult_()`, `goodCount20_()`, `healthName_()`, and `shouldRemovePeer_()` turn that raw data into useful health and cleanup decisions.

Why it matters:
- operators can tell whether a cube is present and healthy
- long-dead peers can be removed automatically
- diagnostics can distinguish healthy, marginal, and failing links

### 3. ESP-NOW pairing and polling
The FMS owns the network schedule.

Important functions:
- `onRecv()`
- `sendPairAck_()`
- `sendPoll_()`
- `sendCmdRaw_()`
- `commsTickFast_()`

Major behavior:
- accepts pair requests only for the currently selected FMS ID
- registers cubes as ESP-NOW peers on the active channel
- polls cubes one at a time in a round-robin scheduler
- expects a matching `MSG_STATUS` response for the active poll sequence
- closes a slot quickly on success or after timeout on failure
- sends normal command packets shortly after polling
- tracks success/failure history per cube

This event-driven scheduler is one of the most important parts of the firmware because it keeps status collection deterministic without blocking the main loop.

### 4. Game-state and scoring engine
The `GameState` structure and timeline helpers manage match flow.

Important functions:
- `enterStandby()`
- `enterStart()`
- `enterInGame()`
- `enterTimeGate()`
- `enterEndGame()`
- `enterReset()`
- `timelineTick()`
- `processFaceChange()`
- `tallyGateScores()`

Major behavior:
- tracks whether the match is running
- measures elapsed match time up to 90 seconds
- alternates the next white cube assignment between blue and orange
- upgrades a cube to level 2 when it changes away from its prior alliance state
- tallies gate scores at timed milestones
- transitions automatically through the match timeline

Scoring model in practice:
- white cubes start unclaimed
- the first valid face-change event during `SYS_IN_GAME` assigns a cube to blue or orange, alternating by pull order
- later face changes can move that cube to the opposite alliance at level 2
- timed score gates count how many cubes currently belong to blue level 1, blue level 2, orange level 1, and orange level 2

This is the main logic to inspect if you want to change game rules.

### 5. Snapshot building and browser data
The FMS continuously builds a compact JSON view of field state.

Important functions:
- `buildSnapshot()`
- `snapshotPtr()`
- `buildDiagText_()`
- `buildWifiJson_()`

Major behavior:
- stores the latest field snapshot in a double-buffered JSON structure
- exposes score, timer, cube count, cube health, protocol info, and state labels
- publishes operator-facing text diagnostics and Wi-Fi diagnostics
- feeds both polling endpoints and the live event stream

This section is what makes the web UI feel immediate and authoritative.

### 6. Web UI and HTTP endpoints
The sketch contains embedded HTML for the main views and serves them through `AsyncWebServer`.

Important objects:
- `server`
- `events`
- `VIEW_HTML`
- `CTRL_HTML`
- `DIAG_HTML`
- `setupWeb()`

Major capabilities:
- scoreboard page at `/`
- control page at `/control`
- diagnostics page at `/diag`
- JSON state endpoint at `/api/state`
- plain-text diagnostics at `/api/diag`
- Wi-Fi diagnostics at `/api/wifi`
- match control actions at `/api/start` and `/api/reset`
- per-cube identify trigger at `/api/identify`
- live Server-Sent Events stream at `/events`

The pages update from the live snapshot so operators can watch score and cube status in real time without refreshing.

### 7. Sound system
`FmsSoundSystemLEDC` provides non-blocking audio cues.

Major features:
- startup sound when the FMS boots
- tone sequences for time-gate and reset transitions
- countdown beeps during the last 10 seconds of in-game time
- LEDC support adapted to modern ESP32 Arduino cores

These cues make it easier to operate the field without staring only at the screen.

### 8. Diagnostic LED system
`DiagLedSystem` drives the four FMS diagnostic LEDs.

Major behaviors:
- boot hold indication
- Wi-Fi disconnected chase pattern
- standby breathing effect
- game start chase
- in-game rainbow
- time-gate white
- endgame red hold followed by red chase
- red overlay if fewer than the expected number of cubes are connected

This gives at-a-glance information even without opening the browser UI.

### 9. Main loop orchestration
The `loop()` function keeps the whole controller responsive.

It repeatedly:
- applies any queued start/reset request from the web layer
- watches the FMS ID switch for changes
- updates pending identify bursts
- updates diagnostic LEDs
- advances the match timeline
- services the sound system
- runs fast cube communications
- refreshes snapshots and pushes SSE updates
- monitors Wi-Fi health and reconnects if needed
- emits final countdown beeps during the last 10 seconds of a match

## Major Features Summary
### Supports up to 16 cubes
The peer table and round-robin scheduler are sized for `MAX_CUBES = 16`.

### Event-driven radio timing
The FMS does not use a slow blocking poll loop. It starts the next poll slot quickly after the previous slot succeeds or times out.

### Integrated operator UI
The same firmware that runs game logic also serves the scoreboard, control page, and diagnostics pages directly from the ESP32.

### Health-aware cube management
Each cube has rolling communication history so the UI can distinguish green, yellow, and red health states instead of showing only connected/disconnected.

### Automatic Wi-Fi recovery
If the Wi-Fi link drops or the IP becomes invalid, the firmware reconnects and rebuilds the peer/channel state.

## Access And Operation
### Wi-Fi settings
The FMS connects to:
- SSID: `minibot_fms`

### mDNS hostnames
The active hostname depends on the selected FMS ID:
- FMS 1: `cubic-fms-1.local`
- FMS 2: `cubic-fms-2.local`

### Main operator endpoints
- `/`: scoreboard view
- `/control`: operator control page
- `/diag`: diagnostics page

### API endpoints
- `/api/state`
- `/api/diag`
- `/api/wifi`
- `/api/start`
- `/api/reset`
- `/api/identify?i=<index>`
- `/events`

## Build Notes
This sketch was compiled and validated with the plain ESP32 target.

Typical board selection:
- Arduino IDE: `ESP32 Dev Module`
- CLI target: `esp32:esp32:esp32`

## Relationship To The Cube Firmware
The FMS is the source of truth for:
- match timing
- alliance assignment
- score calculation
- identify commands
- operator interface

The cubes contribute sensing and presentation, but the FMS coordinates the system as a whole.


