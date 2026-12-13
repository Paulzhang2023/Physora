# Physora

**Renderer-independent headless 3D motion, kinematics & soft-contact engine for TypeScript.**  
**面向 TypeScript 的渲染器无关 3D 运动学、轨迹规划与柔性接触仿真内核。**

[开发路线 Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [开发日志 Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

---

## What is Physora? / 项目定位

Physora 不是另一个 3D 渲染引擎，而是补齐 Web 3D 与工程仿真之间缺失的 **运动控制与接触力学内核**。

它让开发者用同一套无头（Headless）、确定性（Deterministic）的算法描述机械臂、人体骨架、并联机构与柔性接触面——既可以在 **Node.js** 中离线运行批量仿真与验证，也可以无缝接入 **Three.js / WebGPU** 等任意渲染层进行实时交互可视化。

* **零渲染耦合**：核心包（`rig`、`surface`、`motion`、`human`）不依赖任何浏览器 API 或渲染器。
* **面向真实工程场景**：适用于 Web 机器人/机械臂仿真与遥操作、具身智能（Embodied AI）轻量级无头验证、工业自动化数字孪生、以及医疗/穿戴设备的柔体接触交互。

---

## Architecture & Modules / 核心模块

| 模块 | 职责与核心能力 |
| :--- | :--- |
| **`@physora/motion`** | 路径与时间解耦的曲线规划（三次样条 / 贝塞尔 / 圆弧、弧长反求、曲率限速）、7 段 S 曲线与多轴相位同步、SE(3) 位姿轨迹（SO(3) 旋转样条 / 螺旋插值）、Minimum-Jerk/Snap 优化、位姿跟随（`PoseFollower`）、构型空间避障与隐式力控轴 |
| **`@physora/rig`** | 零依赖通用树形与闭环骨架、6-DOF 任务空间 QP-IK、自由自转指向、多任务优先级、距离速度阻尼屏障、胶囊体连续防穿透扫掠（`sweepCapsules`） |
| **`@physora/human`** | 独立人体骨架预设（81 节点全身 / 25 节点简化）、可调体型与臂长、固定双脚与平地单步全身伸手协同 |
| **`@physora/surface`** | 零依赖动态三角网格 BVH 空间索引与连续防穿透查询、切向粘滑拖动（`MeshDrag`）、多层 Kelvin-Voigt 粘弹性材料（`LayeredPad`）与四面体柔体接触反力 |
| **`@physora/core` & Adapters** | 固定步长仿真循环、`@physora/rapier`（Rapier WASM 刚体冲量耦合）与 `@physora/three`（GLB 骨骼绑定与渲染插值适配） |

---

## Verified Local Baseline / 当前进展与基准（Physora 0.2 开发中）

当前正围绕 **Physora 0.2（曲线轨迹规划 + TaskRig 闭环跟随 + 混合力位控制）** 推进：

* **自动化验证**：138 项单元测试全部通过（含轨迹、位姿跟随、全局 QP、闭环约束、动态网格与多层材料验证），桌面与移动端视口交互检查通过。
* **高频求解性能**（Apple M5 Pro · Node.js 24.24.0 · 软件模拟）：
  * 120 Hz 下，20 条机械臂链极限伸展单帧中位耗时 **0.38 ms**；
  * 120 Hz 下，81 节点全身人体 QP 求解单帧中位耗时 **0.61 ms**；
  * `PoseFollower` 接入 `TaskRig`（60 / 120 / 240 Hz）：机械臂与 1.55 m / 1.85 m 全身固定双脚伸手轨迹跟踪峰值位置误差 **< 0.5 mm**，双脚漂移处于浮点精度量级（~10⁻¹⁵ m）。

详细测试数据、过弯对比与边界限制见 [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) 与 [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md)。

> 注：仓库当前公开项目说明、开发路线与本地验证日志；npm 正式包与完整源码仓库发布正在准备中。所有测量数据均来自软件模拟。

---

## Licensing & Commercial Use / 开源与商业授权

Physora 采用面向小团队友好的双轨授权策略（正式 `LICENSE` 文本随源码发布同步提供）：

* **免费使用（Free Tier）**：个人开发者、学术研究，以及 **10 人及以下的小型团队（≤ 10 people）** 可免费使用。
* **商业授权（Commercial License）**：**超过 10 人的团队或企业组织（> 10 people）** 用于生产、商业产品集成或内部规模化部署，需按商业授权处理。

如需商业授权、企业定制求解器或技术合作，请直接通过 GitHub 联系作者本人：**[@Paulzhang2023](https://github.com/Paulzhang2023)**（或在本仓库提交 Issue 说明需求与联系方式）。
