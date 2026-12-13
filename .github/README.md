# Physora

**Renderer-independent headless 3D motion, kinematics & soft-contact engine for TypeScript.**

**English** | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

---

## What is Physora?

Physora is not another 3D rendering engine. It is the missing **motion control, inverse kinematics, and soft-contact simulation kernel** for Web 3D and engineering applications.

It lets developers describe robotic arms, human skeletons, closed-loop linkages, and deformable contact surfaces with a single headless, deterministic TypeScript architecture—running offline in **Node.js** for batch verification or driving **Three.js / WebGPU** and other renderers in real time.

* **Zero renderer lock-in**: Core packages (`rig`, `surface`, `motion`, `human`) have no browser or rendering dependencies.
* **Built for engineering workloads**: Designed for web robotics & teleoperation, lightweight Embodied AI headless verification, industrial digital twins, and medical/wearable soft-contact simulation.

---

## Architecture & Modules

| Module | Core Capabilities |
| :--- | :--- |
| **`@physora/motion`** | Decoupled geometric path & time-scaling (cubic splines / Bézier / arcs, arc-length inversion, curvature speed limits), 7-segment S-curve & multi-axis phase sync, SE(3) pose trajectories (SO(3) rotation splines / screw interpolation), Minimum-Jerk/Snap optimization, `PoseFollower`, configuration-space planning, and implicit force-control axis |
| **`@physora/rig`** | Zero-dependency tree & closed-loop rigs, 6-DOF task-space QP-IK, free-spin pointing, task priorities, distance velocity-damper guards, and continuous capsule sweep collision checking (`sweepCapsules`) |
| **`@physora/human`** | Standalone human rig presets (81-node full body / 25-node simplified), parametric body & limb dimensions, and fixed-foot or single-step whole-body reach coordination |
| **`@physora/surface`** | Zero-dependency dynamic triangle-mesh BVH spatial queries & continuous anti-tunneling sweep, tangential stick-slip drag (`MeshDrag`), multi-layer Kelvin–Voigt viscoelastic pads (`LayeredPad`), and deformable solid contact reactions |
| **`@physora/core` & Adapters** | Fixed-timestep simulation loop, `@physora/rapier` (Rapier WASM rigid-body impulse coupling), and `@physora/three` (GLB skeleton binding & render interpolation) |

---

## Verified Local Baseline (Physora 0.2 in Progress)

Current development focuses on **Physora 0.2** (decoupled curve trajectories, closed-loop `TaskRig` pose following, and upcoming hybrid force/position control):

* **Automated verification**: **138 unit tests passing** across trajectories, pose following, global QP-IK, closed-loop constraints, dynamic meshes, and layered soft materials, plus desktop and mobile browser smoke checks.
* **High-frequency solver benchmarks** (Apple M5 Pro · Node.js 24.24.0 · software simulation):
  * **0.38 ms** median per tick at 120 Hz for 20 serial chains at full extension;
  * **0.61 ms** median per tick at 120 Hz for 81-node full-body human QP-IK;
  * **`PoseFollower` + `TaskRig`** (60 / 120 / 240 Hz): **< 0.5 mm** peak position tracking error on robotic arms and 1.55 m / 1.85 m fixed-foot human reaches, with foot drift at floating-point precision (~10⁻¹⁵ m).

See [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) for detailed benchmark tables and [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) for upcoming milestones.

> Note: This repository currently publishes the project overview, roadmap, and local validation logs. Public source release and npm packages are in preparation. All measurements are from software simulations.

---

## Licensing & Commercial Use

Physora adopts a small-team-friendly dual-tier licensing model (the formal `LICENSE` text will be published alongside the source release):

* **Free Tier**: Free for individuals, academic research, and **small teams of 10 people or fewer (≤ 10 people)**.
* **Commercial License**: Required for **teams or organizations of more than 10 people (> 10 people)** for production, commercial product integration, or large-scale internal deployment.

For commercial licensing, custom solvers, or enterprise support, please contact the author directly on GitHub: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (or open an Issue in this repository).
