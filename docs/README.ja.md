# Physora

**TypeScript 向けのレンダラー非依存・ヘッドレス 3D モーション、キネマティクス & 軟体接触シミュレーションエンジン。**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | **日本語** | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[ロードマップ Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) · [開発ログ Development Log](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md)

**[すべての実験](https://paulzhang2023.github.io/Physora/?lang=ja)** · [双腕搬送](https://paulzhang2023.github.io/Physora/?dual) · [計画の検証](https://paulzhang2023.github.io/Physora/?plan)

ブラウザで体験できます。公開内容は資料と検証記録で、ソースと npm パッケージは準備中です。

| [適応型ハンド](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/) | [歩行](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=ja) | [協調搬送](https://paulzhang2023.github.io/Physora/?scene=team&lang=ja) |
| --- | --- | --- |
| [![適応型ハンド](https://paulzhang2023.github.io/Physora/demo-natural.jpg)](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/) | [![歩行](https://paulzhang2023.github.io/Physora/demo-walk.jpg)](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=ja) | [![協調搬送](https://paulzhang2023.github.io/Physora/demo-team.jpg)](https://paulzhang2023.github.io/Physora/?scene=team&lang=ja) |
| 物体を変えて指の動きを観察。 | 歩調を変えて足の接地を確認。 | 重心を動かして荷重の分担を確認。 |

---

## Physora とは？

Physora は、TypeScript 向けの軽量かつレンダラー非依存な **3D モーション制御・運動学ソルバー・軟体接触シミュレーションエンジン** です。

ロボットアーム、人体スケルトン、産業用リンク機構、変形可能な接触面を単一のヘッドレスかつ決定論的なアーキテクチャで駆動でき、**Node.js** でのオフライン一括検証から **Three.js / WebGPU** などのリアルタイム描画まで柔軟に連携します。

* **レンダラー非依存**：コアのモーション・リグ・サーフェス各モジュールはブラウザ API や特定レンダラーに依存しません。
* **実務エンジニアリング志向**：Web ロボティクス・遠隔操作、Embodied AI の軽量ヘッドレス検証、産業用デジタルツイン、インタラクティブな軟体接触シミュレーションに適しています。

---

## 基本アーキテクチャ

| モジュール | 概要 |
| :--- | :--- |
| **`@physora/motion`** | 滑らかな空間曲線軌道、カーブ自動減速、姿勢軌道協調、多軸同期、閉ループ軌道追従、障害物回避、力制御モーション |
| **`@physora/rig`** | 依存ゼロの汎用ツリー・閉ループ機構リグ、多自由度逆運動学（IK）、タスク優先度、関節リミット、連続衝突防止 |
| **`@physora/human`** | 独立した人体スケルトンプリセット（全身／簡易版）、体格・腕長の調整、全身リーチ協調 |
| **`@physora/surface`** | 依存ゼロの動的メッシュ接触検索、貫通防止検出、接線ドラッグ、多層軟体材料シミュレーション、接触反力フィードバック |
| **`@physora/core` & Adapters** | 固定タイムステップループ、剛体物理連携、レンダラーアダプター（Three.js や GLB リターゲティングなど） |

---

## ローカル検証

現在は精密制御と接触フィードバックの検証を優先しています。以下は実機で校正していないシミュレーション結果です。

**SDK 0.31.0 · 311/311 ✓**

* **高周波ソルバーベンチマーク**（Apple M5 Pro · Node.js 24.24.0 · ソフトウェアシミュレーション）：
  * 120 Hz で 20 本のシリアルチェーン最大伸展時の 1 ティック中央値 **0.38 ms**；
  * 120 Hz で 81 ノード全身人体拘束ソルバーの 1 ティック中央値 **0.61 ms**；
  * **閉ループ姿勢追従**（60 / 120 / 240 Hz）：ロボットアームおよび身長 1.55 m / 1.85 m 両足固定リーチでの最大位置追従誤差 **< 0.5 mm**、両足ドリフトは浮動小数点精度レベル（~10⁻¹⁵ m）。

詳細なバージョン履歴とベンチマークは [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md)、今後の計画は [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) をご覧ください。

> 注：現在このリポジトリではプロジェクト概要・ロードマップ・ローカル検証ログを公開しています。ソースコードおよび npm パッケージの正式公開は準備中です。すべての計測値はソフトウェアシミュレーションによるものです。

---

## ライセンスと商用利用

Physora は小規模チームに配慮した 2 層ライセンス方針を採用しています（正式な `LICENSE` ファイルはソース公開と同時に提供されます）：

* **無償利用（Free Tier）**：個人開発者、学術研究、および **10 名以下の小規模チーム（≤ 10 名）** は無料で利用できます。
* **商用ライセンス（Commercial License）**：**10 名を超えるチームまたは企業・組織（> 10 名）** による本番運用、商用製品への組み込み、または大規模な社内利用には商用ライセンスが必要です。

商用ライセンス、カスタムソルバー開発、または技術相談については、GitHub 上で作者本人まで直接ご連絡ください：**[@Paulzhang2023](https://github.com/Paulzhang2023)**（または本リポジトリの Issue よりお問い合わせください）。
