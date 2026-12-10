# Helicopter-Assisted Transmission Tower Docking Simulation

> **Technical Showcase & Live System Demo**  
> *Unreal Engine 5.3 (C++) · Multi-Process Python · CUDA YOLO-Pose + Dynamic PnP · 4×4 UWB+IMU 6-DoF Fusion*

*Note: Full Unreal Engine source code, 3D assets, and model weights are kept private pending journal paper publication. This repository hosts the system overview, live demonstration video, and verified quantitative benchmarks.*

https://github.com/user-attachments/assets/c7aa4271-05d7-42c9-9515-210af6db6565

---

## Live System Demo (72 s, 1080p)

<!--
How to embed your video on GitHub:
1. Open this README.md in GitHub's web editor (or open any Issue comment box in this repo).
2. Drag and drop your compressed demo MP4 (< 10 MB) into the editor to generate a GitHub video URL,
   OR paste your YouTube (Unlisted) / Bilibili link below.
3. Replace the placeholder line below with the generated video link.
-->

> **[Demo Video Placeholder — Drag & Drop MP4 (< 10 MB) Here or Paste YouTube / Bilibili Link]**

![5-Phase Live Demo Storyboard](assets/demo_storyboard.png)

### Demo Timeline
- **0:00 – 0:08 | Parametric Modular Tower (F6) & Mountainous Site**: Runtime C++ procedural tower generator (`Cat Head`, `Wine Glass`, `Dry Shape`, `Drum`, adjustable dimensions) in a separated three-zone mountainous construction site.
- **0:08 – 0:18 | Adaptive 4-Corner Sling Hookup**: Automatic 4-bridle sling attachment computed directly from each tapered section's upper steel corner geometry (zero floating anchors across wide and narrow sections).
- **0:18 – 0:32 | Long-Range Monocular Vision (CUDA YOLO-Pose + Dynamic PnP)**: Oblique belly camera (`-60° / 88° HFOV`) detecting standing `BASE` and 30 m slung `TOWER` simultaneously while rejecting staging-yard distractors.
- **0:32 – 0:60 | Near-Field Auto-Switch to 3-View UWB+IMU Precision Docking**: Automatic transition at `< 30 m` to top/front/side orthographic alignment views driven by live 4×4 UWB + IMU 6-DoF pose estimation and precision hover mode.
- **0:60 – 0:72 | Fault-Tolerant STALE Failsafe**: Stopping the external UWB solver triggers automatic `LIVE -> STALE` degradation within **0.59 s**, clearing stale guidance readouts so outdated estimates are never presented as live.

---

## System Architecture

```mermaid
flowchart LR
    subgraph UE["Unreal Engine 5.3 (C++ / RTX 3060)"]
        Scene["Parametric Modular Tower<br/>& Mountainous Site"]
        Sensors["Virtual Sensors<br/>Belly Cam + 4×4 UWB + IMU + Baro"]
        HUD["Standalone 2D Airborne<br/>Guidance Terminal (Dual-Window)"]
    end

    subgraph PY["Multi-Process Python Perception"]
        Vision["CUDA YOLO26n-Pose<br/>+ Dynamic-Geometry PnP"]
        UWB["6-DoF UWB+IMU LM Solver<br/>(Hot-Reload + Baro Z-Disambig + Fallback)"]
    end

    Scene --> Sensors
    Sensors -- "Atomic PNG +<br/>vision_model_geometry.json" --> Vision
    Sensors -- "TCP Protocol 5 +<br/>uwb_live_geometry.json" --> UWB
    Vision -- "Atomic JSON" --> HUD
    UWB -- "UDP UWB6 v2" --> HUD
```

**Engineering Design Principles:**
- **Strict Ground-Truth Isolation**: Simulation ground truth is logged independently for offline evaluation and never fed into perception solvers.
- **Dynamic Geometry Hot-Reload**: Changing tower dimensions or head types at runtime atomically updates both UWB anchor layouts and PnP 3D reference geometry.
- **Deterministic Repeatability**: Seeded experiments produce byte-identical outputs across runs, backed by 51 automated UE tests.

---

## Key Quantitative Benchmarks (RTX 3060 Laptop GPU)

| Subsystem | Metric / Scenario | Verified Result |
| :--- | :--- | :--- |
| **Near-Field UWB+IMU** | Docking zone (`≤ 2 m` gap) worst-case preset sway RMSE | **10.09 cm** (within 30 cm target) |
| **IMU Fusion Ablation** | Moderate sway: SO(3) attitude error / 4-pt P95 error | **0.890° → 0.639°** / **364.9 → 171.8 mm** |
| **IMU Packet-Loss Fallback** | 10% packet-loss valid output recovery (`uwb_imu`) | **90.00% → 98.33%** |
| **Long-Range Modular Vision** | Canonical corner ordering (`BASE` Pose AP50 / PnP MAE) | **4.35% → 97.42%** / **5.05 m → 1.57 m** |
| **Cross-Tower Generalization** | Unseen intermediate tower (`BASE` / `TOWER` Pose AP50) | **90.58% / 88.02%** (~2.0 m PnP MAE) |
| **Real-Time Rendering** | Standalone 1080p terminal / 3-process concurrent FPS | **142.16 FPS** / **71.18 FPS** (≥ 30 Hz) |
| **Perception Latency** | Online UWB+IMU solve / CUDA YOLO-Pose inference (mean) | **3.81 ms** / **28.25 ms** (≤ 500 ms) |
| **Fault Tolerance** | UWB / Vision disconnect `LIVE → STALE` trigger age | **0.51–0.59 s** / **1.09 s** |

---

## Interface & Scene Highlights

| Separated 3-Zone Site & New Helipad | Parametric Modular Tower Configurator (F6) |
| :---: | :---: |
| ![Site Overview](assets/valley_overview.png) | ![F6 Configurator](assets/f6_modular_tower.png) |

| Long-Range Dual Vision Detection (`BASE` & `TOWER`) | Near-Field 3-View UWB+IMU Guidance Terminal |
| :---: | :---: |
| ![Far Vision Terminal](assets/terminal_far_vision.png) | ![Near UWB Terminal](assets/terminal_near_uwb.png) |
