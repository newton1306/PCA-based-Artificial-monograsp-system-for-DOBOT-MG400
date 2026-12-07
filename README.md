# PCA-Based Artificial Monograsp System for Dobot MG400

Autonomous vision-guided pick-and-place system combining **2D RGB Computer Vision (HSV + Morphology + PCA/Radial Grasp Planning)**, **TF-Luna Time-of-Flight LIDAR height sensing**, and a **Dobot MG400** 4-axis robot arm with an ESP32-controlled servo gripper.

[![Release](https://img.shields.io/github/v/release/newton1306/PCA-based-Artificial-monograsp-system-for-DOBOT-MG400?label=Release&color=blue)](https://github.com/newton1306/PCA-based-Artificial-monograsp-system-for-DOBOT-MG400/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Robot](https://img.shields.io/badge/Robot-Dobot%20MG400-informational)](https://www.dobot-robots.com/products/desktop-four-axis/mg400.html)
[![Vision](https://img.shields.io/badge/Vision-OpenCV%20%2B%20PCA-success)](doc/02-computer-vision-pipeline.md)
[![Sensor](https://img.shields.io/badge/Sensor-TF--Luna%20LIDAR-orange)](doc/00-hardware-architecture.md)
[![MCU](https://img.shields.io/badge/Controller-ESP32%20UART%2FPWM-lightgrey)](esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino)

<p align="center">
  <img width="720" alt="Dobot MG400 PCA Monograsp System Overview" src="https://github.com/user-attachments/assets/feadc646-2681-4ef3-b11b-fa096047162a" />
</p>

## Demo

https://github.com/user-attachments/assets/179da8aa-e3a6-4142-b3bb-b2f6fadb9ea3

> [!NOTE]
> The execution speed in the demonstration video is **intentionally slowed down** with inter-command delays for testing and safety validation. It does not represent the algorithmic latency or the mechanical speed limit of the Dobot MG400.

---

## Table of Contents

- [Demo](#demo)
- [Overview](#overview)
- [Grasp Intelligence](#grasp-intelligence)
- [Hardware Stack](#hardware-stack)
- [Repository Structure](#repository-structure)
- [Quick Start](#quick-start)
- [Troubleshooting](#troubleshooting)
- [Documentation Hub](#documentation-hub)
- [License](#license)

---

## Overview

Instead of relying on heavy deep-learning grasp or monocular depth models that degrade under changing lighting and camera angles, this system uses deterministic geometry and real physical distance sensing:

- **Universal Geometry Handling:** Automatically distinguishes **solid objects** from **donut/ring objects** (with inner holes) and applies a dedicated grasp strategy for each.
- **Fast, Deterministic Vision:** Uses HSV saturation/darkness thresholding, morphology, and `RETR_CCOMP` contour hierarchy without requiring YOLO or GPU inference (~15–25 ms per frame).
- **Real Millimeter Z-Sensing:** Uses a gripper-mounted **Benewake TF-Luna LIDAR** (100-sample median) for lighting-independent Z-height estimation.
- **Collision-Safe Motion:** Approaches and lifts vertically through a safe clearance plane (`Z_SAFE = 150 mm`) before descending to the computed grasp depth.
- **Hands-Free State Machine:** Runs an automated `IDLE -> DETECTED (4s stability) -> COUNTDOWN (3s) -> PICKING -> COOLDOWN (3s)` loop with live OpenCV progress-ring feedback and manual toggle (`A`).

```mermaid
flowchart LR
    CAM["USB Camera (640x480)"] --> CV["HSV + Morphology + Contour Hierarchy"]
    CV --> SM["Auto-Pick State Machine"]
    CV --> GP["Grasp Planner (PCA / Radial)"]
    LIDAR["TF-Luna LIDAR (ESP32)"] --> Z["Adaptive Z Calculation"]
    GP --> TF["Homography + Angle Transform"]
    SM -->|"Trigger Pick"| RC["Dobot MG400 + Servo Gripper"]
    TF --> RC
    Z --> RC
```

---

## Grasp Intelligence

The planner ([`DonutGraspSelector`](doc/03-grasp-planning.md)) inspects each detected contour and selects the optimal grip pose:

| Object Class | Detection Criteria | Grasp Strategy | Gripper Orientation & Opening | Deep Dive |
| :--- | :--- | :--- | :--- | :--- |
| **Solid Object** | `hole_ratio` outside `[0.1, 0.7]` or `circularity < 0.5` | **PCA Method** (fallback: `minAreaRect`) | Jaws align perpendicular to the **major axis** (gripping across the narrow **minor axis**); pre-opens to max width (`54 mm`) | [Grasp Planning](doc/03-grasp-planning.md), [PCA Guide](PCA_explained.md) |
| **Donut / Ring** | `0.1 <= hole_ratio <= 0.7` and `circularity >= 0.5` | **Radial Edge Method** | Evaluates 4 radial candidates (`0`, `90`, `180`, `270` deg); pre-opens precisely to ring thickness + margin (`+20 mm`) to avoid center-hole collision | [Grasp Planning](doc/03-grasp-planning.md) |

---

## Hardware Stack

| Component | Model / Interface | Default Setting |
| :--- | :--- | :--- |
| **Robot Arm** | Dobot MG400 (4-axis, 440 mm reach, 750 g payload) | TCP/IP `192.168.1.6:29999` |
| **Camera** | Overhead USB Webcam (`640x480`) | `CAMERA_ID = 2` |
| **Distance Sensor** | Benewake TF-Luna ToF LIDAR | UART2 (`GPIO16` RX, `GPIO17` TX) via ESP32 |
| **Gripper** | Dual-Servo Parallel Gripper (`0-54 mm` range) | PWM (`GPIO12`, `GPIO13`) via ESP32 (`COM9` @ `115200` baud) |

Full wiring tables, pinouts, and mechanical offsets are documented in [Hardware Architecture](doc/00-hardware-architecture.md).

---

## Repository Structure

| Path | Role |
| :--- | :--- |
| [`15_use_this_auto_pick_v15.ipynb`](15_use_this_auto_pick_v15.ipynb) | Main autonomous pick-and-place application (v15 pipeline) |
| [`calibrate_for_v15.ipynb`](calibrate_for_v15.ipynb) | Interactive 7-step system calibration notebook |
| [`homography_matrix.npy`](homography_matrix.npy) | Saved 3x3 pixel-to-robot homography matrix |
| [`esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino`](esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino) | ESP32 firmware for servo gripper & TF-Luna LIDAR |
| [`doc/`](doc/00-system-overview.md) | Modular architecture, CV, grasp, state machine, protocol & calibration guides |
| [`PCA_explained.md`](PCA_explained.md) | Mathematical and visual explanation of PCA for robotic grasping |
| [`problem_timeline.md`](problem_timeline.md) | Engineering evolution log: from deep learning to PCA + LIDAR |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history (`v1.0.0`, `v2.0.0`) |
| [`LICENSE`](LICENSE) | MIT License |

---

## Quick Start

### 1. Install Python Dependencies

```bash
pip install opencv-python numpy pyserial jupyter
```

### 2. Flash ESP32 Firmware & Verify Connections

1. Flash [`esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino`](esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino) to the ESP32 (`115200` baud). Leave the TF-Luna Mode (blue) wire floating or tied to `3.3V` for UART mode.
2. Connect the Dobot MG400 over Ethernet (`192.168.1.6`), USB webcam, and ESP32 USB serial (`COM9`).
3. Update `ROBOT_IP`, `ESP32_PORT`, and `CAMERA_ID` in the hardware configuration cell if your local setup differs.

### 3. Calibrate the System

Run [`calibrate_for_v15.ipynb`](calibrate_for_v15.ipynb) step-by-step whenever camera placement or gripper mounting changes. It outputs [`homography_matrix.npy`](homography_matrix.npy) and `calibration_values_v13.txt` for copying constants into the main notebook. See [Calibration Guide](doc/07-calibration.md) for full details.

### 4. Run Auto-Pick

Open and execute all cells in [`15_use_this_auto_pick_v15.ipynb`](15_use_this_auto_pick_v15.ipynb).

| Key | Action |
| :---: | :--- |
| `A` | Toggle `AUTO` / `MANUAL` mode |
| `H` | Return robot to `HOME` position |
| `R` | Reset state machine to `IDLE` |
| `Q` | Quit and close camera/serial connections |

---

## Troubleshooting

| Symptom | Likely Cause | Recommended Action |
| :--- | :--- | :--- |
| Objects not detected | Area out of range or low contrast | Tune `MIN_OBJECT_AREA` / `MAX_OBJECT_AREA` or HSV thresholds (`S > 50`, `V < 80`); stabilize lighting |
| Gripper descends too deep or stops high | Z offsets out of sync | Recalibrate `Z_FLOOR`, `LIDAR_CORRECTION`, and `HEIGHT_CORRECTION_FACTOR` in [Calibration Guide](doc/07-calibration.md) |
| X/Y grasp position misses target | Camera shifted or misaligned | Re-run 4-point Homography and verify `LIDAR_X_OFFSET` / `LIDAR_Y_OFFSET` |
| `LIDAR:ERR` on ESP32 startup | TF-Luna wired in I2C mode or loose UART | Verify blue `Mode` wire is floating/`3.3V` and `RX`/`TX` (`GPIO16`/`17`) are not swapped |
| Poor grasp on donut objects | Hole ratio outside bounds or ring too wide | Verify `DONUT_HOLE_RATIO_MIN/MAX`, `DONUT_CIRCULARITY_MIN`, and `GRIPPER_MAX_WIDTH_MM` (`54 mm`) |

---

## Documentation Hub

| Document | Description |
| :--- | :--- |
| [System Overview](doc/00-system-overview.md) | Master architecture, specifications, cycle timing, and guide index |
| [Hardware Architecture](doc/00-hardware-architecture.md) | Physical topology, Dobot MG400 specs, ESP32 pinout, gripper calibration table |
| [Data Flow](doc/01-data-flow.md) | Pipeline payload schemas (`object`, `grasp`) and coordinate/angle transforms |
| [Computer Vision Pipeline](doc/02-computer-vision-pipeline.md) | HSV segmentation, morphology, `RETR_CCOMP` contours, donut classification |
| [Grasp Planning](doc/03-grasp-planning.md) | Solid PCA analysis, Donut radial method, fallback logic, and grasp scoring |
| [State Machine](doc/04-state-machine.md) | `AutoPickStateMachine` states, transitions, stability tolerances, and overlays |
| [Robot Control](doc/05-robot-control.md) | `pick_v15()` 10-step sequence, Z-height formulas, gripper control, error handling |
| [Communication Protocol](doc/06-communication-protocol.md) | Dobot MG400 TCP/IP (`:29999`) and ESP32 Serial (`115200`) command specs |
| [Calibration Guide](doc/07-calibration.md) | Complete 7-stage calibration workflow and verification checklist |
| [PCA Explained](PCA_explained.md) | Intuitive and mathematical walkthrough of PCA for robotic grasping |
| [Development Evolution](problem_timeline.md) | Engineering journey from Deep Learning (Grasp/Depth AI) to PCA + LIDAR |
| [Changelog](CHANGELOG.md) | Version history and release notes (`v1.0.0` to `v2.0.0`) |

---

## License

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE) for full details.
