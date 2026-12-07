# Engineering Evolution: From Deep Learning to PCA + LIDAR

> [Home](README.md) | [System Overview](doc/00-system-overview.md) | [PCA Explained](PCA_explained.md)

This document chronicles the iterative engineering decisions made during the development of the Dobot MG400 autonomous grasping system, explaining why classical geometry (**PCA + Radial Edge**) and physical sensing (**TF-Luna LIDAR**) outperformed end-to-end neural approaches in this hardware setup.

---

## Development Roadmap Summary

```mermaid
flowchart TB
    START["Project Start"] --> P1["Phase 1: Grasp Pose Selection"]
    P1 --> V1["v1: Grasp AI (Deep Learning)"]
    V1 -->|"Failed: camera/gripper domain mismatch"| V2["v2: PCA Grasp"]
    V2 -->|"Success on solid objects"| V3["v3: PCA + Donut Radial Detection"]
    V3 -->|"Phase 1 Complete"| P2["Phase 2: Z-Height Estimation"]
    P2 --> V4["v4: Monocular Depth AI (Depth Anything V2)"]
    V4 -->|"Failed: lighting drift and scale ambiguity"| V5["v5: TF-Luna ToF LIDAR"]
    V5 -->|"Phase 2 Complete"| FINAL["Production Pipeline: PCA + Donut + TF-Luna LIDAR"]
```

| Phase | Iteration | Approach Evaluated | Observed Bottleneck / Failure Mode | Outcome |
| :---: | :---: | :--- | :--- | :--- |
| **Phase 1** | v1 | **Grasp AI** (Deep Learning) | Trained on top-down datasets and large parallel-jaw grippers; mismatched camera perspective and compact servo gripper caused invalid grasp poses | **Rejected** |
| **Phase 1** | v2 | **PCA Grasp** | None on solid geometries; fast (`~1-2 ms`) and deterministic | **Adopted** |
| **Phase 1** | v3 | **PCA + Donut Radial Detection** | Pure PCA attempted to span the full outer diameter of hollow rings instead of gripping the rim | **Adopted (Final Grasp Planner)** |
| **Phase 2** | v4 | **Depth Anything V2** (Monocular AI) | Relative depth only; extreme sensitivity to ambient lighting changes; unstable Z scale across workspace | **Rejected** |
| **Phase 2** | v5 | **TF-Luna ToF LIDAR** | Physical mounting offset required X/Y and Z calibration | **Adopted (Final Z Sensor)** |
| **Final** | v15 | **PCA + Donut + TF-Luna + State Machine** | Complete autonomous pick-and-place with safe vertical approach (`Z_SAFE = 150 mm`) | **Production System** |

---

## Phase 1: Solving Grasp Pose Selection (2D XY + Angle)

Initially, the project separated XY/angle selection from depth estimation to isolate and solve one problem at a time.

### v1 — Deep Learning Grasp Prediction (Rejected)

Using models pre-trained on standard benchmarks (such as the Cornell Grasping Dataset) revealed severe domain mismatch issues when deployed on our physical workstation:

| Issue | Impact on Dobot MG400 Setup |
| :--- | :--- |
| **Viewpoint Mismatch** | Benchmark datasets assume strict orthographic top-down cameras; slight camera tilt skewed predictions |
| **Gripper Geometry Mismatch** | Models assumed wide industrial parallel jaws, whereas our custom servo gripper has a `54 mm` max opening |
| **Erratic Outputs** | Predicted grasp rectangles occasionally pointed into empty space or at unstable angles |

### v2 — Principal Component Analysis (Adopted)

Replacing learned grasp prediction with analytical **PCA** on object contours immediately aligned with human intuition:

- Elongated objects (pens, rectangular blocks) are automatically gripped across their **minor (narrow) axis**.
- Inference is deterministic and executes in `~1-2 ms` on CPU without GPU acceleration or dataset collection.

### v3 — Adding Donut / Ring Edge Grasping (Adopted)

Testing hollow circular objects (donuts, rings, washers) exposed an edge case: PCA saw the outer boundary as a near-circle and tried to open across the entire diameter, often exceeding the `54 mm` gripper stroke.

**Solution:** Use `cv2.RETR_CCOMP` contour hierarchy to compute `hole_ratio = hole_area / outer_area` and `circularity`. When a hollow ring is detected (`0.1 <= hole_ratio <= 0.7`, `circularity >= 0.5`), the planner switches to **Radial Edge Grasping**, generating 4 candidate grip points (`0`, `90`, `180`, `270` deg) centered on the ring wall thickness.

---

## Phase 2: Solving Z-Height Estimation (Depth)

Once XY coordinates and gripper rotation were reliable, the next challenge was determining the exact descent depth (`z_grasp`) without crashing into the table or missing thin objects.

### v4 — Monocular Depth Estimation via Depth Anything V2 (Rejected)

| Limitation | Real-World Failure |
| :--- | :--- |
| **Relative, Not Metric** | Neural depth maps output unitless relative disparities rather than true millimeters |
| **Lighting Sensitivity** | Morning calibration yielded acceptable picks, but afternoon lighting shifts introduced `+/-15 mm` Z error |
| **Scale Ambiguity** | Small nearby objects and larger distant objects produced inconsistent `DEPTH_Z_SCALE` factors |
| **Run-to-Run Variance** | Slight frame-to-frame depth noise made thin-object grasping unreliable |

### v5 — Benewake TF-Luna Time-of-Flight LIDAR (Adopted)

Mounting a **TF-Luna infrared ToF LIDAR** directly onto the gripper assembly via ESP32 UART eliminated lighting dependence and scale guesswork:

- Measures **absolute distance in millimeters** using an internal IR emitter, largely immune to ambient room lighting.
- Sampling `100` readings and taking the median (`np.median`) provides stable, repeatable Z measurements.
- Combined with calibrated `LIDAR_PHYSICAL_OFFSET`, `LIDAR_CORRECTION`, and `HEIGHT_CORRECTION_FACTOR`, the robot reliably calculates `z_grasp` down to the workspace floor (`Z_FLOOR = -63 mm`).

---

## Key Engineering Takeaways

1. **Decouple Sub-Problems:** Solving 2D grasp geometry before 3D depth kept debugging isolated and fast.
2. **Match Method Complexity to Constraints:** When object shapes are well-segmented in a controlled workspace, analytical PCA outperforms out-of-distribution deep learning in speed, explainability, and reliability.
3. **Prefer Physical Metrology over Visual Estimation:** A dedicated millimeter ToF sensor beats monocular depth AI whenever physical contact precision (`~1-2 mm`) is required.
4. **Handle Geometric Edge Cases Explicitly:** Detecting hollow objects via contour hierarchy unlocked a targeted radial strategy that generic bounding/PCA methods cannot solve alone.
