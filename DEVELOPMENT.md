# Physora Development Log

**English** | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ar.md)

[Overview](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) · [Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [GitHub Repository](https://github.com/Paulzhang2023/Physora)

This log tracks Physora's version milestones and local software simulation benchmarks (measured on Apple M5 Pro, Node.js 24; not yet calibrated against physical hardware).

---

## SDK 0.31.0

Two arms now check their moving links throughout the transfer. In a separate local test, a language model revised a rejected path after receiving collision feedback and a routing hint. The revised path passed simulation. The public demo uses offline rules.

Current priority: precision control and closed-loop contact. The results below are from software simulations without hardware calibration. Pickup and release now pause when the two docking points drift out of alignment. Contact tests at 60–240 Hz held a 12 N target within 2% after settling.

Starting with SDK 0.31.0, all workspace packages share one version. Earlier entries retain their original versions.

Trajectory, control, dynamics, scene execution, DSL and compute kernels now have separate packages. Motion preserves the previous entry points. Avatar no longer depends on Motion.

Boundary checks cover 16 packages. All 13 public package archives passed isolated offline installation and <!-- tests -->311<!-- /tests --> tests passed locally.

---

## Motion 0.29 / 0.30

**Motion 0.29** · Optional swept spheres detect first contact across groups during linear motion and block the entire step.

**Motion 0.30** · Scene snapshots support branching. Replay checks rejected steps as well as accepted ones and reports the first mismatch.

Two workers reproduced the serial run, including contact at 31.25% of the rejected step and a successful shorter retry.

---

## Motion 0.26 / 0.27 / 0.28

**Motion 0.26** · Three arms move a 6 kg load through a 90° turn. A swept collision blocks the whole step.

**Motion 0.27** · Actor plugins validate DSL arguments, expand commands and can veto a step.

**Motion 0.28** · Nearby actors and teammates stay together. Independent groups run in parallel and commit as one frame.

2,048 actors, 8 measured frames after warmup. Serial and four-worker results matched. Median ms per frame at 1 and 32 planar IK solves per actor respectively · `1 × IK  11.88 → 12.42 ms` · `32 × IK  86.30 → 30.83 ms`

---

## Motion 0.25.1 · Motion DSL v1 and planner contracts

The host supplies the goal, current state and available capabilities. A future planner can propose an action graph or choose how to decompose and revise the task.

An offline camera example rejected an obstructed path and validated a replacement. Both proposals were fixtures. The SDK checks request and scene identifiers and leaves model selection and retry policy to the host.

---

## Motion 0.25 · Language instructions and motion validation

A constrained Chinese and English grammar or an optional model adapter proposes a crate transfer. The demo checks a fresh simulation before enabling playback.

Of 48 grammar cases, 24 completed and replayed, 8 failed drive limits and 16 exceeded lift clearance. The model adapter used a mock service. Live model accuracy remains untested.

---

## Motion 0.24 · Rust and WebAssembly kernels

The tests compare motion calculation speed across different execution environments.

For 1,024 actors with 64 bones each, median transform time was 851 µs in TypeScript, 239 µs in resident WASM and 424 µs including copies. Optimized TypeScript was faster than WASM for 1,024 three-hinge targets. These timings exclude rendering.

---

## Motion 0.23 · Standing dynamics and muscle recruitment

The solver applies ground reactions to the feet and estimates muscle activation from joint torque, fibre length and speed. Infeasible steps leave the pose unchanged.

All 27 simulated 8 cm palm lifts completed across three bodies, 0–80 N downward force and 60–240 Hz. Minimum sampled support margin exceeded 44 mm. The fixed-base model uses synthetic muscle groups without clinical calibration.

---

## Motion 0.21 / 0.22 · Task graphs and shared loads

0.21 adds conditional branches, timed gates and pause/resume. In 0.22 independent rigs share one payload. All joint updates commit together after checking contact forces, drive limits, support and selected link collisions.

Two Cartesian stages completed all 54 simulated transfers with 3, 8 or 14 kg, three centre-of-mass offsets, two destinations and 60–240 Hz updates. After an interruption and a rejected step, the resumed run matched the uninterrupted trajectory. The payload stayed level and collision checks covered the lifting pads.

---

## Motion 0.20 · Motion commands and batch execution

A shared queue runs pickup, transport and release from chained calls or JSON. The benchmark compares TypeScript, native Rust and WebAssembly.

All 27 transfer cycles finished. Parallel and serial simulations agreed on the final positions, step counts and peak loads.

| IK × 1,024 | p50 (µs) | p95 (µs) |
| --- | ---: | ---: |
| TypeScript | 1009.2 | 1091.1 |
| Rust → WASM (direct) | 880.6 | 929.5 |
| Rust → WASM (copy) | 845.6 | 1012.5 |
| Rust (native) | 708.2 | 759.7 |

---

## Motion 0.18 / 0.19 · Actuator limits and contact transitions

0.18 checks actuator loads. 0.19 checks collisions during motion and coordinates pickup, transport and release.

All 27 simulated cycles completed with 3, 8 or 14 kg at 60–240 Hz. Peak lift demand per arm was below 78.88 N. Limiting each lift to 40 N stopped the 14 kg case during load transfer. The model assumes ideal docking and excludes intended contact pairs.

---

## Motion 0.16 / 0.17 · Dual-arm transport and dynamic balance

0.16 coordinates two grasp sites and replans after braking. 0.17 uses link inertia, momentum and ground reactions to check stability at each step.

All 27 simulations with 3, 8 and 14 kg payloads at 60–240 Hz completed the detour. The minimum sampled pressure-centre margin exceeded 25 mm. Swept clearance between the payload disc and the moving obstacle exceeded 20 mm. The sweep excludes arm links.

---

## Motion 0.14 / 0.15 · Moving surfaces and contact forces

0.14 tracks material points as a mesh deforms. 0.15 adds stick and slip, force and torque feedback, and constrained load sharing across point contacts.

In nine scans at 60–240 Hz with a 12 N target, peak force error after travel began was below 0.121 N. For two independent stages targeting 24 N total after 0.5 s of settling, peak errors were below 0.234 N in summed normal load and 0.078 N·m in its moment. This excludes drag moments.

---

## Motion 0.13.1 · Corridors and live replanning

The planner checks the entire tool-centre curve against each inset box. Changing the goal preserves translation through jerk and rotation through angular acceleration. A rejected change leaves the current route intact.

Nine gantry simulations at 60, 120 and 240 Hz switched exits mid-motion. The smallest sampled gap between the tool edge and its assigned boundary was 16.34 mm. This test covers the tool only.

---

## Motion 0.13 · Pose planning and hybrid contact

A shared pose path drives different arm lengths, joint limits and human proportions. Relative gestures can use smaller approved displacements. Contact tracking follows the surface tangent and regulates normal force.

Seven moving-surface simulations used a 12 N target. Once path time advanced, peak force error stayed below 0.242 N and probe centre error below 0.020 mm. The model uses a lumped two-layer pad. These results exclude initial contact and have no hardware calibration.

---

## Avatar 0.4 · Body calibration and continuous walking

The solver uses measured torso and leg dimensions. Characters can switch mid-walk, change cadence and stop with both feet together on level ground. Close garments can inherit skin weights and supported body shapes.

Two models stepped forward and back on each side. In 320 scans of the deformed mesh, sole height error stayed below 0.001 mm. These tests measure simulated geometry. Walking uses prescribed motion without dynamic balance or terrain adaptation.

---

## Avatar 0.3 · Switching characters during a step

Select a compatible GLB to fit the full-body solver to its height and arm lengths. Switching preserves the world target and step phase. Leg lengths still scale with height.

Four characters reached the same target in the browser. Across 18 simulated forward steps and returns on level ground, planted ankle drift stayed below 0.001 mm. This measures skeleton joints only. All 160 local tests passed.

---

## Avatar 0.2 · Shoulder assistance and gaze tracking

Both arms use their own measured lengths. Relative gestures ease through changes of direction, while world targets stay fixed. Eyes lead the head visually without changing physical contacts.

At 120 Hz, after 1.5 s, shoulder assistance reduced palm error from 25.02 to 4.09 mm for a 1.70 m rig reaching 0.68 m forward from shoulder level. All 151 local tests passed.

---

## Avatar 0.1 · Expression 0.1 · Human 0.13 — Character retargeting and expressions

Both human demos now offer two Rocketbox characters, Walker and a skeleton view. Compatible MPFB files can be opened locally. A face close-up shows gaze, blinks, smiles, jaw movement and eight mouth shapes. Breathing and sway affect presentation only.

145 local tests passed.

[Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) · MIT · Male Adult 04 / Female Adult 07

---

## Motion 0.12.6 & Rig 0.7.3 · Human character and tool-axis tracking

The two-arm and whole-body demos now drive a clothed 3D character from live joint poses. Toggle **Show character** to inspect the skeleton. Contact and reach metrics still use the solver skeleton.

Five-axis tracking preserves tool direction and permits free spin. All 140 local tests passed.

[Casual Walker · tevy](https://tevy.dev/models/casual-walker) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

---

## Motion 0.12.5 & Rig 0.7.2 · Closed-Loop Multi-Joint Pose Following

Connected spatial pose trajectories with the multi-joint motion solver so robotic arms and full-body skeletons can track 3D pose paths under joint limits, velocity/acceleration bounds, and safety guards.

- **Closed-loop tracking & fault isolation**: When joint rate limits cause lag, the reference clock automatically slows or pauses and reports a stall after timeout; safety-guard triggers or infeasible targets cleanly preserve the current pose and clock.
- **Flexible orientation constraints**: Supports relaxing local rotation when position tracking takes priority, preventing over-constrained stalls.

### Multi-Scenario Tracking Benchmarks (1 mm position / 0.003 rad rotation tolerance)

**Robotic arm across link lengths, joint speed limits, and lower bounds (120 Hz)**

| Case (arm length / lower limit / speed limit) | Status | Progress | Peak Position Error | Peak Rotation Error | Peak Joint Speed |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Standard arm (0.31 m / 0.1 / 2.0 rad/s) | Done | 100% | 0.170 mm | 8.3×10⁻⁶ rad | 0.966 rad/s |
| Long arm (0.39 m / 0.1 / 2.0 rad/s) | Done | 100% | 0.069 mm | 6.7×10⁻⁶ rad | 0.720 rad/s |
| Low speed (0.31 m / 0.1 / 0.55 rad/s) | Done | 100% | 1.664 mm | 5.1×10⁻⁴ rad | 0.550 rad/s |
| Tightened lower bound (0.31 m / 1.2 / 2.0 rad/s) | Stalled | 58.2% | 1.175 mm | 8.3×10⁻⁶ rad | 0.919 rad/s |
| Short arm (0.26 m / 0.1 / 2.0 rad/s) | Stalled | 61.8% | 2.010 mm | 1.2×10⁻⁵ rad | 2.000 rad/s |

All arm cases were also verified at 60 / 120 / 240 Hz: peak position error converges monotonically with higher frequency (standard arm: 0.243 mm at 60 Hz down to 0.134 mm at 240 Hz).

**Full-body human fixed-foot tracking (120 Hz)**

| Height / Case | Status | Progress | Peak Position Error | Peak Rotation Error | Foot Drift |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.55 m · Standard path | Done | 100% | 0.499 mm | 2.7×10⁻⁴ rad | ~1.0×10⁻¹⁵ m |
| 1.85 m · Standard path | Done | 100% | 0.379 mm | 2.5×10⁻⁴ rad | ~9.8×10⁻¹⁶ m |
| 1.55 m · Elevated target (strict orientation) | Stalled | 52.6% | 1.114 mm | 7.1×10⁻⁴ rad | ~8.1×10⁻¹⁶ m |
| 1.85 m · Elevated target (strict orientation) | Stalled | 53.9% | 1.153 mm | 8.1×10⁻⁴ rad | ~8.2×10⁻¹⁶ m |
| 1.55 m · Elevated target (free local rotation) | Done | 100% | 0.040 mm | 0.328 rad | ~1.4×10⁻¹⁵ m |
| 1.85 m · Elevated target (free local rotation) | Done | 100% | 0.032 mm | 0.283 rad | ~9.4×10⁻¹⁶ m |

- **Verification**: **138 automated tests passing**; established dual-tier licensing (free for individuals, academia, and teams ≤ 10 people; commercial license for teams > 10 people).

---

## Motion 0.12.4 · Spatial Curves & Pose Trajectory Prototype

Decoupled geometric path definition from speed scheduling and tool orientation, allowing corner speed limits and explicit stops to be adjusted without altering the underlying spatial curve.

### Corner Speed Comparison (~2.163 m curve, rest-to-rest)

| Lateral Acceleration Cap | Sampled Lateral Peak | Speed at Tightest Bend | Total Duration |
| :--- | :--- | :--- | :--- |
| 0.4 m/s² | 0.383 m/s² | 0.425 m/s | 4.270 s |
| 1.6 m/s² | 1.504 m/s² | 0.851 m/s | 2.924 s |

- **Capabilities**: Smooth spatial curves, automatic corner slowdown, explicit stops, multi-axis synchronization, and coordinated position/orientation planning.
- **Verification**: 132 automated tests passing, desktop and mobile browser checks passing, and 5 standalone packages verified offline.

---

## Physora 0.2 Baseline (Rig 0.7.1 · Motion 0.12.1 · Human 0.12.0 · Surface 0.11.0)

Established the Physora 0.2 roadmap and completed high-frequency solver optimization and stability verification:

- **Coverage**: Generic rigs support multi-DOF targets, pointing constraints, and closed-loop linkages (four-bar, fixed-foot reaching, dual-effector coordination); Human supports parametric body sizing and single-step reaching; Surface supports dynamic mesh contact, stick-slip, and deformable material response.
- **Performance (120 Hz, solve + logging only)**:
  - 20 serial chains at full extension: median frame time reduced from ~2.03 ms to **0.38 ms**;
  - 81-node full-body human constraint solving: median frame time reduced from ~1.33 ms to **0.61 ms**;
  - All five historical benchmark trajectories remained identical to pre-optimization hashes.
- **Verification**: 123 automated tests passing.

---

## Motion 0.11 · Geometric Adaptation & Compliant Contact Feedback

Enabled motion routines to adapt automatically to body proportions, arm lengths, and mechanical dimensions rather than fixed constants, and closed the bidirectional contact feedback loop with deformable bodies.

- **Free motion vs. physical contact**: Expressive motions scale naturally with body proportions, while tabletop contact, grasping, and pressing preserve world-space targets and report reach gaps when out of range.
- **Compliant arm press comparison (12 mm target indentation on a high-modulus deformable block)**:

| Upper / Forearm | Joint Force Feedback | Actual Indentation | Vertical Reaction |
| :--- | :--- | :--- | :--- |
| 160 / 160 mm | Off | 12.00 mm | 7.05 N |
| 160 / 160 mm | On | 9.20 mm | 4.94 N |
| 190 / 140 mm | On | 9.22 mm | 4.91 N |
| 140 / 190 mm | On | 9.23 mm | 4.98 N |
| 120 / 120 mm (elevated base) | On | No contact | 0 N |

- **Verification**: 96 automated tests passing and 5 standalone packages verified outside the workspace.

---

## Motion 0.10 · Layered Soft Materials & Constant-Force Interaction

- **Highlights**: Added multi-layer soft material simulation with configurable stiffness and recovery, constant-force pressing control, multi-contact load sharing and center-of-pressure estimation, and bidirectional reaction coupling with rigid-body physics.
- **Simulation results**: Under 12 N constant force, soft core indented 13.76 mm vs. firm core 6.95 mm; at 12 mm fixed travel, reactions were 9.85 N vs. 26.66 N. Free-falling sphere tests settled cleanly to gravity equilibrium without a rigid floor.
- **Verification**: 84 automated tests passing.

---

## Motion 0.9 · Large-Mesh Query Acceleration & Curved Surface Drag

- **Highlights**: Accelerated spatial queries on large dynamic triangle meshes, added continuous anti-tunneling detection for simultaneously moving probes and meshes, and implemented tangential stick-slip drag and recovery on rotating/bending curved surfaces.
- **Query benchmark (131,072 triangles)**: Median closest-point query dropped from 0.584 ms to **0.0116 ms** (~50× speedup).
- **Verification**: 72 automated tests passing.

---

## Motion 0.8 · Moving-Mesh Contact & Multi-Track Coordination

- **Highlights**: Added synchronized and staggered multi-track motion orchestration, real-time coupling between skinned skeleton motion and dynamic mesh contact deformation, and separation of carrier motion from relative surface slip.
- **Performance (3,560 vertices / 7,040 triangles)**: Full-step P95 (rig, skinning, contact, and correction, excluding rendering) measured **0.947 ms / 0.944 ms / 0.956 ms** at 30 / 60 / 120 Hz, with contact fit error < 0.001 mm.
- **Verification**: 64 automated tests passing.

---

## Motion 0.7 · Curved Surface Contact & Continuous Waypoint Blending

- **Highlights**: Extended soft contact to flat and rotating curved surfaces with multi-point tangential drag, recovery, and smooth continuous transitions through intermediate waypoints.
- **Performance (11,481 vertices, compute only)**: Flat surface single/four-point P95 **0.113 ms / 0.260 ms**; curved surface single/four-point P95 **0.172 ms / 0.351 ms**.
- **Verification**: 57 automated tests passing.

---

## Motion 0.6 · Continuous Collision Prediction & Active Avoidance

- **Highlights**: Added inter-frame continuous anti-tunneling detection, smooth bounded driving, dimension-aware joint safety ranges, and active obstacle avoidance with surface sliding.
- **Verification**: 50 automated tests passing; all five standalone packages upgraded to 0.6.0 and verified offline.

---

## Motion 0.5 · GLB Retargeting, Self-Collision & Soft-Surface Prototype

- **Highlights**: Added local GLB skeleton mapping and motion retargeting (preserving target bone lengths and bind poses), real-time self-collision detection, and a zero-dependency soft-surface deformation prototype (at 20 mm requested press: rigid 0 mm, foam 19 mm, skin-like 11.6 mm).
- **Architecture boundary**: Enforced strict isolation between core packages, renderers, and domain presets via automated boundary tests.
- **Verification**: 41 automated tests passing.

---

## Motion 0.4 · Decoupling Generic Rigs from Human Presets

- **Modular split**: Separated the zero-dependency generic rig engine (`@physora/rig`, ~7 KB compressed) from the optional human skeleton package (`@physora/human`, ~3 KB compressed), validated across both industrial gantry grippers and full-body human rigs.
- **Verification**: 29 automated tests passing.

---

## Motion 0.3 · 3D Multi-Joint Coordination & Anti-Hyperextension

- **Highlights**: Built 3D serial multi-joint solving with local rotation axes, one-way joint stops, parent-coupled dynamic limits, posture drift suppression, and coordinated joint speed scaling.
- **Verification**: 23 automated tests passing; < 0.001 rad drift across 5 round trips, zero elbow hyperextension across 1,800 frames, and < 1 mm grasp alignment error.

---

## Motion 0.2 · Smooth Motion, Multi-Joint Solving & Physical Grasping

- **Highlights**: Upgraded acceleration continuity, added multi-track weighted blending, multi-joint limit solving, static obstacle detour planning, rigid-body grasping/release, and TypeScript vs. Rust/WASM batch benchmarks (3,000 concurrent solves median: TS 2.863 ms vs. Rust/WASM 2.471 ms; max angular diff 2.44×10⁻¹⁵ rad).
- **Verification**: 16 automated tests passing.

---

## Motion 0.1 · Standalone Motion Engine & Performance Baseline

- **Highlights**: Launched the renderer- and physics-independent motion module with live retargeting, motion queues, basic inverse kinematics, and TS vs. Rust/WASM trajectory sampling benchmarks (30,000 trajectories: TS 128.4 μs vs. Rust/WASM direct memory 85.1 μs, zero numerical error). This established pure TypeScript as the default core with optional native/WASM acceleration only where end-to-end gains justify it.
- **Verification**: 9 automated tests passing.

---

## Founding Vision & Core Principles

Physora was founded to build an open, lightweight, composable 3D motion and simulation engine (*Describe the world. Physora brings it to life.*) guided by one enduring architectural rule:

> **Simple things should be simple. Complex things should be possible. New technologies should be pluggable.**

Core design principles: `Simple First`, `AI Native`, `Physics Aware`, `Motion Native`, `Representation Agnostic`, `Web Native`, `Modular`, and `Open by Design`.
