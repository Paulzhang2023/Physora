# Physora

**面向 TypeScript 的渲染器無關無頭 3D 運動學、軌跡規劃與柔性接觸模擬核心。**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | **繁體中文** | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[開發路線 Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md) · [開發日誌 Development Log](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md)

**[瀏覽全部實驗](https://paulzhang2023.github.io/Physora/?lang=zh-TW)** · [雙臂搬運](https://paulzhang2023.github.io/Physora/?dual) · [計畫驗證](https://paulzhang2023.github.io/Physora/?plan)

可直接在瀏覽器體驗。公開儲存庫目前提供文件與驗證紀錄，原始碼和 npm 套件尚未發布。

| [天然手實驗室](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/?lang=zh) | [人體步態](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=zh-TW) | [人機協作搬運](https://paulzhang2023.github.io/Physora/?scene=team&lang=zh-TW) |
| --- | --- | --- |
| [![天然手實驗室](https://paulzhang2023.github.io/Physora/demo-natural.jpg)](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/?lang=zh) | [![人體步態](https://paulzhang2023.github.io/Physora/demo-walk.jpg)](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=zh-TW) | [![人機協作搬運](https://paulzhang2023.github.io/Physora/demo-team.jpg)](https://paulzhang2023.github.io/Physora/?scene=team&lang=zh-TW) |
| 切換物體，觀察手指如何收攏。 | 改變步頻，觀察雙腳交替落地。 | 移動重心，觀察人和機械臂如何分擔重量。 |

---

## 專案簡介

Physora 是一款輕量、渲染器無關的 **TypeScript 3D 運動控制、運動學求解與柔性接觸模擬引擎**。

它讓開發者以統一的無頭（Headless）、確定性架構驅動機械手臂、人體骨架、工業連桿機構與柔性接觸面——既可在 **Node.js** 中離線執行批次模擬與驗證，也可即時接入 **Three.js / WebGPU** 等任意渲染層。

* **零渲染耦合**：核心運動、骨架與表面模組不依賴瀏覽器 API 或特定渲染器。
* **面向真實工程場景**：適用於 Web 機器人／機械手臂模擬與遙操作、具身智慧（Embodied AI）輕量級無頭驗證、工業數位孿生以及互動式柔體接觸模擬。

---

## 基本架構

| 模組 | 核心職責 |
| :--- | :--- |
| **`@physora/motion`** | 平滑空間曲線軌跡、彎道自動限速、位姿軌跡協調、多軸同步、閉迴路軌跡跟隨、避障規劃與力控運動 |
| **`@physora/rig`** | 零依賴通用樹狀與閉迴路機構骨架、多自由度逆向運動學求解、任務優先級、關節限位與連續防碰撞檢測 |
| **`@physora/human`** | 獨立人體骨架預設（全身／簡化版）、可調體型與臂長，以及全身伸手協同 |
| **`@physora/surface`** | 零依賴動態網格接觸查詢、防穿透檢測、表面切向拖動、多層柔性材料模擬與接觸反力回饋 |
| **`@physora/core` & Adapters** | 固定步長模擬迴圈、剛體物理引擎整合與渲染層適配（如 Three.js 與 GLB 動作重定向） |

---

## 本機驗證

目前優先驗證精密控制與接觸回饋閉環。以下結果來自軟體模擬，尚未經過實物校準。

**SDK 0.31.0 · 311/311 ✓**

* **高頻求解效能**（Apple M5 Pro · Node.js 24.24.0 · 軟體模擬）：
  * 120 Hz 下，20 條機械手臂鏈極限伸展單幀中位耗時 **0.38 ms**；
  * 120 Hz 下，81 節點全身人體複雜約束求解單幀中位耗時 **0.61 ms**；
  * **閉迴路位姿跟隨**（60 / 120 / 240 Hz）：機械手臂與 1.55 m / 1.85 m 全身固定雙腳伸手軌跡跟蹤峰值位置誤差 **< 0.5 mm**，雙腳漂移處於浮點精度量級（~10⁻¹⁵ m）。

詳細版本演進與基準數據見 [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md)，後續規劃見 [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md)。

> 註：儲存庫目前公開專案說明、開發路線與本地驗證日誌；正式原始碼與 npm 套件發布正在準備中。所有量測數據均來自軟體模擬。

---

## 開源與商業授權

Physora 採用面向小團隊友善的雙軌授權策略（正式 `LICENSE` 文本隨原始碼發布同步提供）：

* **免費使用（Free Tier）**：個人開發者、學術研究，以及 **10 人及以下的小型團隊（≤ 10 人）** 可免費使用。
* **商業授權（Commercial License）**：**超過 10 人的團隊或企業組織（> 10 人）** 用於正式環境、商業產品整合或內部規模化部署，需按商業授權處理。

如需商業授權、客製求解器或企業技術支援，請直接透過 GitHub 聯絡作者本人：**[@Paulzhang2023](https://github.com/Paulzhang2023)**（或於本儲存庫提交 Issue）。
