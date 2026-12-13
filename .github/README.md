# Physora

**A renderer-independent 3D motion engine for TypeScript.**

[开发路线 Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [开发日志 Development log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

Physora 让开发者用同一套运动算法描述机械臂、人体和其他多关节机构。应用可以独立运行运动计算，也可以把结果交给 Three.js 等渲染层。

## Physora 0.2 正在开发

以工具沿曲线移动为例，路径决定工具经过哪里，时间规划决定它何时减速，位姿轨迹让工具沿途调整朝向。改变侧向加速度上限，可以保留原来的几何路径。下一步将把这些结果与关节约束、曲面接触和力控联动验证。

| 模块 | 关注的问题 |
| --- | --- |
| Motion | 曲线、时间规划、位姿轨迹、动作组合 |
| Rig | 通用骨架、关节限位、多末端协同与闭环约束 |
| Human | 独立的人体骨架、体型与全身协调 |
| Surface | 动态网格、摩擦、柔性材料与接触反力 |

仓库目前公开项目说明、路线图和本地验证记录。源码许可与 npm 发布尚未确定。所有测量来自软件模拟。

This repository currently documents the design, roadmap and local validation results. The source license and npm release are pending.
