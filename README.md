> **About this fork.** This is my copy of our team's code for the **MATE ROV 2026 competition (Ranger class)**, team The Orcas. The original is [BMWareSPEEDY/MATEROV_26_codes](https://github.com/BMWareSPEEDY/MATEROV_26_codes), and credit is shared with the whole team.
>
> **Result:** MATE ROV India national champions 2026 (Ranger class), and the **Sharkpedo Legacy Award** for open-source design and innovation at the MATE ROV World Championship 2026 (US$500 prize), chosen from 86 teams worldwide (college teams included). In 2025, as the Bangalore Bullsharks, we were also national champions and received the US Navy coin at the World Championship in Alpena, Michigan.
>
> **My part:** the ESP32 vehicle-control firmware (`firmware/code/code.ino`, 6-thruster mixer), the profiling-float firmware (`firmware/buoy_30sechold/buoy_30sechold.ino`), the mission scorer (`mate_scorer.html`) and the printed parts in `3D MODELS/` (thruster guards, vertical support, camera holder).
>

# MATE ROV 2026 — Competition Software & Telemetry Suite

![ORCA Mark I, our 2026 ROV, underwater](assets/images/orca_mark_1.jpg)
<sub>ORCA Mark I, our 2026 ROV.</sub>

Software, embedded control firmware, computer vision pipelines, and CAD generation tools built for the **MATE ROV 2026 Competition** (Ranger Class).

## Videos

From our team channel, **[The Orcas on YouTube](https://www.youtube.com/@TheOrcasMATEROV)**:

**2026 season**

- ▶️ [ORCA Mark I, our 2026 ROV](https://youtu.be/1FSzK9ZOGxU)
- ▶️ [Our Round 1 at Nationals 2026](https://youtu.be/XRKvQqTCfb0)
- ▶️ [Vertical profiling complete](https://youtu.be/QwxjAXXLbzU)

**2025 season**, with our earlier ROV, Leviathan Mark I

- ▶️ [Round 1 at Nationals 2025](https://youtu.be/VV-UYJSZtUk)
- ▶️ [First testing of Leviathan Mark I](https://youtu.be/kw7FJIsqUBE)
- ▶️ [Explaining Leviathan Mark I](https://youtu.be/N-voDfOjJSk)
- ▶️ [Float testing](https://youtu.be/ue82DBsWPnY)
- ▶️ [Frame building](https://youtu.be/igI_M96dlhI)
- ▶️ [Control box testing](https://youtu.be/D80Mi5tnbdI)

> **Note:** For educational and competition evaluation purposes.

---

## Overview

This repository houses the full software stack supporting mission tasks across robotics control, computer vision, photogrammetry, and telemetry:

- **Task 1.2 — Coral Garden Measurement & CAD Modeling:** Photogrammetric measurement tool with a zoom window to calculate unknown pipe dimensions from underwater optical reference frames, alongside parametric OpenSCAD/STL generator scripts for structural reproduction.
- **Task 4.2 — Invasive Species Detection:** Custom YOLOv8 pipeline for identifying European Green Crabs with single-image inference and a live camera feed you can grab frames from (Apple Silicon GPU or CPU).
- **Vehicle Control Firmware (`firmware/code/code.ino`):** ESP32 flight controller software implementing a 6-thruster holonomic drive vector mixer from 4-channel RC PWM inputs with interrupt-driven pulse width timing.
- **Autonomous Profiling Float Firmware (`firmware/buoy_30sechold/buoy_30sechold.ino`):** Dual-cycle depth profiling buoy running MS5837 pressure sensor feedback via I2C, staged thruster depth-hold state machine, and Bluetooth telemetry streaming.
- **Ranger Class Mission Scorer (`mate_scorer.html`):** Standalone zero-dependency HTML5/CSS/JS mission score tracking and penalty calculation cockpit.
- **3D Printable Components (`3D MODELS/`):** Production STLs for thruster propeller guards, vertical supports, and camera mounts.

---

## Repository Structure

```
├── 3D MODELS/              # Production ROV STL models (thruster guards, mounts)
├── assets/
│   ├── cad/                # OpenSCAD source scripts and CAD references
│   ├── crab_detection/     # Training dataset, data.yaml, and trained model weights (best.pt)
│   ├── images/             # High-resolution underwater camera test captures
│   └── stl/                # Reference coral garden and frame STLs
├── docs/                   # Detailed subsystem documentation
│   ├── hardware-and-firmware.md  # Thruster mapping, pinouts, and float state machine
│   ├── vision-and-cv.md          # YOLOv8 pipeline and photogrammetric measurement
│   └── cad-and-mechanics.md      # Parametric models and 3D printable parts
├── firmware/
│   ├── code/               # ESP32 6-thruster vector mixer firmware
│   └── buoy_30sechold/     # ESP32 autonomous profiling float firmware
├── mate_scorer.html        # Interactive MATE Ranger Class mission scoring tool
├── README.md               # Repository entry point
├── requirements.txt        # Python packages
└── src/
    ├── main.py             # Interactive CLI launcher
    ├── crab_detection/     # YOLOv8 training and inference scripts
    └── pipe_measurement/   # Photogrammetry and parametric OpenSCAD scripts
```

---

## Quickstart

### Prerequisites

- Python 3.9+
- [OpenSCAD](https://openscad.org/) (optional, required only for parametric STL compilation)
- Arduino IDE or CLI with `esp32` board definitions 3.x and `ESP32Servo`, `MS5837` libraries

### Environment Setup

```bash
# Clone the repository
git clone https://github.com/Anvay2011/MATEROV_2026.git
cd MATEROV_2026

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Launch Interactive Suite

```bash
python3 src/main.py
```

This launches the top-level menu to trigger:
1. `measurement_tool.py` — Optical calibration and pipe measurement
2. `inference.py` — YOLOv8 single image crab detection
3. `live_inference.py` — Live camera feed; press space to run detection on the current frame
4. `3D_model_gen.py` — Parametric SolidPython generation of Coral Garden structures (needs a Mac path and two folders first, see [CAD & Mechanical Design](docs/cad-and-mechanics.md#before-you-run-it))

The menu starts each tool with the `python3` command. On Windows that may not be your virtual environment's Python; if a package is reported missing, run the script directly, for example `python src/pipe_measurement/measurement_tool.py`.

---

## Subsystem Details

### 1. Computer Vision & Photogrammetry (`src/`)
- **Pipe Length Measurement:** Interactive OpenCV tool (`measurement_tool.py`) with a 4× zoom window for placing points. Users calibrate reference scale (e.g. 10 cm tile) and accurately calculate target pipe lengths in the pool.
- **YOLOv8 Crab Detection:** Target detection (`inference.py` / `live_inference.py`) fine-tuned on custom datasets for underwater European Green Crab recognition. Exports confidence scores and detection snapshots. The training set is small (18 images, made from a handful of originals) and there was no separate validation set, so its accuracy on new images has not been measured.

### 2. Embedded & ROV Control (`*.ino`)
- **Vector Thruster Mixer (`firmware/code/code.ino`):** Interrupt-based RC PWM reader (channels 1–4) driving 6 ESCs. Computes forward/back, strafe, yaw, and vertical thrust components with deadzone filtering and signal safety clamps. There is no signal-loss failsafe: if the RC signal stops, the last stick position stays active.
- **Autonomous Profiling Float (`firmware/buoy_30sechold/buoy_30sechold.ino`):** Simulates an oceanographic profiling float across two dive cycles: submerging to 1.0 m, holding for 30 seconds via dynamic thruster pulsing, ascending to 0.4 m, holding, resurfacing, and offloading log packets over Bluetooth Serial.

### 3. Mission Scorer (`mate_scorer.html`)
**[Open the scorer in your browser](https://anvay2011.github.io/MATEROV_2026/mate_scorer.html)**, or open `mate_scorer.html` from a copy of this repo, to calculate score tallies across:
- Primary missions (Coral Garden, Biofouling & Invasive Species, Floats)
- Safety checks, run times, and penalty points
- A live total for each station. To start again, reload the page.

---

## Documentation

For deep-dive documentation on individual subsystems, see:
- [Hardware & Firmware Guide](docs/hardware-and-firmware.md)
- [Vision & Photogrammetry Guide](docs/vision-and-cv.md)
- [CAD & Mechanical Design](docs/cad-and-mechanics.md)

---

## License

Created for the MATE ROV Competition 2026. MIT, see [LICENSE](LICENSE).
