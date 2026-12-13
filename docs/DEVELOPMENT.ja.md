# Physora 開発ログ

[English](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md) | **日本語** | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ar.md)

[プロジェクト概要](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) · [ロードマップ](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) · [GitHub リポジトリ](https://github.com/Paulzhang2023/Physora)

バージョンごとの主な進化とローカル・ソフトウェアシミュレーション検証結果を記録しています（計測環境：Apple M5 Pro、Node.js 24、実機ハードウェア未キャリブレーション）。

---

## Avatar 0.1 · Expression 0.1 · Human 0.13 — 動作のリターゲティングと表情

両腕と全身のデモでは Rocketbox の 2 人、Walker、骨格表示を切り替えられます。対応する MPFB ファイルもローカルで開けます。顔の拡大表示では視線、まばたき、笑顔、顎と 8 種類の口形を確認できます。呼吸と揺れは表示のみに反映されます。

ローカルテスト 145 件に合格しました。

[Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) · MIT · Male Adult 04 / Female Adult 07

---

## Motion 0.12.6 & Rig 0.7.3 · 人物モデルとツール軸の追従

両腕と全身のデモでは、関節の動きに合わせて衣服を着た人物モデルが動きます。**Show character** をオフにすると骨格が表示されます。接触と到達誤差は引き続きソルバーの骨格から計算します。

5 自由度の追従ではツールの向きを保ちながら軸回りの回転を許容します。ローカルテスト全 140 件に合格しました。

[Casual Walker · tevy](https://tevy.dev/models/casual-walker) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

---

## Motion 0.12.5 & Rig 0.7.2 · 多関節閉ループ姿勢追従

空間姿勢軌道と多関節モーションソルバーを統合し、関節リミット・速度／加速度上限・安全ガードの制約下でロボットアームおよび全身スケルトンが安定追従できるようになりました。

- **閉ループ追従と安全保護**：関節速度制限による遅延発生時は参照クロックを自動減速・一時停止し、タイムアウトで停止状態を通知。安全ガード発動時や実行不能目標時は現在の姿勢とクロックを無傷で保持します。
- **柔軟な姿勢制約**：位置追従を優先したい場面では局所回転の自由度を解放でき、過拘束による停止を防ぎます。

### 多条件追従ベンチマーク（位置許容 1 mm・回転許容 0.003 rad）

**ロボットアーム（120 Hz）**

| 条件（アーム長 / 下限 / 速度上限） | 状態 | 達成率 | 最大位置誤差 | 最大回転誤差 | 最大関節速度 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 標準アーム（0.31 m / 0.1 / 2.0 rad/s） | 完了 | 100% | 0.170 mm | 8.3×10⁻⁶ rad | 0.966 rad/s |
| 長アーム（0.39 m / 0.1 / 2.0 rad/s） | 完了 | 100% | 0.069 mm | 6.7×10⁻⁶ rad | 0.720 rad/s |
| 低速制限（0.31 m / 0.1 / 0.55 rad/s） | 完了 | 100% | 1.664 mm | 5.1×10⁻⁴ rad | 0.550 rad/s |
| 下限引き上げ（0.31 m / 1.2 / 2.0 rad/s） | 制限停止 | 58.2% | 1.175 mm | 8.3×10⁻⁶ rad | 0.919 rad/s |
| 短アーム（0.26 m / 0.1 / 2.0 rad/s） | 制限停止 | 61.8% | 2.010 mm | 1.2×10⁻⁵ rad | 2.000 rad/s |

60 / 120 / 240 Hz の全周波数で検証済み（標準アームの最大位置誤差は 0.243 mm → 0.134 mm へ単調収束）。

**全身人体・両足固定追従（120 Hz）**

| 身長 / 条件 | 状態 | 達成率 | 最大位置誤差 | 最大回転誤差 | 両足ドリフト |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.55 m · 標準経路 | 完了 | 100% | 0.499 mm | 2.7×10⁻⁴ rad | ~1.0×10⁻¹⁵ m |
| 1.85 m · 標準経路 | 完了 | 100% | 0.379 mm | 2.5×10⁻⁴ rad | ~9.8×10⁻¹⁶ m |
| 1.55 m · 高目標（厳格姿勢） | 制限停止 | 52.6% | 1.114 mm | 7.1×10⁻⁴ rad | ~8.1×10⁻¹⁶ m |
| 1.85 m · 高目標（厳格姿勢） | 制限停止 | 53.9% | 1.153 mm | 8.1×10⁻⁴ rad | ~8.2×10⁻¹⁶ m |
| 1.55 m · 高目標（局所回転解放） | 完了 | 100% | 0.040 mm | 0.328 rad | ~1.4×10⁻¹⁵ m |
| 1.85 m · 高目標（局所回転解放） | 完了 | 100% | 0.032 mm | 0.283 rad | ~9.4×10⁻¹⁶ m |

- **検証**：**138 件の自動テストすべて合格**。2 層ライセンス方針（10 名以下無償・10 名超は商用ライセンス）を確定。

---

## Motion 0.12.4 · 空間曲線・姿勢軌道プロトタイプ

幾何経路・速度時間計画・ツール姿勢を分離し、経路形状を保ったままカーブ減速や明示的停止を動的に変更可能に。

| 横加速度上限 | 実測横加速度ピーク | 最急カーブ速度 | 所要時間 |
| :--- | :--- | :--- | :--- |
| 0.4 m/s² | 0.383 m/s² | 0.425 m/s | 4.270 s |
| 1.6 m/s² | 1.504 m/s² | 0.851 m/s | 2.924 s |

- **検証**：132 件の自動テスト合格、デスクトップ／モバイルブラウザ確認および 5 パッケージ独立インストール検証完了。

---

## Physora 0.2 ベースライン（Rig 0.7.1 · Motion 0.12.1 · Human 0.12.0 · Surface 0.11.0）

- 120 Hz・20 チェーン最大伸展の中央値を約 2.03 ms → **0.38 ms** へ短縮；
- 120 Hz・81 ノード全身人体拘束の中央値を約 1.33 ms → **0.61 ms** へ短縮；
- 既存 5 ベンチマークの軌道出力が最適化前と完全一致、123 件の自動テスト合格。

---

## Motion 0.11 · 寸法適応とコンプライアント接触フィードバック

体格・腕長・リンク比に応じた自動動作適応を実現し、自由動作（比率スケーリング）と実空間接触（ワールド座標維持・未到達距離通知）を分離。目標押込み 12 mm において関節力フィードバック有効時は実押込み 9.20 mm・垂直反力 4.94 N へ自然に譲歩（無効時 12.00 mm・7.05 N）。96 件の自動テスト合格。

---

## Motion 0.10 ~ 0.1 過去マイルストーン要約

- **Motion 0.10**：多層軟体材料、定力押込み制御、多点荷重配分、剛体双方向反力連携（12 N 定力で軟芯 13.76 mm / 硬芯 6.95 mm）；84 件合格。
- **Motion 0.9**：大規模動的メッシュの最近点検索を約 50 倍高速化（131,072 三角形で 0.584 ms → **0.0116 ms**）、連続貫通防止と曲面ドラッグ対応；72 件合格。
- **Motion 0.8**：多軌道同期とスキニングメッシュ動的接触連携（3,560 頂点・120 Hz で 1 フレーム P95 0.956 ms、密着誤差 < 0.001 mm）；64 件合格。
- **Motion 0.7**：平面・回転曲面の軟体接触、多点ドラッグ回復、経由点の連続接続（11,481 頂点で平面 P95 0.113 ms / 曲面 0.172 ms）；57 件合格。
- **Motion 0.6**：フレーム間連続衝突予測、滑らかな有界駆動、能動回避；50 件合格。
- **Motion 0.5**：ローカル GLB リターゲティング、自己衝突検出、依存ゼロ軟体サーフェス試作；41 件合格。
- **Motion 0.4**：汎用リグ（`@physora/rig` ~7 KB）と人体プリセット（`@physora/human` ~3 KB）を完全分離；29 件合格。
- **Motion 0.3**：3 次元多関節連動と逆関節防止（1,800 フレーム反復で逆折れゼロ、把持誤差 < 1 mm）；23 件合格。
- **Motion 0.2**：滑らかな連続動作、多軌道ブレンド、障害物回避、剛体把持（3,000 並列計算：TS 2.863 ms vs Rust/WASM 2.471 ms）；16 件合格。
- **Motion 0.1**：独立モーションモジュールと TS vs Rust/WASM 基準計測（30,000 軌道：TS 128.4 μs vs Rust/WASM 直接参照 85.1 μs、数値誤差ゼロ）；9 件合格。

---

## 設立ビジョンと基本原則

> **Simple things should be simple. Complex things should be possible. New technologies should be pluggable.**

基本設計原則：`Simple First`、`AI Native`、`Physics Aware`、`Motion Native`、`Representation Agnostic`、`Web Native`、`Modular`、`Open by Design`。
