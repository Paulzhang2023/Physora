# Physora

**面向 TypeScript 的渲染器無關無頭 3D 運動學、軌跡規劃與柔性接觸模擬核心。**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | **繁體中文** | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[開發路線 Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [開發日誌 Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

---

## 專案定位

Physora 不是另一個 3D 渲染引擎，而是補齊 Web 3D 與工程模擬之間缺失的 **運動控制、逆向運動學（IK）與柔性接觸力學核心**。

它讓開發者以同一套無頭（Headless）、確定性（Deterministic）的 TypeScript 架構描述機械手臂、人體骨架、閉迴路機構與柔性接觸面——既可在 **Node.js** 中離線執行批次模擬與驗證，也可即時驅動 **Three.js / WebGPU** 等任意渲染層。

* **零渲染耦合**：核心套件（`rig`、`surface`、`motion`、`human`）不依賴任何瀏覽器 API 或渲染器。
* **面向真實工程場景**：適用於 Web 機器人／機械手臂模擬與遙操作、具身智慧（Embodied AI）輕量級無頭驗證、工業數位孿生，以及醫療／穿戴裝置的柔體接觸模擬。

---

## 核心模組

| 模組 | 職責與核心能力 |
| :--- | :--- |
| **`@physora/motion`** | 路徑與時間解耦的曲線規劃（三次樣條／貝茲曲線／圓弧、弧長反求、曲率限速）、7 段 S 曲線與多軸相位同步、SE(3) 位姿軌跡（SO(3) 旋轉樣條／螺旋插值）、Minimum-Jerk/Snap 最佳化、位姿跟隨（`PoseFollower`）、構型空間避障與隱式力控軸 |
| **`@physora/rig`** | 零依賴通用樹狀與閉迴路骨架、6-DOF 任務空間 QP-IK、自由自轉指向、多任務優先級、距離速度阻尼屏障、膠囊體連續防穿透掃掠（`sweepCapsules`） |
| **`@physora/human`** | 獨立人體骨架預設（81 節點全身／25 節點簡化）、可調體型與臂長、固定雙腳與平地單步全身伸手協同 |
| **`@physora/surface`** | 零依賴動態三角網格 BVH 空間索引與連續防穿透查詢、切向黏滑拖動（`MeshDrag`）、多層 Kelvin–Voigt 黏彈性材料（`LayeredPad`）與四面體柔體接觸反力 |
| **`@physora/core` & Adapters** | 固定步長模擬迴圈、`@physora/rapier`（Rapier WASM 剛體衝量耦合）與 `@physora/three`（GLB 骨骼綁定與渲染插值適配） |

---

## 目前進展與本地驗證基準（Physora 0.2 開發中）

目前正圍繞 **Physora 0.2**（曲線軌跡規劃、`TaskRig` 閉迴路跟隨與後續混合力位控制）推進：

* **自動化驗證**：**138 項單元測試全部通過**（涵蓋軌跡、位姿跟隨、全域 QP、閉迴路約束、動態網格與多層柔性材料），桌面與行動端視口互動檢查通過。
* **高頻求解效能**（Apple M5 Pro · Node.js 24.24.0 · 軟體模擬）：
  * 120 Hz 下，20 條機械手臂鏈極限伸展單幀中位耗時 **0.38 ms**；
  * 120 Hz 下，81 節點全身人體 QP 求解單幀中位耗時 **0.61 ms**；
  * **`PoseFollower` + `TaskRig`**（60 / 120 / 240 Hz）：機械手臂與 1.55 m / 1.85 m 全身固定雙腳伸手軌跡跟蹤峰值位置誤差 **< 0.5 mm**，雙腳漂移處於浮點精度量級（~10⁻¹⁵ m）。

詳細測試數據、過彎對照與邊界限制見 [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) 與 [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md)。

> 註：儲存庫目前公開專案說明、開發路線與本地驗證日誌；正式原始碼與 npm 套件發布正在準備中。所有量測數據均來自軟體模擬。

---

## 開源與商業授權

Physora 採用面向小團隊友善的雙軌授權策略（正式 `LICENSE` 文本隨原始碼發布同步提供）：

* **免費使用（Free Tier）**：個人開發者、學術研究，以及 **10 人及以下的小型團隊（≤ 10 人）** 可免費使用。
* **商業授權（Commercial License）**：**超過 10 人的團隊或企業組織（> 10 人）** 用於正式環境、商業產品整合或內部規模化部署，需按商業授權處理。

如需商業授權、客製求解器或企業技術支援，請直接透過 GitHub 聯絡作者本人：**[@Paulzhang2023](https://github.com/Paulzhang2023)**（或於本儲存庫提交 Issue）。
