# Physora Roadmap

**English** | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md)

[Overview](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) · [Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) · [GitHub Repository](https://github.com/Paulzhang2023/Physora)

**Physora 0.2 is a system-level milestone.** Starting with SDK 0.31.0, all workspace packages share one version. Earlier entries retain their original versions.

---

## Physora 0.2 · Curved Motion & Trajectory Planning

| Track | Stage & Priority | Core Objectives |
| :--- | :--- | :--- |
| Decoupled Path & Timing | 0.12.4 ~ 0.12.5 · P0 | Independent spatial curves, automatic corner speed limits, smooth pass-through, and explicit stop control |
| Constrained Speed & Online Retargeting | 0.12.5 / 0.12.8 · P0/P1 | Smooth start/stop within strict speed and acceleration limits, multi-axis synchronization, and seamless live replanning |
| Spatial Pose Trajectories | 0.12.6 · P0 | Shared time base for translation and rotation with continuous motion across large-angle and pure rotations |
| Global Multi-Waypoint Smoothing | 0.12.7 · P1 | Automatic globally smooth trajectories across waypoints with boundary conditions and progressive safety-corridor support |

---

## Engineering Foundation & Interactive Control

| Stage | Core Deliverables |
| :--- | :--- |
| **0.12.1 ~ 0.12.2** | Low-allocation solver optimization, high-frequency stability verification, and numerical consistency regression |
| **0.12.3** | Evaluation of optional Rust/WASM acceleration prototypes for high-concurrency workloads while keeping pure TypeScript as the default |
| **0.13** | Spatial compliance and hybrid force/position control (normal force regulation + tangential path tracking) |
| **0.14** | Continuous contact tracking, deformation adaptation, and relative-motion sensing on complex dynamic surfaces |
| **0.15** | Multi-axis force/torque feedback, friction response, and multi-contact load distribution |
| **0.16** | Dual-arm / multi-effector coordinated grasping, closed-loop constraints, and dynamic obstacle replanning |
| **0.17** | Inertia, momentum, and dynamic balance control |

---

## Current Progress

- **0.12.1 ~ 0.12.2**: Completed high-frequency solver optimization and numerical consistency regression. Median 120 Hz solve times dropped substantially while preserving historical outputs. [See Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)
- **0.12.3**: Optional native/WASM batch kernel evaluation remains planned; zero-toolchain pure TypeScript remains the default.
- **0.12.4**: Completed local prototypes for spatial curve paths, automatic corner speed limiting, pose trajectories, and multi-waypoint smoothing.
- **0.12.5**: Completed closed-loop pose trajectory following with the multi-joint solver across 60 / 120 / 240 Hz, varied arm dimensions, and fixed-foot full-body scenarios, with **138 tests passing**. [See Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)
- **Avatar 0.1 / Expression 0.1** · Character retargeting and expressions. Next steps include more rig mappings, body measurements and clothing deformation.
- **Avatar 0.2** · Shoulder assistance and gaze tracking · Both arms use their own measured lengths. Relative gestures ease through changes of direction, while world targets stay fixed. Eyes lead the head visually without changing physical contacts.
- **Avatar 0.3** · Switching characters during a step · Select a compatible GLB to fit the full-body solver to its height and arm lengths. Switching preserves the world target and step phase. Leg lengths still scale with height.
- **Avatar 0.4** · Body calibration and continuous walking · The solver uses measured torso and leg dimensions. Characters can switch mid-walk, change cadence and stop with both feet together on level ground. Close garments can inherit skin weights and supported body shapes.
- **Motion 0.13** · Pose planning and hybrid contact · A shared pose path drives different arm lengths, joint limits and human proportions. Relative gestures can use smaller approved displacements. Contact tracking follows the surface tangent and regulates normal force.
- **Motion 0.13.1** · Corridors and live replanning · The planner checks the entire tool-centre curve against each inset box. Changing the goal preserves translation through jerk and rotation through angular acceleration. A rejected change leaves the current route intact.
- **Motion 0.14 / 0.15** · Moving surfaces and contact forces · 0.14 tracks material points as a mesh deforms. 0.15 adds stick and slip, force and torque feedback, and constrained load sharing across point contacts.
- **Motion 0.16 / 0.17** · Dual-arm transport and dynamic balance · 0.16 coordinates two grasp sites and replans after braking. 0.17 uses link inertia, momentum and ground reactions to check stability at each step.
- **Motion 0.18 / 0.19** · Actuator limits and contact transitions · 0.18 checks actuator loads. 0.19 checks collisions during motion and coordinates pickup, transport and release.
- **Motion 0.20** · Motion commands and batch execution · A shared queue runs pickup, transport and release from chained calls or JSON. The benchmark compares TypeScript, native Rust and WebAssembly.
- **Motion 0.21 / 0.22** · Task graphs and shared loads · 0.21 adds conditional branches, timed gates and pause/resume. In 0.22 independent rigs share one payload. All joint updates commit together after checking contact forces, drive limits, support and selected link collisions.
- **Motion 0.23** · Standing dynamics and muscle recruitment · The solver applies ground reactions to the feet and estimates muscle activation from joint torque, fibre length and speed. Infeasible steps leave the pose unchanged.
- **Motion 0.24** · Rust and WebAssembly kernels · The tests compare motion calculation speed across different execution environments.
- **Motion 0.25** · Language instructions and motion validation · A constrained Chinese and English grammar or an optional model adapter proposes a crate transfer. The demo checks a fresh simulation before enabling playback.
- **Motion 0.25.1** · Motion DSL v1 and planner contracts · The host supplies the goal, current state and available capabilities. A future planner can propose an action graph or choose how to decompose and revise the task.
- **Motion 0.26** · Three arms move a 6 kg load through a 90° turn. A swept collision blocks the whole step.
- **Motion 0.27** · Actor plugins validate DSL arguments, expand commands and can veto a step.
- **Motion 0.28** · Nearby actors and teammates stay together. Independent groups run in parallel and commit as one frame.
- **Motion 0.29** · Optional swept spheres detect first contact across groups during linear motion and block the entire step.
- **Motion 0.30** · Scene snapshots support branching. Replay checks rejected steps as well as accepted ones and reports the first mismatch.
- **SDK 0.31.0** · Trajectory, control, dynamics, scene execution, DSL and compute kernels now have separate packages. Motion preserves the previous entry points. Avatar no longer depends on Motion.
- **Physora 0.3** · Current priority: precision control and closed-loop contact. The results below are from software simulations without hardware calibration.

---

## Engineering admission criteria

1. Give each package one clear core responsibility and document its scope.
2. General computation must stay independent of medical, human-model and rendering layers. Domain adapters may depend on computation only in that direction.
3. Before implementing a feature, identify its owning module, required dependencies and dependency direction.
4. Install the actual archive of every publishable package in an isolated consumer project and exercise its public entry points without workspace links.
5. Every new module must pass architecture boundary checks. Declare allowed dependencies for new packages. Reject cycles and dependencies from public packages to private ones.
6. Prioritize composability, replaceability, testability and backward compatibility. Test existing usage when changing public APIs. Document the impact and migration path for unavoidable breaking changes.

---

## Ongoing Engineering Standards

- **Determinism & Reproducibility**: Bitwise-reproducible results under identical version, runtime, and step size, with explicit cross-platform tolerance bounds.
- **High-Frequency Benchmarks**: Continuous coverage across 60 / 120 / 240 Hz from single chains to large multi-chain workloads, tracking tail latency and memory overhead.
- **Module Decoupling**: Core motion, rig, and surface packages remain zero-renderer-dependency and independently packable.

---

## Licensing & Release Plan

- **Free Tier**: Free for individuals, academic research, and **small teams of 10 people or fewer (≤ 10 people)**.
- **Commercial License**: Required for **teams or organizations of more than 10 people (> 10 people)**. Please contact [@Paulzhang2023](https://github.com/Paulzhang2023).
- The formal `LICENSE` file and npm packages will be published alongside the source release once core API contracts stabilize.
