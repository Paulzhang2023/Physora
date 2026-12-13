# Physora 开发路线

[English](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) | **简体中文** | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md)

[项目说明](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) · [开发日志](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md) · [GitHub 仓库](https://github.com/Paulzhang2023/Physora)

**Physora 0.2 是系统级里程碑。** Motion、Rig、Human 和 Surface 各自独立演进版本，下表反映核心能力的工作顺序与阶段目标。

---

## Physora 0.2 · 曲线运动与轨迹规划

| 方向 | 阶段与优先级 | 核心目标 |
| :--- | :--- | :--- |
| 路径与时间解耦 | 0.12.4 ~ 0.12.5 · P0 | 独立空间曲线路径、自动弯道限速、平滑通过与显式停顿控制 |
| 受限速度规划与在线改目标 | 0.12.5 / 0.12.8 · P0/P1 | 严格遵守速度与加速度极限的平滑启停、多轴同步，以及运行中无缝在线重规划 |
| 空间位姿轨迹 | 0.12.6 · P0 | 平移与旋转共享时间基准，保证大角度转动与纯旋转时的运动连续性 |
| 多路点全局平滑优化 | 0.12.7 · P1 | 给定多组空间路点与边界条件，自动生成全局平滑轨迹并逐步支持安全走廊约束 |

---

## 工程基础与交互控制演进

| 阶段 | 核心交付方向 |
| :--- | :--- |
| **0.12.1 ~ 0.12.2** | 核心求解器低内存开销优化、高频稳定性验证与数值一致性回归 |
| **0.12.3** | 评估高并发场景下的可选 Rust/WASM 加速原型，保持纯 TypeScript 默认可用 |
| **0.13** | 空间柔顺控制与混合力位控制（法向控力 + 切向沿路径运动） |
| **0.14** | 复杂动态曲面上的连续接触追踪、变形适配与相对运动感知 |
| **0.15** | 多维力/力矩反馈、摩擦响应与多点载荷分配 |
| **0.16** | 双手/多末端协同抓取、闭环约束与动态避障重规划 |
| **0.17** | 惯性、动量与动态平衡控制 |

---

## 当前进度

- **0.12.1 ~ 0.12.2**：已完成核心求解器高频优化与数值一致性回归，120 Hz 多链及全身求解耗时大幅下降且保持历史结果一致。[详情见开发日志](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md)
- **0.12.3**：可选原生/WASM 批处理评估仍在计划中，当前默认保持零工具链的纯 TypeScript 实现。
- **0.12.4**：已完成空间曲线路径、弯道自动限速、位姿轨迹及多路点全局平滑的本地原型验证。
- **0.12.5**：已完成位姿轨迹接入多关节求解器的闭环跟随验证（60 / 120 / 240 Hz 多臂长与全身固定双脚场景），**138 项测试全部通过**。[详情见开发日志](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md)
- **Avatar 0.1 / Expression 0.1** · 人物动作重定向与表情。后续验证更多骨架映射、体型参数与服装变形。
- **Avatar 0.2** · 肩部联动与头眼跟随 · 左右手臂按各自实测长度适配。相对手势平滑换向，世界坐标目标保持固定。眼睛先转动，头部随后跟进。头眼偏移只用于显示，不改变接触点。
- **Avatar 0.3** · 迈步中切换角色 · 选择兼容的 GLB 后，全身求解器自动适配身高和左右臂长。换人时保留世界坐标目标和迈步进度。腿长仍按身高比例估算。
- **Avatar 0.4** · 全身标定与连续行走 · 求解器使用实测躯干和左右腿尺寸。角色可以在平地连续行走、调整步频、途中换人和并脚停步。贴身服装可继承蒙皮权重和兼容的体型变化。
- **Motion 0.13** · 位姿规划与混合力位控制 · 同一条位姿轨迹可适配不同臂长、关节限位和人体比例。相对动作可在指定范围内缩小幅度。曲面接触时沿切向跟踪路径，沿法向调节反力。
- **下一步** · 继续推进在线改目标（0.12.8）、走廊约束（0.12.7）和运动曲面上的持续接触跟踪（0.14）。

---

## 持续工程标准

- **确定性与可复现**：同版本、同运行时与同步长下保证结果稳定可复现；跨平台定义明确的误差边界。
- **高频性能矩阵**：持续覆盖 60 / 120 / 240 Hz 及单链至大规模多链并发基准，严格监控尾延迟与内存分配。
- **模块解耦**：核心运动、骨架与表面模块保持零渲染依赖，独立打包验证。

---

## 开源与授权规划

- **免费使用**：个人开发者、学术研究及 **10 人及以下小团队（≤ 10 人）** 免费使用。
- **商业授权**：**超过 10 人的团队或企业组织（> 10 人）** 按商业授权处理，请联系作者 [@Paulzhang2023](https://github.com/Paulzhang2023) 咨询。
- 正式 `LICENSE` 文件与 npm 包发布将在核心 API 契约稳定后随源码一并公开。
