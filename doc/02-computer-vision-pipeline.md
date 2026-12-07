# Computer Vision Pipeline

> [Previous: Data Flow](01-data-flow.md) | [Repository Home](../README.md) | [Next: Grasp Planning](03-grasp-planning.md)

`ObjectDetectorV15` extracts object contours and classifies solid vs. hollow (donut) objects in real time using classic OpenCV operations without deep-learning inference.

---

## Pipeline Stages

```mermaid
flowchart TB
    CAP["Capture BGR Frame (640x480)"] --> HSV["Convert BGR to HSV"]
    HSV --> SAT["Saturation Mask: S > 50 (Colored Objects)"]
    HSV --> DARK["Darkness Mask: V < 80 (Dark Objects)"]
    SAT & DARK --> OR["Bitwise OR Combine"]
    OR --> OPEN["Morphological Open (5x5 Kernel)"]
    OPEN --> CLOSE["Morphological Close (5x5 Kernel)"]
    CLOSE --> FIND["cv2.findContours (RETR_CCOMP)"]
    FIND --> FILTER["Outer Contour & Area Filter (800..50000 px^2)"]
    FILTER --> HULL["Compute Convex Hull & Hole Ratio"]
    HULL --> CLASS{"is_donut?"}
    CLASS -->|"Yes"| DONUT["Donut Object (with hole_contour)"]
    CLASS -->|"No"| SOLID["Solid Object"]
```

---

## Stage Breakdown

### 1. Color & Brightness Thresholding

Converting to HSV separates chromatic saturation (`S`) and luminance (`V`) so both brightly colored objects and dark/black objects are segmented cleanly against a bright/neutral table:

```python
hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
h, s, v = cv2.split(hsv)
_, sat_mask = cv2.threshold(s, 50, 255, cv2.THRESH_BINARY)
_, dark_mask = cv2.threshold(v, 80, 255, cv2.THRESH_BINARY_INV)
combined_mask = cv2.bitwise_or(sat_mask, dark_mask)
```

### 2. Morphological Filtering

A `5 x 5` structuring element cleans sensor noise and closes minor boundary gaps:

```python
kernel = np.ones((5, 5), np.uint8)
combined_mask = cv2.morphologyEx(combined_mask, cv2.MORPH_OPEN, kernel)   # Remove isolated noise
combined_mask = cv2.morphologyEx(combined_mask, cv2.MORPH_CLOSE, kernel)  # Fill small internal gaps
```

### 3. Two-Level Contour Hierarchy (`RETR_CCOMP`)

`cv2.RETR_CCOMP` organizes contours into outer boundaries (`hierarchy[i][3] == -1`) and inner holes (`hierarchy[i][2]` points to the first child contour):

1. Iterate only over outer contours whose `area` falls strictly inside `(MIN_OBJECT_AREA, MAX_OBJECT_AREA)` (`800` to `50000` px^2).
2. Walk the child chain (`hierarchy[i][2]` -> `hierarchy[child][0]`) to locate the largest inner hole (`hole_area`, `hole_contour`).
3. Compute `convexHull(cnt)` and `minAreaRect(hull)` for downstream bounding and fallback geometry.

### 4. Donut vs. Solid Classification

Each valid outer contour is evaluated against hole-area ratio and circularity:

$$
\text{hole\_ratio} = \frac{\text{hole\_area}}{\text{outer\_area}}, \quad
\text{circularity} = \frac{4 \pi \cdot \text{outer\_area}}{\text{perimeter}^2}
$$

```python
is_donut = (
    DONUT_HOLE_RATIO_MIN <= hole_ratio <= DONUT_HOLE_RATIO_MAX
    and circularity >= DONUT_CIRCULARITY_MIN
)
```

| Donut Condition | Solid Condition |
| :--- | :--- |
| `0.1 <= hole_ratio <= 0.7` AND `circularity >= 0.5` | Any contour failing either threshold |

---

## Performance & Tunable Parameters

Typical CPU latency on a 640x480 webcam feed is **~15–25 ms per frame** (~40–65 FPS).

| Parameter | Default | Role |
| :--- | :---: | :--- |
| Saturation threshold (`s`) | `50` | Minimum color saturation to foreground-segment colored objects |
| Dark value threshold (`v`) | `80` | Maximum brightness to foreground-segment dark/black objects |
| Morphology kernel | `5 x 5` | Noise removal and small-gap bridging size |
| `MIN_OBJECT_AREA` | `800 px^2` | Rejects small background speckles |
| `MAX_OBJECT_AREA` | `50000 px^2` | Rejects oversized artifacts (e.g., arm/hand shadows) |
| `DONUT_HOLE_RATIO_MIN` | `0.1` | Minimum inner hole proportion to classify as a donut |
| `DONUT_HOLE_RATIO_MAX` | `0.7` | Maximum inner hole proportion before treating as noise/thin wire |
| `DONUT_CIRCULARITY_MIN` | `0.5` | Minimum roundness (`0..1`) required for donut classification |

---

> [Previous: Data Flow](01-data-flow.md) | [Repository Home](../README.md) | [Next: Grasp Planning](03-grasp-planning.md)
