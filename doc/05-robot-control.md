# Robot Control & Pick Sequence

> [Previous: State Machine](04-state-machine.md) | [Repository Home](../README.md) | [Next: Communication Protocol](06-communication-protocol.md)

`pick_v15(obj, grasp)` orchestrates the Dobot MG400 arm and ESP32 servo gripper through a 10-step collision-safe pick-and-place trajectory.

---

## 10-Step Execution Flow

```mermaid
flowchart TB
    S1["1. Move to Neutral Joint Pose: JointMovJ(0,0,0,0)"]
    S2["2. Pre-Open Gripper (54mm Solid / Ring+20mm Donut)"]
    S3["3. Move LIDAR Over Target at Z_MEASURE (120 mm)"]
    S4["4. Sample TF-Luna LIDAR (100 samples, median) & Compute Z_grasp"]
    S5["5. Move Above Target at Z_SAFE (150 mm) & Rotate Wrist to final_r"]
    S6["6. Descend Vertically to Z_grasp"]
    S7["7. Close Gripper (grip_w - 8.5 - 5 mm) & Settle (4s)"]
    S8["8. Lift Vertically to Z_SAFE (150 mm)"]
    S9["9. Move to DROP_POS & Release Object (2s)"]
    S10["10. Lift to Z=150 -> JointMovJ(0,0,0,0) -> HOME"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10
```

---

## Height Sensing & `z_grasp` Calculation

### 1. Positioning the LIDAR Sensor

Because the TF-Luna sensor is physically offset from the gripper center, the robot adds `LIDAR_X_OFFSET` and `LIDAR_Y_OFFSET` before sampling at `Z_MEASURE = 120 mm`:

```python
lidar_x, lidar_y = robot.pixel_to_robot(lx, ly)
lidar_x += LIDAR_X_OFFSET  # +25.08 mm
lidar_y += LIDAR_Y_OFFSET  # +20.71 mm
robot.move_to_and_wait(lidar_x, lidar_y, Z_MEASURE, ROBOT_R_OFFSET, 2)
lidar_dist = gripper.read_lidar(samples=100)
```

### 2. Computing Adaptive Grasp Depth

Using the median LIDAR distance $d_{\text{lidar}}$ (mm), the grasp height $z_{\text{grasp}}$ is computed and clamped above `Z_FLOOR = -63 mm`:

$$
z_{\text{base}} = Z_{\text{MEASURE}} - d_{\text{lidar}} + \text{LIDAR\_PHYSICAL\_OFFSET} + \text{LIDAR\_CORRECTION}
$$

$$
h_{\text{est}} = \max\bigl(0,\; Z_{\text{FLOOR}} - z_{\text{base}} + (Z_{\text{MEASURE}} - Z_{\text{FLOOR}})\bigr)
$$

$$
z_{\text{grasp}} = \max\bigl(Z_{\text{FLOOR}},\; z_{\text{base}} - h_{\text{est}} \cdot \text{HEIGHT\_CORRECTION\_FACTOR}\bigr)
$$

```python
z_base = Z_MEASURE - lidar_dist + LIDAR_PHYSICAL_OFFSET + LIDAR_CORRECTION
est_h = max(0, Z_FLOOR - z_base + (Z_MEASURE - Z_FLOOR))
z_grasp = z_base - est_h * HEIGHT_CORRECTION_FACTOR
z_grasp = max(Z_FLOOR, z_grasp)
```

---

## Safe Vertical Approach & Gripper Control

- **Collision-Free Descent:** Step 5 moves to `(gripper_x, gripper_y, Z_SAFE=150, final_r)` *before* descending straight down in Step 6 to `z_grasp`. This prevents the pre-opened gripper fingers from sweeping sideways into nearby objects.
- **Grip Force Margin:** In Step 7, `pick_v15()` calls `gripper.grip_object(grip_w - 8.5)`, and `SmartGripperController.grip_object()` subtracts an additional `GRIPPER_GRIP_MARGIN_MM` (`5 mm`), yielding a total `13.5 mm` inward squeeze (clamped to `>= 0 mm`) for firm mechanical retention.
- **Release & Return:** After moving to `DROP_POS = (169.71, 58.01, -17.07, 13.78)`, `gripper.release()` opens to `min(54.0, target_width + 10) mm`, lifts to `Z = 150 mm`, resets joints to `(0, 0, 0, 0)`, and returns to `HOME = (-253.07, 115.17, -17.07, -62.78)`.

---

## Error Handling & Safety Guards

| Failure Condition | Behavior in `pick_v15()` |
| :--- | :--- |
| `lidar_dist is None` (sensor timeout/error) | Logs `[ERROR] LIDAR failed!`, executes `robot.home()`, and returns `False` without descending |
| Calculated depth below table | `max(Z_FLOOR, z_grasp)` clamps descent to `-63 mm` |
| Object wider than gripper stroke | `DonutGraspSelector` rejects or falls back; `mm_to_angle()` clamps width to `[0.0, 54.0] mm` |

---

## Motion Constants Reference

| Constant | Default Value | Description |
| :--- | :---: | :--- |
| `Z_SAFE` | `150 mm` | Safe clearance plane for XY transit and vertical approach/lift |
| `Z_MEASURE` | `120 mm` | Hover height for TF-Luna LIDAR sampling |
| `Z_FLOOR` | `-63 mm` | Calibrated workspace table surface height |
| `ROBOT_R_OFFSET` | `-25.55 deg` | Camera-to-robot wrist angular offset |
| `DROP_POS` | `(169.71, 58.01, -17.07, 13.78)` | Drop-zone Cartesian pose `(X, Y, Z, R)` |
| `HOME` | `(-253.07, 115.17, -17.07, -62.78)` | Parked idle pose outside camera field of view |

---

> [Previous: State Machine](04-state-machine.md) | [Repository Home](../README.md) | [Next: Communication Protocol](06-communication-protocol.md)
