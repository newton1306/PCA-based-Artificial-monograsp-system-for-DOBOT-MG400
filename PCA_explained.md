# Principal Component Analysis (PCA) for Robotic Grasping

> [Home](README.md) | [Grasp Planning](doc/03-grasp-planning.md) | [Development Evolution](problem_timeline.md)

An intuitive and mathematical guide to how **Principal Component Analysis (PCA)** determines optimal gripper orientation and opening width from 2D object contours without neural-network training.

---

## What Is PCA?

**Principal Component Analysis (PCA)** is a linear algebra technique that finds the orthogonal axes along which a set of points exhibits maximum and minimum spatial variance.

For robotic grasping from an overhead camera, PCA identifies two perpendicular axes from an object's 2D contour points:

- **Major Axis (Eigenvector 1):** Direction of maximum object elongation (longest span).
- **Minor Axis (Eigenvector 2):** Direction perpendicular to the major axis (narrowest span).

---

## Intuition: Grasping a Pen on a Table

When a human picks up an elongated object such as a pen or rectangular block, they instinctively place their fingers **across the narrow dimension** (perpendicular to the length) rather than trying to span the full length:

```mermaid
flowchart LR
    P["Contour Points (x, y)"] --> C["Center at Mean (cx, cy)"]
    C --> COV["2x2 Covariance Matrix"]
    COV --> EIG["Eigendecomposition"]
    EIG --> V1["Major Axis (max variance)"]
    EIG --> V2["Minor Axis (min variance)"]
    V1 --> ANG["Grasp Angle = angle(Major) + 90 deg"]
    V2 --> WID["Grip Width = span along Minor Axis"]
```

- **Grasp Orientation:** Parallel to the **Minor Axis** (perpendicular to the Major Axis), so the two gripper jaws close across the narrowest stable cross-section.
- **Grip Width:** Distance between the minimum and maximum contour projections onto the Minor Axis.

---

## Step-by-Step Algorithm

### 1. Extract Contour Points

Collect the $(x, y)$ boundary points from the object's convex hull contour (`N x 2` float64 array):

```python
pts = contour.reshape(-1, 2).astype(np.float64)
```

### 2. Compute Centroid & Mean-Center

Shift the coordinate origin to the object's centroid $(\bar{x}, \bar{y})$:

```python
mean = np.mean(pts, axis=0)
pts_centered = pts - mean
```

### 3. Compute the $2 \times 2$ Covariance Matrix

The covariance matrix captures spread along $X$, spread along $Y$, and how $X$ and $Y$ vary together:

$$
\text{Cov} = \begin{bmatrix}
\text{var}(X) & \text{cov}(X, Y) \\
\text{cov}(X, Y) & \text{var}(Y)
\end{bmatrix}
$$

where:

$$
\text{var}(X) = \frac{1}{n - 1} \sum_{i=1}^{n} (x_i - \bar{x})^2, \quad
\text{cov}(X, Y) = \frac{1}{n - 1} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})
$$

```python
cov = np.cov(pts_centered.T)
```

### 4. Solve for Eigenvalues and Eigenvectors

Solve the eigenvalue equation:

$$
\text{Cov} \cdot \vec{v} = \lambda \cdot \vec{v}
$$

- $\vec{v}$ (**Eigenvector**): Unit direction vector of a principal axis.
- $\lambda$ (**Eigenvalue**): Variance magnitude along that axis.

Sort eigenvalues in descending order ($\lambda_1 \ge \lambda_2$) to assign `major` ($\vec{v}_1$) and `minor` ($\vec{v}_2$):

```python
eigenvalues, eigenvectors = np.linalg.eig(cov)
idx = np.argsort(eigenvalues)[::-1]
eigenvectors = eigenvectors[:, idx]

major = eigenvectors[:, 0]  # Longest span
minor = eigenvectors[:, 1]  # Narrowest span
```

### 5. Derive Grasp Angle & Opening Width

Project the centered points onto `minor` to measure the object's grasp width in millimeters (`PIXELS_PER_MM`), and rotate `90` degrees from the major axis so the gripper jaws close across the minor axis:

```python
angle = np.degrees(np.arctan2(major[1], major[0]))
grasp_angle = normalize_angle(angle + 90)  # Normalized to [-90, 90] deg

proj = np.dot(pts_centered, minor)
width_mm = (np.max(proj) - np.min(proj)) / pixels_per_mm
```

---

## Comparison with Alternative Grasp Methods

| Method | Strengths | Limitations | Role in This Project |
| :--- | :--- | :--- | :--- |
| **Axis-Aligned Bounding Box** | Trivial to compute | Ignores object rotation angle | Unused |
| **Minimum-Area Rectangle (`minAreaRect`)** | Provides box angle and dimensions | Sensitive to asymmetric protrusions on non-rectangular shapes | Fallback when contour has `< 5` points or width exceeds `54 mm` |
| **PCA (This System)** | Deterministic, `~1-2 ms` CPU time, no training data, captures true mass distribution | Undefined orientation on perfect circles; inappropriate for hollow rings | Primary strategy for all solid objects |
| **Deep Learning Grasp Models** | Generalizes across complex clutter when domain-matched | Requires GPU/training; fragile under camera/gripper domain mismatch | Replaced after Phase 1 trials (see [Development Evolution](problem_timeline.md)) |

---

## Known Limitations & Mitigations

| Limitation | Cause | Mitigation in This System |
| :--- | :--- | :--- |
| **Circular Solid Objects** | $\lambda_1 \approx \lambda_2$, so axis direction is arbitrary | Symmetry means any angle yields an equivalent valid grasp |
| **Donut / Hollow Rings** | PCA treats the ring as a solid disc spanning the outer diameter | Handled separately by **Donut Detection + Radial Edge Grasping** (see [Grasp Planning](doc/03-grasp-planning.md)) |
| **Noisy Contours** | Glare, shadows, or reflections distort boundary points | Mitigated with `5x5` morphological opening/closing and `cv2.convexHull()` |
| **Overlapping Objects** | Merged contours shift centroid and principal axes | Ensure physical separation between objects in the workspace |

---

## References

- [Wikipedia: Principal Component Analysis](https://en.wikipedia.org/wiki/Principal_component_analysis)
- [OpenCV: Contour Features](https://docs.opencv.org/4.x/dd/d49/tutorial_py_contour_features.html)
- [NumPy Linear Algebra (`np.linalg.eig`, `np.cov`)](https://numpy.org/doc/stable/reference/routines.linalg.html)
- [Project Grasp Planner Implementation Details](doc/03-grasp-planning.md)
