# Hardware Architecture

> [Previous: System Overview](00-system-overview.md) | [Repository Home](../README.md) | [Next: Data Flow](01-data-flow.md)

This document details the physical hardware components, wiring pinouts, coordinate frames, mechanical offsets, and power topology of the system.

---

## Physical & Network Topology

```mermaid
flowchart LR
    PC["Control PC (Windows / Python / Jupyter)"]
    ROUTER["Ethernet Switch / Router"]
    DOBOT["Dobot MG400 (192.168.1.6:29999)"]
    CAM["Overhead USB Webcam (640x480, ID=2)"]
    ESP["ESP32 Controller (COM9 @ 115200)"]
    SERVO["Dual Servo Gripper (GPIO12, GPIO13)"]
    LUNA["TF-Luna LIDAR (UART2: GPIO16 RX, GPIO17 TX)"]

    PC <-->|"Ethernet TCP/IP"| ROUTER <-->|"Ethernet TCP/IP"| DOBOT
    CAM -->|"USB"| PC
    PC <-->|"USB Serial"| ESP
    ESP -->|"PWM"| SERVO
    ESP <-->|"UART 115200"| LUNA
```

---

## Control PC

| Item | Specification |
| :--- | :--- |
| **Operating System** | Windows |
| **Runtime** | Python 3.11+ / 3.12+ |
| **Core Libraries** | `opencv-python`, `numpy`, `pyserial` |
| **Execution Environment** | Jupyter Notebook (`15_use_this_auto_pick_v15.ipynb`) |

---

## Dobot MG400 Robot Arm

| Specification | Value |
| :--- | :--- |
| **Kinematics** | 4-axis SCARA-style desktop robot (X, Y, Z, R) |
| **Maximum Reach** | 440 mm |
| **Rated Payload** | 750 g |
| **Repeatability** | +/-0.05 mm |
| **Communication** | Ethernet TCP/IP (`192.168.1.6`, Dashboard Port `29999`) |
| **Configured Frames** | `User(1)` (workspace frame), `Tool(1)` (gripper center point) |

---

## Overhead Camera

| Specification | Value |
| :--- | :--- |
| **Type** | USB Webcam mounted overhead facing downward |
| **Resolution** | 640 x 480 pixels (BGR) |
| **Default Device Index** | `CAMERA_ID = 2` |
| **Scale Factor** | `PIXELS_PER_MM = 2.7703` |

---

## ESP32 Controller & Pinout

Firmware source: [`esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino`](../esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino)

| Connection | ESP32 Pin | Target Device / Wire | Notes |
| :--- | :---: | :--- | :--- |
| **Serial over USB** | USB | Control PC (`COM9`, `115200` baud) | Text command interface |
| **Servo 1 (Left Finger)** | `GPIO12` | Servo 1 PWM Signal | Controlled synchronously with Servo 2 |
| **Servo 2 (Right Finger)** | `GPIO13` | Servo 2 PWM Signal | Controlled synchronously with Servo 1 |
| **LIDAR RX2** | `GPIO16` | TF-Luna Pin 3 `TXD` (Yellow) | `HardwareSerial LidarSerial(2)` @ `115200` 8N1 |
| **LIDAR TX2** | `GPIO17` | TF-Luna Pin 2 `RXD` (Black) | UART2 TX |
| **TF-Luna Mode** | — | TF-Luna Pin 5 `Mode` (Blue) | Must remain **floating or tied to 3.3V** for UART mode (tying to GND selects I2C and disables UART) |
| **TF-Luna Power** | `5V` / `GND` | Pin 1 `VIN` (Red) / Pin 4 `GND` (Green) | Pin 6 `OUT` (White) is unconnected |

---

## Gripper Assembly & Calibration Curve

The dual-servo parallel gripper spans `0-54 mm` across servo angles `22-96 deg` (`SmartGripperController.mm_to_angle` interpolates linearly between these calibrated points):

| Servo Angle (deg) | Opening Width (mm) | State |
| :---: | :---: | :--- |
| `22` | `54.0` | Maximum open (`ANGLE_OPEN`) |
| `30` | `52.0` | — |
| `40` | `48.0` | — |
| `50` | `40.0` | — |
| `60` | `32.0` | — |
| `70` | `23.0` | — |
| `80` | `12.0` | — |
| `90` | `3.0` | — |
| `96` | `0.0` | Fully closed (`ANGLE_CLOSE`) |

---

## Benewake TF-Luna LIDAR & Mounting Offsets

The TF-Luna Time-of-Flight sensor is mounted adjacent to the gripper body rather than coaxially at the gripper fingertips. The robot therefore moves to an offset measurement coordinate before sampling height:

| Parameter | Default Value | Meaning |
| :--- | :---: | :--- |
| `LIDAR_X_OFFSET` | `25.08 mm` | X displacement from gripper center to LIDAR optical axis |
| `LIDAR_Y_OFFSET` | `20.71 mm` | Y displacement from gripper center to LIDAR optical axis |
| `LIDAR_PHYSICAL_OFFSET` | `60 mm` | Vertical distance between LIDAR reference plane and gripper fingertips |
| `LIDAR_CORRECTION` | `-21 mm` | Systematic Z calibration offset |
| `HEIGHT_CORRECTION_FACTOR` | `0.115` | Dynamic height-proportional Z adjustment factor |

---

## Power Distribution

| Component | Power Source | Voltage |
| :--- | :--- | :---: |
| **Dobot MG400** | External AC-DC Power Adapter | `24V DC` |
| **ESP32 Dev Board** | Control PC USB Port | `5V DC` |
| **Gripper Servos** | External / ESP32 5V Rail (common GND) | `5V DC` |
| **TF-Luna LIDAR** | ESP32 5V (`VIN`) | `5V DC` |
| **USB Webcam** | Control PC USB Port | `5V DC` |

---

> [Previous: System Overview](00-system-overview.md) | [Repository Home](../README.md) | [Next: Data Flow](01-data-flow.md)
