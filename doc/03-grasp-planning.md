# Grasp Planning

> [Previous: Computer Vision Pipeline](02-computer-vision-pipeline.md) | [Repository Home](../README.md) | [Next: State Machine](04-state-machine.md)

`DonutGraspSelector` computes the optimal 2D grip point, gripper rotation angle, opening width, and LIDAR sampling point based on whether the object is solid or hollow.

For a beginner-friendly walkthrough of the linear algebra behind PCA, see [PCA Explained](../PCA_explained.md).

---

## Strategy Selection Flow

```mermaid
flowchart TB
    OBJ["Detected Object"] --> CHECK{"is_donut?"}
    CHECK -->|"Yes"| DONUT["Radial Edge Method (_analyze_donut)"]
    CHECK -->|"No"| PTS{"len(contour) >= 5?"}
    PTS -->|"Yes"| PCA["PCA Method (_analyze_solid)"]
    PTS -->|"No"| FALL["MinAreaRect Fallback (_fallback)"]
    DONUT --> VALID_D{"0 < thickness <= 54 mm?"}
    VALID_D -->|"Yes"| OUT_D["4 Radial Grasp Candidates"]
    VALID_D -->|"No"| PCA
    PCA --> VALID_P{"width <= 54 mm?"}
    VALID_P -->|"Yes"| OUT_P["1 PCA-Solid Candidate"]
    VALID_P -->|"No"| FALL
```

---

## Method 1: PCA Analysis (Solid Objects)

PCA computes the principal axes of the convex hull contour points `(N x 2)`:

1. Mean-center the contour points around their centroid $(\bar{x}, \bar{y})$.
2. Compute the $2 \times 2$ covariance matrix `np.cov(pts_centered.T)` and solve for eigenvalues/eigenvectors (`np.linalg.eig`).
3. Sort eigenvectors by descending eigenvalue so index `0` is the **major axis** (longest span) and index `1` is the **minor axis** (narrowest span).
4. Set grasp angle perpendicular to the major axis (`angle + 90` deg), normalized into `[-90, 90]` deg, so the gripper jaws close across the **minor axis**.
5. Measure grip width by projecting centered points onto `minor` and dividing by `PIXELS_PER_MM`.

```python
angle = np.degrees(np.arctan2(major[1], major[0]))
proj = np.dot(pts_centered, minor)
width_mm = (np.max(proj) - np.min(proj)) / self.ppm
grasp_angle = self._normalize(angle + 90)
```

---

## Method 2: Radial Edge Method (Donut / Ring Objects)

For hollow circular objects, gripping across the outer diameter exceeds gripper stroke or pinches empty air. Instead, `_analyze_donut()` targets the solid ring wall:

1. Compute the outer contour centroid `(cx_outer, cy_outer)` using image moments (`cv2.moments`).
2. Estimate outer and inner radii from `cv2.minAreaRect()` (`min(w, h) / 2`) to obtain `ring_thickness_mm`.
3. Set `grasp_radius = (outer_radius + hole_radius) / 2` (midline of the ring wall).
4. Generate **4 radial candidates** at `0`, `90`, `180`, and `270` degrees (`Right`, `Bottom`, `Left`, `Top`):
   - **Grip point `(gx, gy)`:** Located at `grasp_radius` along angle `theta`.
   - **LIDAR sampling point `(lx, ly)`:** Shifted outward by `ring_thickness_px * 0.3` toward the solid rim to prevent the IR beam from hitting the center hole.
   - **Scores:** `[1.0, 0.9, 0.8, 0.7]` in candidate order (state machine selects `grasps[0]`).

---

## Method 3: Fallback (`MinAreaRect`)

Triggered when a contour has `< 5` points or PCA width exceeds `GRIPPER_MAX_WIDTH_MM` (`54 mm`):

- Uses `cv2.minAreaRect` dimensions `(w, h)` and box `angle`.
- Selects the shorter side `min(w, h) / self.ppm` as `width_mm` and aligns `grip_a` across that narrow dimension (`score = 0.6`).

---

## Angle Normalization

Because a two-finger parallel gripper is symmetric under `180`-degree rotation, `_normalize()` folds all grasp angles into `[-90, 90]` degrees to minimize wrist rotation:

```python
def _normalize(self, a):
    while a > 90:
        a -= 180
    while a < -90:
        a += 180
    return a
```

---

## Gripper Pre-Opening Strategy

| Object Type | Pre-Open Command | Purpose |
| :--- | :--- | :--- |
| **Solid (`PCA-Solid` / `Rect-Fallback`)** | `open_for_object(54 mm)` (clamped to `54 mm`) | Wide clearance to prevent colliding with object edges during vertical descent |
| **Donut (`Donut-Edge`)** | `open_to_width(grip_w + GRIPPER_OPEN_MARGIN_MM + 15)` | Opens only enough to straddle the ring wall cleanly without hitting the opposite inner wall |

---

> [Previous: Computer Vision Pipeline](02-computer-vision-pipeline.md) | [Repository Home](../README.md) | [Next: State Machine](04-state-machine.md)
