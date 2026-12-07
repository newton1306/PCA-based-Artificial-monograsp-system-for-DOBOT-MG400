# Data Flow & Transformations

> [Previous: Hardware Architecture](00-hardware-architecture.md) | [Repository Home](../README.md) | [Next: Computer Vision Pipeline](02-computer-vision-pipeline.md)

This document defines the runtime data payloads passed between subsystems and the coordinate/angle transformations connecting camera space to robot space.

---

## Pipeline Data Flow

```mermaid
flowchart LR
    RAW["BGR Frame (480x640x3)"] --> DET["ObjectDetectorV15"]
    DET -->|"list of object dicts"| SM["AutoPickStateMachine"]
    DET -->|"target object dict"| GP["DonutGraspSelector"]
    GP -->|"grasp dict"| SM
    SM -->|"action == 'PICK'"| PICK["pick_v15(obj, grasp)"]
    PICK -->|"pixel_to_robot(cx, cy)"| H["Homography Matrix H (3x3)"]
    PICK -->|"camera_angle_to_robot_r()"| R["Robot R Angle"]
    PICK -->|"read_lidar(samples=100)"| Z["Z_grasp Calculation"]
    H & R & Z --> CMD["Dobot MovJ + ESP32 Serial"]
```

---

## Core Data Structures

### 1. Detected Object Payload (`ObjectDetectorV15.detect`)

```python
obj = {
    "bbox": (x, y, bw, bh),       # Axis-aligned bounding box (pixels)
    "center": (int(cx), int(cy)), # MinAreaRect center (pixels)
    "rect": rect,                 # cv2.minAreaRect(hull) tuple
    "contour": hull,              # Convex hull points (Nx1x2)
    "outer_contour": cnt,         # Raw outer contour points
    "hole_contour": hole_contour, # Largest inner hole contour or None
    "area": float,                # Convex hull area (pixels^2)
    "is_donut": bool,             # True if hole_ratio and circularity match
    "hole_ratio": float,          # hole_area / outer_area
}
```

### 2. Grasp Candidate Payload (`DonutGraspSelector.analyze_object`)

```python
grasp = {
    "center": (gx, gy),           # Target grip center in image coordinates (pixels)
    "lidar_point": (lx, ly),      # Surface point to sample with LIDAR (pixels)
    "width_mm": float,            # Estimated object/ring thickness (mm)
    "camera_angle": float,        # Normalized angle in [-90, 90] (degrees)
    "score": float,               # Candidate confidence in (0, 1.0]
    "type": str,                  # "PCA-Solid", "Donut-Edge", or "Rect-Fallback"
    "position": str,              # Donut only: "Right", "Bottom", "Left", or "Top"
    "is_donut_grasp": bool,       # Enables radial pre-open handling
}
```

---

## Coordinate & Angle Transformations

### Pixel-to-Robot Homography (`2D XY`)

Image pixel coordinates $(u, v)$ are mapped into Dobot workspace coordinates $(x_{\text{robot}}, y_{\text{robot}})$ in millimeters using the pre-calibrated $3 \times 3$ homography matrix $H$ loaded from `homography_matrix.npy`:

$$
\begin{bmatrix} x' \\ y' \\ w' \end{bmatrix} = H \begin{bmatrix} u \\ v \\ 1 \end{bmatrix}, \quad
x_{\text{robot}} = \frac{x'}{w'}, \quad y_{\text{robot}} = \frac{y'}{w'}
$$

```python
def pixel_to_robot(self, u, v):
    pt = np.array([u, v, 1], dtype=np.float32)
    res = np.dot(self.H, pt)
    return res[0] / res[2], res[1] / res[2]
```

### Camera-to-Robot Wrist Rotation (`R`)

The camera orientation relative to the Dobot `Tool(1)` frame is compensated by `ROBOT_R_OFFSET` (`-25.55 deg`):

$$
r_{\text{robot}} = \text{ROBOT\_R\_OFFSET} - \theta_{\text{camera}}
$$

```python
def camera_angle_to_robot_r(self, camera_angle):
    return self.r_offset - camera_angle
```

For detailed stage-by-stage logic, see:
- **Segmentation & Donut Detection:** [Computer Vision Pipeline](02-computer-vision-pipeline.md)
- **Z-Height & Gripper Width Mapping:** [Robot Control](05-robot-control.md)

---

> [Previous: Hardware Architecture](00-hardware-architecture.md) | [Repository Home](../README.md) | [Next: Computer Vision Pipeline](02-computer-vision-pipeline.md)
