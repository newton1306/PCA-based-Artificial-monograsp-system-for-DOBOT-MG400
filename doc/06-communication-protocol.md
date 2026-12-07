# Communication Protocol

> [Previous: Robot Control](05-robot-control.md) | [Repository Home](../README.md) | [Next: Calibration Guide](07-calibration.md)

This document specifies the TCP/IP socket protocol used to command the Dobot MG400 and the USB Serial text protocol running between Python (`SmartGripperController`) and the ESP32 (`esp32_gripper_lidar_v11.ino`).

---

## Communication Sequence

```mermaid
sequenceDiagram
    participant PC as Control PC (Python)
    participant DOBOT as Dobot MG400 (TCP :29999)
    participant ESP as ESP32 (Serial 115200)
    participant LUNA as TF-Luna (UART2 115200)

    PC->>DOBOT: ClearError() / EnableRobot() / User(1) / Tool(1) / SpeedFactor(50)
    DOBOT-->>PC: 0,{},Command();
    PC->>ESP: G22\n (Pre-open gripper)
    PC->>DOBOT: MovJ(lidar_x, lidar_y, 120, robot_r)\n
    DOBOT-->>PC: 0,{},MovJ();
    loop 100 samples
        PC->>ESP: L\n
        ESP->>LUNA: Read 9-byte frame (0x59 0x59 ... Checksum)
        LUNA-->>ESP: Distance (cm)
        ESP-->>PC: LIDAR:<distance_mm>\n
    end
    PC->>DOBOT: MovJ(gripper_x, gripper_y, 150, final_r)\n
    PC->>DOBOT: MovJ(gripper_x, gripper_y, z_grasp, final_r)\n
    PC->>ESP: G<grip_angle>\n
```

---

## Dobot MG400 TCP/IP Protocol

- **Transport:** TCP socket (`AF_INET`, `SOCK_STREAM`), `5 s` timeout
- **Host / Port:** `192.168.1.6:29999` (Dashboard API)
- **Framing:** UTF-8 ASCII string terminated by `\n`
- **Response Format:** `"ErrorID,{},CommandName();"` (`ErrorID == 0` indicates command accepted)

### Initialization Sequence

1. `ClearError()` (wait `0.5 s`)
2. `EnableRobot()` (wait `4.0 s`)
3. `User(1)` and `Tool(1)`
4. `SpeedFactor(50)`

### Motion & Configuration Commands Used

| Command | Parameters | Description |
| :--- | :--- | :--- |
| `ClearError()` | — | Clears active robot alarm/error state |
| `EnableRobot()` | — | Enables servo motors |
| `User(n)` | `n` (int) | Selects calibrated user coordinate frame (`1`) |
| `Tool(n)` | `n` (int) | Selects tool coordinate frame (`1`) |
| `SpeedFactor(n)` | `1-100` (%) | Sets global motion speed factor (`50` in v15) |
| `MovJ(x,y,z,r)` | `mm, mm, mm, deg` | Joint-interpolated move to Cartesian pose |
| `JointMovJ(j1,j2,j3,j4)` | `deg` | Direct joint-space move (used for neutral `(0,0,0,0)`) |

---

## ESP32 USB Serial Protocol

- **Transport:** USB Serial (`pyserial`), `COM9` @ `115200` baud, `2 s` timeout (waits `2 s` after connect for ESP32 auto-reset)
- **Framing:** Newline-terminated ASCII commands (`\n`), trimmed on ESP32

### Supported Firmware Commands (`esp32_gripper_lidar_v11.ino`)

| Command | Argument | ESP32 Action | Response Format |
| :--- | :--- | :--- | :--- |
| `O` / `o` | — | Moves both servos smoothly to `ANGLE_OPEN` (`22 deg`) | `OK:OPEN:<angle>` |
| `C` / `c` | — | Moves both servos smoothly to `ANGLE_CLOSE` (`96 deg`) | `OK:CLOSE:<angle>` |
| `G<n>` / `g<n>` | `n`: `22..96` deg | Clamps angle to `[22, 96]` and steps servos smoothly (`10 ms/deg`) | `OK:GRIP:<angle>` |
| `L` / `l` | — | Flushes UART2 buffer and reads one valid 9-byte TF-Luna frame | `LIDAR:<mm>` or `LIDAR:ERR` |
| `?` | — | Reports current servo angle, TF-Luna distance (mm), and signal strength | `ANGLE:<deg> LIDAR:<mm>mm STR:<val>` |

### TF-Luna Internal UART2 Frame (ESP32 Side)

`LidarSerial` (`GPIO16` RX2, `GPIO17` TX2 @ `115200` 8N1) reads continuous 100 Hz 9-byte packets from the TF-Luna:

| Byte Index | Field | Description |
| :---: | :--- | :--- |
| `0..1` | Header | Fixed `0x59 0x59` |
| `2..3` | `Dist_L`, `Dist_H` | Distance in **cm** (`buf[2] \| (buf[3] << 8)`), multiplied by `10` for **mm** |
| `4..5` | `Str_L`, `Str_H` | Signal strength |
| `6..7` | `Temp_L`, `Temp_H` | Chip temperature bytes |
| `8` | Checksum | Low 8 bits of sum of bytes `0..7` |

### Python `read_lidar()` Aggregation

To suppress occasional outlier frames, `SmartGripperController.read_lidar(samples=100)` queries `L\n` up to `samples` times (`50 ms` pacing, `1.0 s` per-sample timeout) and returns `int(np.median(readings))` if at least one valid reading succeeds, or `None` on complete failure.

---

## Default Connection Settings

```python
ROBOT_IP = "192.168.1.6"
DASHBOARD_PORT = 29999
ESP32_PORT = "COM9"
ESP32_BAUDRATE = 115200
SOCKET_TIMEOUT = 5
SERIAL_TIMEOUT = 2
```

---

> [Previous: Robot Control](05-robot-control.md) | [Repository Home](../README.md) | [Next: Calibration Guide](07-calibration.md)
