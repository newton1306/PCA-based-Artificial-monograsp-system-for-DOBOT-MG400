# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [v2.0.0] - 2026-12-07

### Added
- `LICENSE` (MIT License) for open-source distribution.
- `CHANGELOG.md` documenting repository release milestones.
- Cross-document navigation bars and a centralized Documentation Hub in `README.md`.

### Changed
- **Full Documentation Overhaul (English):** Translated all architecture guides (`doc/`), `PCA_explained.md`, `problem_timeline.md`, notebook instructions, and firmware comments into clean, consistent English.
- **Professional Formatting:** Removed all emojis across documentation, notebooks (both source cells and preserved execution outputs), and ESP32 firmware; replaced all ASCII-art diagrams with Mermaid flowcharts, sequence/state diagrams, Markdown tables, and LaTeX equations.
- **Technical Accuracy Sync:**
  - Corrected LIDAR hardware references from `VL53L0X (I2C)` to **Benewake TF-Luna (UART2 on GPIO16/GPIO17 at 115200 baud)** and documented servo pins (`GPIO12`, `GPIO13`) and serial commands (`O`, `C`, `G<angle>`, `L`, `?`) to match `esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino`.
  - Updated `Z_FLOOR = -63`, `Z_SAFE = 150` safe vertical approach/lift sequence, and `calibration_values_v13.txt` output naming to match `15_use_this_auto_pick_v15.ipynb` and `calibrate_for_v15.ipynb`.
  - Fixed PCA grasp axis wording (`README.md`) to match the actual implementation (gripping across the minor/narrow axis, perpendicular to the major axis).
  - Fixed broken demo video link and actual firmware filename (`esp32_gripper_lidar_v11.ino`) in `README.md`.
- **Deduplication:** Streamlined `README.md` into an executive landing page and assigned clear single-responsibility scopes across `doc/00` through `doc/07`.
- **Repository Hygiene:** Added `desktop.ini` and `.agents/` to `.gitignore`.

### Note
- Functional Python logic, OpenCV pipelines, grasp algorithms, calibration values, and ESP32 firmware behavior remain unchanged from `v1.0.0`.

---

## [v1.0.0] - 2026-12-07

### Added
- Initial archived release of the v15 Autonomous Pick-and-Place pipeline (`15_use_this_auto_pick_v15.ipynb`).
- Calibration notebook (`calibrate_for_v15.ipynb`) and calibrated Homography matrix (`homography_matrix.npy`).
- ESP32 dual-servo gripper + TF-Luna UART LIDAR firmware (`esp32_gripper_lidar_v15/esp32_gripper_lidar_v11.ino`).
- Original Thai/bilingual workflow documentation (`doc/`), `PCA_explained.md`, and `problem_timeline.md`.
