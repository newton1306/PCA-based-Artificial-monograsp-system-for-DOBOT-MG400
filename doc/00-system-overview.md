# System Overview

> [Repository Home](../README.md) | [Next: Hardware Architecture](00-hardware-architecture.md)

The **v15 Auto-Pick System** is an autonomous pick-and-place architecture that combines 2D RGB computer vision, analytical grasp geometry (PCA and radial edge detection), and single-point Time-of-Flight LIDAR height sensing on a Dobot MG400 robot arm.

---

## Documentation Map

| # | Document | Scope |
| :-: | :--- | :--- |
| 1 | **System Overview** (this page) | High-level architecture, key specifications, timing summary |
| 2 | [Hardware Architecture](00-hardware-architecture.md) | Physical topology, Dobot MG400, ESP32 + TF-Luna + Servo pinout, power |
| 3 | [Data Flow](01-data-flow.md) | Data structures (`object`, `grasp`), Homography & angle transforms |
| 4 | [Computer Vision Pipeline](02-computer-vision-pipeline.md) | HSV thresholding, morphology, contour hierarchy, donut classification |
| 5 | [Grasp Planning](03-grasp-planning.md) | Solid PCA analysis, Donut radial method, fallback logic, scoring |
| 6 | [State Machine](04-state-machine.md) | `AutoPickStateMachine` states, transitions, stability checks |
| 7 | [Robot Control](05-robot-control.md) | `pick_v15()` 10-step motion sequence, Z calculation, gripper control |
| 8 | [Communication Protocol](06-communication-protocol.md) | Dobot TCP/IP (`:29999`) and ESP32 Serial (`115200`) command specs |
| 9 | [Calibration Guide](07-calibration.md) | 7-stage calibration workflow synced with `calibrate_for_v15.ipynb` |

---

## End-to-End Architecture

```mermaid
flowchart TB
    subgraph SENSING["1. Sensing"]
        CAM["USB Camera (640x480)"]
        LIDAR["TF-Luna LIDAR (ESP32)"]
    end

    subgraph VISION["2. Computer Vision"]
        SEG["HSV Thresholding & Morphology"]
        CONT["Contour Hierarchy & Donut Check"]
    end

    subgraph STATE["3. State Machine"]
        SM["IDLE -> DETECTED -> STABLE -> COUNTDOWN -> PICKING -> COOLDOWN"]
    end

    subgraph PLANNING["4. Grasp Planning"]
        PCA["PCA Grasp (Solid)"]
        RAD["Radial Edge Grasp (Donut)"]
    end

    subgraph EXECUTION["5. Execution"]
        TF["Homography + Angle Transform"]
        ZCALC["Adaptive Z Calculation"]
        ROBOT["Dobot MG400 + Servo Gripper"]
    end

    CAM --> SEG --> CONT
    CONT --> SM
    CONT --> PCA & RAD
    PCA & RAD --> TF
    LIDAR --> ZCALC
    SM -->|"Trigger Pick"| ROBOT
    TF --> ROBOT
    ZCALC --> ROBOT
```

---

## Key Specifications

| Subsystem | Specification |
| :--- | :--- |
| **Robot Arm** | Dobot MG400 (4-axis desktop, 440 mm reach, 750 g payload, +/-0.05 mm repeatability) |
| **Camera** | Overhead USB Webcam, 640x480 BGR |
| **Distance Sensor** | Benewake TF-Luna ToF LIDAR (UART2 @ 115200 baud, mm output) |
| **Gripper** | Dual-servo parallel gripper (`0-54 mm` opening, `22-96 deg`) |
| **Workspace Z Bounds** | `Z_FLOOR = -63 mm`, `Z_MEASURE = 120 mm`, `Z_SAFE = 150 mm` |
| **Operating Modes** | `AUTO` (default, hands-free) and `MANUAL` (toggle with `A` key) |

---

## Cycle Timing Summary

| Phase | Duration | Reference |
| :--- | :---: | :--- |
| Vision Frame Processing | ~15–25 ms/frame | [Computer Vision Pipeline](02-computer-vision-pipeline.md) |
| Stability Verification | 4.0 s | [State Machine](04-state-machine.md) |
| Pre-Pick Countdown | 3.0 s | [State Machine](04-state-machine.md) |
| Pick-and-Place Motion + LIDAR | ~25–32 s | [Robot Control](05-robot-control.md) |
| Post-Pick Cooldown | 3.0 s | [State Machine](04-state-machine.md) |

---

> [Repository Home](../README.md) | [Next: Hardware Architecture](00-hardware-architecture.md)
