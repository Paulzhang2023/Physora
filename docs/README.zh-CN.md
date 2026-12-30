# Physora

**面向 TypeScript 的渲染器无关无头 3D 运动学、轨迹规划与柔性接触仿真内核。**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | **简体中文** | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[开发路线 Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-CN.md) · [开发日志 Development Log](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md)

**[浏览全部实验](https://paulzhang2023.github.io/Physora/?lang=zh-CN)** · [双臂搬运](https://paulzhang2023.github.io/Physora/?dual) · [计划校验](https://paulzhang2023.github.io/Physora/?plan)

可直接在浏览器体验。公开仓库目前提供文档与验证记录，源码和 npm 包尚未发布。

| [天然手实验室](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/?lang=zh) | [人体步态](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=zh-CN) | [人机协作搬运](https://paulzhang2023.github.io/Physora/?scene=team&lang=zh-CN) |
| --- | --- | --- |
| [![天然手实验室](https://paulzhang2023.github.io/Physora/demo-natural.jpg)](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/?lang=zh) | [![人体步态](https://paulzhang2023.github.io/Physora/demo-walk.jpg)](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=zh-CN) | [![人机协作搬运](https://paulzhang2023.github.io/Physora/demo-team.jpg)](https://paulzhang2023.github.io/Physora/?scene=team&lang=zh-CN) |
| 切换物体，观察每根手指怎样收拢。 | 改变步频，观察双脚交替落地。 | 移动重心，观察人和机械臂如何分担重量。 |

---

## 项目简介

Physora 是一款轻量、渲染器无关的 **TypeScript 3D 运动控制、运动学求解与柔性接触仿真引擎**。

它允许开发者用统一的无头（Headless）、确定性架构驱动机械臂、人体骨架、工业连杆机构与柔性接触面——既可以在 **Node.js** 中离线运行批量仿真与验证，也可以实时接入 **Three.js / WebGPU** 等任意渲染层。

* **零渲染耦合**：核心运动、骨架与表面模块不依赖浏览器 API 或特定渲染器。
* **面向真实工程场景**：适用于 Web 机器人/机械臂仿真与遥操作、具身智能（Embodied AI）轻量级无头验证、工业数字孪生以及交互式柔体接触模拟。

---

## 基本架构

| 模块 | 核心职责 |
| :--- | :--- |
| **`@physora/motion`** | 平滑空间曲线轨迹、弯道自动限速、位姿轨迹协调、多轴同步、闭环轨迹跟随、避障规划与力控运动 |
| **`@physora/rig`** | 零依赖通用树形与闭环机构骨架、多自由度逆向运动学求解、任务优先级、关节限位与连续防碰撞检测 |
| **`@physora/human`** | 独立人体骨架预设（全身 / 简化版）、可调体型与臂长，以及全身伸手协同 |
| **`@physora/surface`** | 零依赖动态网格接触查询、防穿透检测、表面切向拖动、多层柔性材料模拟与接触反力反馈 |
| **`@physora/core` & Adapters** | 固定步长仿真循环、刚体物理引擎集成与渲染层适配（如 Three.js 与 GLB 动作重定向） |

---

## 本地验证

当前优先验证精密控制与接触反馈闭环。以下结果来自软件仿真，尚未经过实物标定。

**SDK 0.31.0 · 311/311 ✓**

* **高频求解性能**（Apple M5 Pro · Node.js 24.24.0 · 软件模拟）：
  * 120 Hz 下，20 条机械臂链极限伸展单帧中位耗时 **0.38 ms**；
  * 120 Hz 下，81 节点全身人体复杂约束求解单帧中位耗时 **0.61 ms**；
  * **闭环位姿跟随**（60 / 120 / 240 Hz）：机械臂与 1.55 m / 1.85 m 全身固定双脚伸手轨迹跟踪峰值位置误差 **< 0.5 mm**，双脚漂移处于浮点精度量级（~10⁻¹⁵ m）。

详细版本演进与基准数据见 [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md)，后续规划见 [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-CN.md)。

> 注：仓库当前公开项目说明、开发路线与本地验证日志；正式源码与 npm 包发布正在准备中。所有测量数据均来自软件模拟。

---

## 开源与商业授权

Physora 采用面向小团队友好的双轨授权策略（正式 `LICENSE` 文本随源码发布同步提供）：

* **免费使用（Free Tier）**：个人开发者、学术研究，以及 **10 人及以下的小型团队（≤ 10 人）** 可免费使用。
* **商业授权（Commercial License）**：**超过 10 人的团队或企业组织（> 10 人）** 用于生产、商业产品集成或内部规模化部署，需按商业授权处理。

如需商业授权、定制求解器或企业技术支持，请直接通过 GitHub 联系作者本人：**[@Paulzhang2023](https://github.com/Paulzhang2023)**（或在本仓库提交 Issue）。
