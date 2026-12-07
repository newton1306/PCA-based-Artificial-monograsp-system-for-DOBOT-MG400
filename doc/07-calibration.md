# Calibration Guide

> [Previous: Communication Protocol](06-communication-protocol.md) | [Repository Home](../README.md)

Use [`calibrate_for_v15.ipynb`](../calibrate_for_v15.ipynb) whenever camera position, table height, or gripper/LIDAR mounting changes. Running all 7 stages generates [`homography_matrix.npy`](../homography_matrix.npy) and exports a parameter summary to `calibration_values_v13.txt`.

---

## Calibration Workflow

```mermaid
flowchart LR
    P1["1. PIXELS_PER_MM"] --> P2["2. 4-Point Homography"]
    P2 --> P3["3. ROBOT_R_OFFSET"]
    P3 --> P4["4. Z_FLOOR"]
    P4 --> P5["5. TF-Luna Offsets (X, Y, Physical, Correction)"]
    P5 --> P6["6. HEIGHT_CORRECTION_FACTOR"]
    P6 --> P7["7. Gripper Width Lookup Table"]
    P7 --> EXP["Export homography_matrix.npy + calibration_values_v13.txt"]
```

---

## Stage-by-Stage Procedure

### 1. Pixel-to-Millimeter Scale (`PIXELS_PER_MM`)

1. Place a ruler or block of known physical length (`ACTUAL_SIZE_MM`, e.g., `50 mm`) flat on the workspace.
2. Click its two endpoints in the `PPM Calibration` window and press `q`.
3. Compute `PIXELS_PER_MM = pixel_dist / ACTUAL_SIZE_MM` (default: `2.7703`).

### 2. 4-Point Homography Matrix (`homography_matrix.npy`)

1. Place four small markers (`A`, `B`, `C`, `D`) spanning the reachable workspace corners.
2. Jog the Dobot gripper tip directly above each marker in Dobot Studio and record `ROBOT_COORDS` `(X, Y)` in `mm`.
3. Click the same four markers in the exact same order (`A -> B -> C -> D`) in the `Homography` camera window and press `q`.
4. The notebook computes `cv2.findHomography(pts_src, pts_dst)` and saves `homography_matrix.npy`.

### 3. Wrist Angular Alignment (`ROBOT_R_OFFSET`)

1. Place an elongated object (such as a pen) aligned parallel to the robot X-axis.
2. Compare the detected camera angle against the gripper jaw orientation when commanded to `robot_r = ROBOT_R_OFFSET - camera_angle`.
3. Adjust `ROBOT_R_OFFSET` until the jaws align cleanly across the object's minor axis (default: `-25.55 deg`).

### 4. Floor Height Reference (`Z_FLOOR`)

1. Enable Teach Mode in Dobot Studio and gently lower the gripper tip until it touches the workspace table.
2. Record the Z readout as `Z_FLOOR` (default in `15_use_this_auto_pick_v15.ipynb`: `-63 mm`; calibration notebook template starts at `-64 mm`).

### 5. TF-Luna LIDAR Offsets

| Parameter | How to Calibrate | Default |
| :--- | :--- | :---: |
| `LIDAR_X_OFFSET` / `LIDAR_Y_OFFSET` | Place a 1x1 cm marker, record `(GRIPPER_X, GRIPPER_Y)` with gripper centered over it, then jog until the LIDAR spot is over the same marker and record `(LIDAR_X, LIDAR_Y)`. Subtract: `LIDAR - GRIPPER`. | `25.08`, `20.71 mm` |
| `LIDAR_PHYSICAL_OFFSET` | Lower gripper to `Z = Z_FLOOR` and read the floor distance reported by the TF-Luna sensor. | `60 mm` |
| `LIDAR_CORRECTION` | Place a block of known height (`KNOWN_HEIGHT_MM`, e.g., `50 mm`), sample LIDAR at `Z_MEASURE = 120 mm`, and compute `expected_z - calculated_z`. | `-21 mm` |

### 6. Dynamic Height Correction (`HEIGHT_CORRECTION_FACTOR`)

Start between `0.10` and `0.20` (default: `0.115`) and tune using test picks across different object heights:
- **Gripper descends too deep:** Increase `HEIGHT_CORRECTION_FACTOR` (e.g., `0.115 -> 0.14`).
- **Gripper stops above object:** Decrease `HEIGHT_CORRECTION_FACTOR` (e.g., `0.115 -> 0.09`).

### 7. Gripper Angle-to-Width Table

Command the ESP32 through test angles `[22, 30, 40, 50, 60, 70, 80, 90, 96]` and measure the physical jaw spacing (mm) at each angle with a ruler/caliper. Update `CALIB_ANGLES`, `CALIB_WIDTHS`, and `GRIPPER_MAX_WIDTH_MM` in `SmartGripperController` if the mechanical linkage changes.

---

## Re-Calibration Quick Checklist

- [ ] **Camera moved or refocused:** Re-run Stage 1 (`PIXELS_PER_MM`) and Stage 2 (`homography_matrix.npy`).
- [ ] **Camera rotated:** Re-check Stage 3 (`ROBOT_R_OFFSET`).
- [ ] **Table height changed:** Re-measure Stage 4 (`Z_FLOOR`).
- [ ] **Gripper or TF-Luna remounted:** Re-run Stages 5, 6, and 7.
- [ ] **Copy parameters:** Transfer the printed summary from `calibration_values_v13.txt` into Configuration Cell 3 of `15_use_this_auto_pick_v15.ipynb`.

---

> [Previous: Communication Protocol](06-communication-protocol.md) | [Repository Home](../README.md)
