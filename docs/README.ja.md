# Physora

**TypeScript 向けのレンダラー非依存・ヘッドレス 3D モーション、キネマティクス & 軟体接触シミュレーションエンジン。**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | **日本語** | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[ロードマップ Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [開発ログ Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

---

## Physora とは？

Physora は新たな 3D レンダリングエンジンではなく、Web 3D とエンジニアリングシミュレーションの間に欠けていた **モーション制御・逆運動学（IK）・軟体接触力学カーネル** を提供するプロジェクトです。

ロボットアーム、人体スケルトン、閉ループ機構、変形可能な接触面を単一のヘッドレスかつ決定論的な TypeScript アーキテクチャで記述でき、**Node.js** でのオフライン一括検証から **Three.js / WebGPU** などのリアルタイム描画までシームレスに駆動できます。

* **レンダラー非依存**：コアパッケージ（`rig`、`surface`、`motion`、`human`）はブラウザ API や特定のレンダラーに一切依存しません。
* **実務エンジニアリング志向**：Web ロボティクス・遠隔操作、Embodied AI の軽量ヘッドレス検証、産業用デジタルツイン、医療・ウェアラブル分野の軟体接触シミュレーションに適しています。

---

## アーキテクチャとモジュール

| モジュール | 主な機能 |
| :--- | :--- |
| **`@physora/motion`** | 幾何経路と時間スケーリングの分離（3 次スプライン / ベジェ / 円弧、弧長逆算、曲率速度制限）、7 区間 S 字加減速と多軸位相同期、SE(3) 姿勢軌道（SO(3) 回転スプライン / スクリュー補間）、Minimum-Jerk/Snap 最適化、`PoseFollower`、コンフィギュレーション空間計画、陰的力制御軸 |
| **`@physora/rig`** | 依存ゼロのツリー・閉ループリグ、6-DOF タスク空間 QP-IK、自由回転ポインティング、タスク優先度制御、距離速度ダンパーガード、カプセル連続衝突スイープ（`sweepCapsules`） |
| **`@physora/human`** | 独立した人体リグプリセット（81 ノード全身 / 25 ノード簡易版）、体格・腕長のパラメトリック調整、両足固定および一歩踏み出しの全身リーチ協調 |
| **`@physora/surface`** | 依存ゼロの動的三角形メッシュ BVH 空間検索と連続貫通防止スイープ、接線スティック・スリップドラッグ（`MeshDrag`）、多層 Kelvin–Voigt 粘弾性パッド（`LayeredPad`）、変形ソリッド接触反力 |
| **`@physora/core` & Adapters** | 固定タイムステップループ、`@physora/rapier`（Rapier WASM 剛体インパルス連携）、`@physora/three`（GLB スケルトンバインディング・描画補間） |

---

## 検証済みローカルベースライン（Physora 0.2 開発中）

現在は **Physora 0.2**（曲線軌道計画、`TaskRig` 閉ループ追従、および次期ハイブリッド力・位置制御）を中心に開発を進めています：

* **自動テスト**：軌道・姿勢追従・グローバル QP-IK・閉ループ拘束・動的メッシュ・多層軟体材料を含む **138 件のユニットテストがすべて合格**。デスクトップ／モバイル幅のブラウザ動作確認も完了。
* **高周波ソルバーベンチマーク**（Apple M5 Pro · Node.js 24.24.0 · ソフトウェアシミュレーション）：
  * 120 Hz で 20 本のシリアルチェーン最大伸展時の 1 ティック中央値 **0.38 ms**；
  * 120 Hz で 81 ノード全身人体 QP-IK の 1 ティック中央値 **0.61 ms**；
  * **`PoseFollower` + `TaskRig`**（60 / 120 / 240 Hz）：ロボットアームおよび身長 1.55 m / 1.85 m 両足固定リーチでの最大位置追従誤差 **< 0.5 mm**、両足ドリフトは浮動小数点精度レベル（~10⁻¹⁵ m）。

詳細なベンチマーク表と制限事項は [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)、今後の計画は [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) をご覧ください。

> 注：現在このリポジトリではプロジェクト概要・ロードマップ・ローカル検証ログを公開しています。ソースコードおよび npm パッケージの正式公開は準備中です。すべての計測値はソフトウェアシミュレーションによるものです。

---

## ライセンスと商用利用

Physora は小規模チームに配慮した 2 層ライセンス方針を採用しています（正式な `LICENSE` ファイルはソース公開と同時に提供されます）：

* **無償利用（Free Tier）**：個人開発者、学術研究、および **10 名以下の小規模チーム（≤ 10 名）** は無料で利用できます。
* **商用ライセンス（Commercial License）**：**10 名を超えるチームまたは企業・組織（> 10 名）** による本番運用、商用製品への組み込み、または大規模な社内利用には商用ライセンスが必要です。

商用ライセンス、カスタムソルバー開発、または技術相談については、GitHub 上で作者本人まで直接ご連絡ください：**[@Paulzhang2023](https://github.com/Paulzhang2023)**（または本リポジトリの Issue よりお問い合わせください）。
