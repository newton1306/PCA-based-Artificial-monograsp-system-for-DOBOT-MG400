# State Machine

> [Previous: Grasp Planning](03-grasp-planning.md) | [Repository Home](../README.md) | [Next: Robot Control](05-robot-control.md)

`AutoPickStateMachine` governs hands-free pick execution so the robot only engages when an object remains stationary in the workspace, preventing accidental triggers while a user is placing items.

---

## State Diagram

```mermaid
stateDiagram-v2
    [*] --> IDLE: System Ready
    IDLE --> DETECTED: Target closest to frame center
    DETECTED --> IDLE: Object lost
    DETECTED --> DETECTED: Object moved (reset 4s timer)
    DETECTED --> STABLE: Stationary for 4.0 s
    STABLE --> COUNTDOWN: Immediate transition
    COUNTDOWN --> IDLE: Object lost or moved
    COUNTDOWN --> PICKING: 3.0 s elapsed (return "PICK")
    PICKING --> COOLDOWN: pick_v15() complete
    COOLDOWN --> IDLE: 3.0 s elapsed
```

---

## State Behavior & Visual Feedback

| State | Typical Duration | Header Color (BGR) | Overlay Message | Purpose |
| :--- | :---: | :--- | :--- | :--- |
| `IDLE` | Continuous | `(100, 100, 100)` Gray | `Scanning...` | Scans frame and picks target closest to `FRAME_CENTER (320, 240)` |
| `DETECTED` | `0 - 4.0 s` | `(0, 200, 255)` Orange | `Detected! <pct>%` | Tracks position & area; renders stability progress ring (`0-100%`) |
| `STABLE` | Instant | `(255, 200, 0)` Cyan | `Hold still...` | Stability threshold reached; initializes countdown timer |
| `COUNTDOWN` | `0 - 3.0 s` | `(0, 128, 255)` Orange-Red | `Countdown <t>s` | Final pre-pick warning ring before robot motion starts |
| `PICKING` | `~25 - 32 s` | `(0, 0, 255)` Red | `Picking...` | Executes `pick_v15()`; vision updates are paused during physical pick |
| `COOLDOWN` | `3.0 s` | `(128, 128, 128)` Gray | `Cooldown` | Prevents immediate re-triggering on user hands or robot return motion |

---

## Stability Verification (`is_same_object`)

On every camera frame during `DETECTED` and `COUNTDOWN`, the tracked target is compared against the previous frame's center and area:

```python
def is_same_object(self, obj):
    dx = abs(obj['center'][0] - self.tracked_center[0])
    dy = abs(obj['center'][1] - self.tracked_center[1])
    area_diff = abs(obj['area'] - self.tracked_area) / max(self.tracked_area, 1)
    return (
        dx < AUTO_POSITION_TOLERANCE
        and dy < AUTO_POSITION_TOLERANCE
        and area_diff < AUTO_AREA_TOLERANCE
    )
```

- **If moved in `DETECTED`:** Resets `detect_time` and recomputes `selected_grasp`.
- **If moved in `COUNTDOWN`:** Resets state machine back to `DETECTED` (via timer reset on next frame or `IDLE` if lost).

---

## Configuration Parameters

| Constant | Default | Description |
| :--- | :---: | :--- |
| `AUTO_STABLE_TIME_SEC` | `4.0 s` | Required stationary duration before countdown |
| `AUTO_COUNTDOWN_SEC` | `3.0 s` | Countdown warning duration before robot triggers |
| `AUTO_POSITION_TOLERANCE` | `20 px` | Maximum allowed centroid drift along X or Y |
| `AUTO_AREA_TOLERANCE` | `0.15` | Maximum allowed relative contour area change (`15%`) |
| `AUTO_COOLDOWN_SEC` | `3.0 s` | Post-pick delay before scanning resumes |
| `AUTO_MODE_ENABLED` | `True` | Startup mode (`A` key toggles `AUTO` / `MANUAL`) |

---

> [Previous: Grasp Planning](03-grasp-planning.md) | [Repository Home](../README.md) | [Next: Robot Control](05-robot-control.md)
