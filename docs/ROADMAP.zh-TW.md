# Physora 開發路線

[English](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-CN.md) | **繁體中文** | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md)

[專案說明](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) · [開發日誌](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md) · [GitHub 儲存庫](https://github.com/Paulzhang2023/Physora)

**Physora 0.2 是系統級里程碑。** Motion、Rig、Human 與 Surface 各自獨立演進版本，下表呈現核心能力的工作順序與階段目標。

---

## Physora 0.2 · 曲線運動與軌跡規劃

| 方向 | 階段與優先級 | 核心目標 |
| :--- | :--- | :--- |
| 路徑與時間解耦 | 0.12.4 ~ 0.12.5 · P0 | 獨立空間曲線路徑、自動彎道限速、平滑通過與顯式停頓控制 |
| 受限速度規劃與線上改目標 | 0.12.5 / 0.12.8 · P0/P1 | 嚴格遵守速度與加速度極限的平滑啟停、多軸同步，以及執行中無縫線上重規劃 |
| 空間位姿軌跡 | 0.12.6 · P0 | 平移與旋轉共用時間基準，確保大角度轉動與純旋轉時的運動連續性 |
| 多路點全域平滑最佳化 | 0.12.7 · P1 | 給定多組空間路點與邊界條件，自動產生全域平滑軌跡並逐步支援安全走廊約束 |

---

## 工程基礎與互動控制演進

| 階段 | 核心交付方向 |
| :--- | :--- |
| **0.12.1 ~ 0.12.2** | 核心求解器低記憶體開銷最佳化、高頻穩定性驗證與數值一致性回歸 |
| **0.12.3** | 評估高併發場景下的可選 Rust/WASM 加速原型，維持純 TypeScript 預設可用 |
| **0.13** | 空間柔順控制與混合力位控制（法向控力 + 切向沿路徑運動） |
| **0.14** | 複雜動態曲面上的連續接觸追蹤、變形適配與相對運動感知 |
| **0.15** | 多維力／力矩回饋、摩擦響應與多點載荷分配 |
| **0.16** | 雙手／多末端協同抓取、閉迴路約束與動態避障重規劃 |
| **0.17** | 慣性、動量與動態平衡控制 |

---

## 目前進度

- **0.12.1 ~ 0.12.2**：已完成核心求解器高頻最佳化與數值一致性回歸，120 Hz 多鏈及全身求解耗時大幅下降且維持歷史結果一致。[詳情見開發日誌](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md)
- **0.12.3**：可選原生／WASM 批次評估仍在計畫中，目前預設維持零工具鏈的純 TypeScript 實作。
- **0.12.4**：已完成空間曲線路徑、彎道自動限速、位姿軌跡及多路點全域平滑的本地原型驗證。
- **0.12.5**：已完成位姿軌跡接入多關節求解器的閉迴路跟隨驗證（60 / 120 / 240 Hz 多臂長與全身固定雙腳場景），**138 項測試全部通過**。[詳情見開發日誌](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md)
- **Avatar 0.1 / Expression 0.1** · 人物動作重定向與表情。後續驗證更多骨架對應、體型參數與服裝變形。
- **Avatar 0.2** · 肩部協調與頭眼追蹤 · 左右手臂依各自量測長度調整。相對手勢平滑換向，世界座標目標保持固定。眼睛先轉動，頭部隨後跟進。頭眼偏移僅用於顯示，不改變接觸點。
- **Avatar 0.3** · 跨步時切換角色 · 選擇相容的 GLB 後，全身求解器會自動配合身高及左右臂長。切換角色時保留世界座標目標和跨步進度。腿長仍依身高比例估算。
- **Avatar 0.4** · 全身校準與連續行走 · 求解器使用實測軀幹及雙腿尺寸。角色可以在平地連續行走、調整步頻、途中切換角色及併腳停步。貼身服裝可繼承蒙皮權重與相容的體型變化。
- **Motion 0.13** · 位姿規劃與力位混合控制 · 同一條位姿軌跡可配合不同臂長、關節限制及人體比例。相對動作可在指定範圍內縮小幅度。接觸曲面時沿切線追蹤路徑，沿法線調節反力。
- **下一步** · 持續推進線上變更目標（0.12.8）、走廊約束（0.12.7）與移動曲面上的持續接觸追蹤（0.14）。

---

## 持續工程標準

- **確定性與可重現**：同版本、同執行環境與同步長下確保結果穩定可重現；跨平台定義明確的誤差邊界。
- **高頻效能矩陣**：持續涵蓋 60 / 120 / 240 Hz 及單鏈至大規模多鏈併發基準，嚴格監控尾延遲與記憶體配置。
- **模組解耦**：核心運動、骨架與表面模組維持零渲染依賴，獨立打包驗證。

---

## 開源與授權規劃

- **免費使用**：個人開發者、學術研究及 **10 人及以下小團隊（≤ 10 人）** 免費使用。
- **商業授權**：**超過 10 人的團隊或企業組織（> 10 人）** 按商業授權處理，請聯絡作者 [@Paulzhang2023](https://github.com/Paulzhang2023) 諮詢。
- 正式 `LICENSE` 檔案與 npm 套件發布將在核心 API 契約穩定後隨原始碼一併公開。
