# Physora

**Renderer-independent headless 3D motion, kinematics & soft-contact engine for TypeScript.**

**English** | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

---

## What is Physora?

Physora is a lightweight, renderer-independent **3D motion control, kinematics, and soft-contact simulation engine** for TypeScript.

It lets developers drive robotic arms, human skeletons, industrial linkages, and deformable contact surfaces with a unified headless and deterministic architecture—running offline in **Node.js** for batch verification or powering **Three.js / WebGPU** and other renderers in real time.

* **Zero renderer lock-in**: Core motion, rig, and surface packages have no browser or rendering dependencies.
* **Built for engineering workloads**: Designed for web robotics & teleoperation, lightweight Embodied AI headless verification, industrial digital twins, and interactive soft-contact simulation.

---

## Core Architecture

| Module | Overview |
| :--- | :--- |
| **`@physora/motion`** | Smooth spatial curve trajectories, automatic corner speed control, pose trajectory coordination, multi-axis synchronization, closed-loop trajectory following, obstacle avoidance, and force-controlled motion |
| **`@physora/rig`** | Zero-dependency generic rigs supporting tree and closed-loop mechanisms, multi-DOF inverse kinematics, task priorities, joint limits, and continuous collision prevention |
| **`@physora/human`** | Standalone human skeleton presets (full-body & simplified), parametric body/limb proportions, and whole-body reach coordination |
| **`@physora/surface`** | Zero-dependency dynamic mesh contact queries, anti-tunneling detection, tangential drag, multi-layer deformable materials, and contact force feedback |
| **`@physora/core` & Adapters** | Fixed-timestep simulation loop, rigid-body physics integration, and renderer adapters (such as Three.js & GLB retargeting) |

---

## Verified Local Baseline (Physora 0.2 in Progress)

Current development focuses on **Physora 0.2** (decoupled curve trajectories, closed-loop multi-joint pose following, and upcoming hybrid force/position control):

* **Automated verification**: **138 unit tests passing** across trajectories, pose following, multi-joint & closed-loop constraints, dynamic meshes, and soft materials, plus desktop and mobile browser checks.
* **High-frequency solver benchmarks** (Apple M5 Pro · Node.js 24.24.0 · software simulation):
  * **0.38 ms** median per tick at 120 Hz for 20 serial chains at full extension;
  * **0.61 ms** median per tick at 120 Hz for full-body 81-node human constraint solving;
  * **Closed-loop pose following** (60 / 120 / 240 Hz): **< 0.5 mm** peak position tracking error on robotic arms and 1.55 m / 1.85 m fixed-foot human reaches, with foot drift at floating-point precision (~10⁻¹⁵ m).

See [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) for version history and benchmarks, and [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) for upcoming milestones.

> Note: This repository currently publishes the project overview, roadmap, and local validation logs. Public source release and npm packages are in preparation. All measurements are from software simulations.

---

## Licensing & Commercial Use

Physora adopts a small-team-friendly dual-tier licensing model (the formal `LICENSE` text will be published alongside the source release):

* **Free Tier**: Free for individuals, academic research, and **small teams of 10 people or fewer (≤ 10 people)**.
* **Commercial License**: Required for **teams or organizations of more than 10 people (> 10 people)** for production, commercial product integration, or large-scale internal deployment.

For commercial licensing, custom solvers, or enterprise support, please contact the author directly on GitHub: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (or open an Issue in this repository).
