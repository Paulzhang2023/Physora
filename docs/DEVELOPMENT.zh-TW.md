# Physora 開發日誌

[English](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md) | **繁體中文** | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ar.md)

[專案說明](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) · [開發路線](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md) · [GitHub 儲存庫](https://github.com/Paulzhang2023/Physora)

以下依版本記錄 Physora 的主要能力演進與本地軟體模擬驗證結果（所有效能數據均來自 Apple M5 Pro、Node.js 24 環境，尚未進行實物硬體標定）。

---

## Avatar 0.2 · 肩部協調與頭眼追蹤

左右手臂依各自量測長度調整。相對手勢平滑換向，世界座標目標保持固定。眼睛先轉動，頭部隨後跟進。頭眼偏移僅用於顯示，不改變接觸點。

身高 1.70 公尺的骨架從肩部水平前伸 0.68 公尺，在 120 Hz 下執行 1.5 秒，啟用肩部輔助後手掌誤差從 25.02 毫米降至 4.09 毫米。151 項本機測試通過。

---

## Avatar 0.1 · Expression 0.1 · Human 0.13 — 人物動作重定向與表情

雙臂與全身示範可切換兩款 Rocketbox 人物、Walker 與骨架檢視，也可在本機開啟相容的 MPFB 檔案。臉部特寫支援視線、眨眼、微笑、下顎與八種口型。呼吸與輕微擺動只影響畫面。

本機 145 項測試通過。

[Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) · MIT · Male Adult 04 / Female Adult 07

---

## Motion 0.12.6 & Rig 0.7.3 · 人體角色與工具軸追蹤

雙臂與全身示範新增穿著服裝的人物模型，由即時關節姿態驅動。關閉 **Show character** 可查看骨架。接觸與伸手誤差仍依求解器骨架計算。

五自由度追蹤維持工具指向，允許繞工具軸自由旋轉。本機 140 項測試全數通過。

[Casual Walker · tevy](https://tevy.dev/models/casual-walker) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

---

## Motion 0.12.5 & Rig 0.7.2 · 位姿軌跡與多關節閉迴路跟隨

本版本將軌跡規劃與多關節運動求解器打通，使機械手臂與全身骨架能在關節限位、速度／加速度限制及安全邊界約束下，穩定跟隨空間位姿軌跡。

- **閉迴路跟隨與容錯保護**：當機構受限於關節速率出現滯後時，系統自動放慢或暫停參考進度，逾時後明確回報阻塞狀態；遇到安全邊界攔截或不可行目標時，完整保留當前構型與時鐘。
- **彈性的姿態約束**：支援在位置優先場景下放開局部旋轉自由度，避免因過約束造成動作中斷。

### 多工況跟隨對照（位置容差 1 mm · 旋轉容差 0.003 rad）

**機械手臂不同臂長、限速與關節下限（120 Hz）**

| 工況（臂長 / 下限 / 關節限速） | 狀態 | 完成度 | 峰值位置誤差 | 峰值旋轉誤差 | 峰值關節速度 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 標準臂（0.31 m / 0.1 / 2.0 rad/s） | 完成 | 100% | 0.170 mm | 8.3×10⁻⁶ rad | 0.966 rad/s |
| 長臂（0.39 m / 0.1 / 2.0 rad/s） | 完成 | 100% | 0.069 mm | 6.7×10⁻⁶ rad | 0.720 rad/s |
| 低限速（0.31 m / 0.1 / 0.55 rad/s） | 完成 | 100% | 1.664 mm | 5.1×10⁻⁴ rad | 0.550 rad/s |
| 收緊下限（0.31 m / 1.2 / 2.0 rad/s） | 受限停止 | 58.2% | 1.175 mm | 8.3×10⁻⁶ rad | 0.919 rad/s |
| 短臂（0.26 m / 0.1 / 2.0 rad/s） | 受限停止 | 61.8% | 2.010 mm | 1.2×10⁻⁵ rad | 2.000 rad/s |

同一組工況於 60 / 120 / 240 Hz 下均完成驗證：提高頻率後峰值位置誤差單調收斂（標準臂由 0.243 mm 降至 0.134 mm）。

**全身人體固定雙腳跟隨（120 Hz）**

| 身高 / 工況 | 狀態 | 完成度 | 峰值位置誤差 | 峰值旋轉誤差 | 雙腳漂移 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.55 m · 標準路徑 | 完成 | 100% | 0.499 mm | 2.7×10⁻⁴ rad | ~1.0×10⁻¹⁵ m |
| 1.85 m · 標準路徑 | 完成 | 100% | 0.379 mm | 2.5×10⁻⁴ rad | ~9.8×10⁻¹⁶ m |
| 1.55 m · 抬高目標（嚴控姿態） | 受限停止 | 52.6% | 1.114 mm | 7.1×10⁻⁴ rad | ~8.1×10⁻¹⁶ m |
| 1.85 m · 抬高目標（嚴控姿態） | 受限停止 | 53.9% | 1.153 mm | 8.1×10⁻⁴ rad | ~8.2×10⁻¹⁶ m |
| 1.55 m · 抬高目標（釋放局部旋轉） | 完成 | 100% | 0.040 mm | 0.328 rad | ~1.4×10⁻¹⁵ m |
| 1.85 m · 抬高目標（釋放局部旋轉） | 完成 | 100% | 0.032 mm | 0.283 rad | ~9.4×10⁻¹⁶ m |

- **驗證**：**138 項自動化測試全部通過**；確立雙軌授權策略（個人、學術及 10 人及以下小團隊免費；超過 10 人按商業授權處理）。

---

## Motion 0.12.4 · 空間曲線與位姿軌跡原型

將空間幾何路徑、速度時間規劃與工具姿態控制解耦，支援在保留原有幾何路徑的前提下動態調整過彎限速與停頓點。

| 側向加速度上限 | 取樣側向峰值 | 最大彎曲處速度 | 總時長 |
| :--- | :--- | :--- | :--- |
| 0.4 m/s² | 0.383 m/s² | 0.425 m/s | 4.270 s |
| 1.6 m/s² | 1.504 m/s² | 0.851 m/s | 2.924 s |

- **驗證**：132 項自動化測試通過，桌面及行動端瀏覽器檢查通過，五個獨立套件本地安裝驗證通過。

---

## Physora 0.2 規劃基準（Rig 0.7.1 · Motion 0.12.1 · Human 0.12.0 · Surface 0.11.0）

確立 Physora 0.2 系統級演進方向並完成高頻效能最佳化：

- 120 Hz 下，20 條機械手臂鏈極限伸展單幀中位耗時由約 2.03 ms 降至 **0.38 ms**；
- 120 Hz 下，81 節點全身人體複雜約束求解單幀中位耗時由約 1.33 ms 降至 **0.61 ms**；
- 五組歷史基準軌跡結果與最佳化前完全一致，123 項自動化測試通過。

---

## Motion 0.11 · 尺寸自適應與柔順接觸回饋

讓運動系統依據不同體型、臂長與機構比例自動適配動作，區分自由動作（隨比例遷移）與現實接觸（維持世界空間目標並回報距離缺口），並打通柔性物體的雙向接觸回饋（目標壓入 12 mm 時，開啟關節力回饋後實測壓入由 12.00 mm 柔順讓位至 9.20 mm，垂直反力由 7.05 N 降至 4.94 N）。96 項自動化測試通過。

---

## Motion 0.10 ~ 0.1 前序里程碑摘要

- **Motion 0.10**：多層複合柔性材料模擬、恆力按壓控制、多點載荷分配與剛體雙向反力聯動（12 N 恆力下軟芯壓入 13.76 mm、硬芯 6.95 mm）；84 項測試通過。
- **Motion 0.9**：大型動態三角網格空間查詢提速約 50 倍（131,072 三角形最近點查詢中位耗時由 0.584 ms 降至 **0.0116 ms**），支援連續防穿透與曲面切向拖動；72 項測試通過。
- **Motion 0.8**：多動作軌道同步與錯峰編排、蒙皮網格動態接觸聯動（3,560 頂點 120 Hz 單幀 P95 0.956 ms，貼合誤差 < 0.001 mm）；64 項測試通過。
- **Motion 0.7**：平面與旋轉曲面柔性接觸、多點拖動回彈及連續中間點銜接（11,481 頂點平面單點 P95 0.113 ms、曲面 0.172 ms）；57 項測試通過。
- **Motion 0.6**：幀間連續防穿透檢測、平滑限位驅動與主動避障；50 項測試通過。
- **Motion 0.5**：本地 GLB 骨骼映射與動作重定向、即時自碰撞檢測及零依賴柔性表面原型；41 項測試通過。
- **Motion 0.4**：將通用骨架（`@physora/rig`，~7 KB）與人體預設（`@physora/human`，~3 KB）徹底拆分為獨立套件；29 項測試通過。
- **Motion 0.3**：三維多關節聯動與反關節防護（1,800 幀重複測試零反折，抓取對齊誤差 < 1 mm）；23 項測試通過。
- **Motion 0.2**：平滑連續運動、多軌混合、多關節限位、越障規劃與剛體抓取（3,000 組併發求解 TS 2.863 ms vs Rust/WASM 2.471 ms）；16 項測試通過。
- **Motion 0.1**：獨立動作模組與 TS vs Rust/WASM 效能基準（30,000 條軌跡採樣 TS 128.4 μs vs Rust/WASM 直接存取 85.1 μs，數值誤差為零）；9 項測試通過。

---

## 立項與核心原則

> **Simple things should be simple. Complex things should be possible. New technologies should be pluggable.**

核心設計原則：`Simple First`、`AI Native`、`Physics Aware`、`Motion Native`、`Representation Agnostic`、`Web Native`、`Modular`、`Open by Design`。
