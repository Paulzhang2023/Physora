# Physora ロードマップ

[English](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md) | **日本語** | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md)

[プロジェクト概要](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) · [開発ログ](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md) · [GitHub リポジトリ](https://github.com/Paulzhang2023/Physora)

**Physora 0.2 はシステムレベルのマイルストーンです。** Motion・Rig・Human・Surface はそれぞれ独立してバージョンを更新します。以下は中核機能の開発順序と目標です。

---

## Physora 0.2 · 曲線モーションと軌道計画

| 領域 | 段階・優先度 | 主な目標 |
| :--- | :--- | :--- |
| 経路と時間の分離 | 0.12.4 ~ 0.12.5 · P0 | 独立した空間曲線経路、カーブ自動減速、滑らかな通過および明示的停止制御 |
| 制約付き速度計画とオンライン目標変更 | 0.12.5 / 0.12.8 · P0/P1 | 速度・加速度上限を厳守した滑らかな発進・停止、多軸同期、および実行中のシームレスな再計画 |
| 空間姿勢軌道 | 0.12.6 · P0 | 並進と回転の時間基準を共有し、大角度回転や純回転でも連続性を維持 |
| マルチウェイポイント大域平滑化 | 0.12.7 · P1 | 複数経由点と境界条件から大域的に滑らかな軌道を生成し、安全コリドー制約へ段階的に拡張 |

---

## エンジニアリング基盤とインタラクティブ制御

| 段階 | 主なデリバリー |
| :--- | :--- |
| **0.12.1 ~ 0.12.2** | コアソルバーの低メモリ最適化、高周波安定性検証、数値一貫性リグレッション |
| **0.12.3** | 高並列用途向けの任意 Rust/WASM 高速化プロトタイプ評価（純 TypeScript を既定維持） |
| **0.13** | 空間コンプライアンスとハイブリッド力・位置制御（法線力制御 + 接線経路追従） |
| **0.14** | 複雑な動的曲面上の連続接触追跡、変形追従、相対運動センシング |
| **0.15** | 多軸力・トルクフィードバック、摩擦応答、多点荷重配分 |
| **0.16** | 両腕・多エンドエフェクタ協調把持、閉ループ拘束、動的障害物再計画 |
| **0.17** | 慣性・運動量・動的バランス制御 |

---

## 現在の進捗

- **0.12.1 ~ 0.12.2**：高周波ソルバー最適化と数値一貫性リグレッションを完了。120 Hz の多チェーン・全身計算時間を大幅に短縮しつつ履歴結果と完全一致。[開発ログを見る](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md)
- **0.12.3**：任意のネイティブ／WASM バッチ評価は計画中。現時点ではツールチェーン不要の純 TypeScript を標準とします。
- **0.12.4**：空間曲線経路、カーブ自動減速、姿勢軌道、マルチウェイポイント平滑化のローカル検証を完了。
- **0.12.5**：多関節ソルバーとの閉ループ姿勢追従を 60 / 120 / 240 Hz・各種アーム長・両足固定全身シナリオで検証完了、**138 件のテストがすべて合格**。[開発ログを見る](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md)
- **Avatar 0.1 / Expression 0.1** · 動作のリターゲティングと表情。今後は骨格の対応範囲、体型パラメータ、衣服の変形を検証します。
- **次期計画**：実行中オンライン目標変更（0.12.8）と安全コリドー制約（0.12.7）を進め、0.13 ハイブリッド力・位置制御に着手します。

---

## 継続的な品質基準

- **決定論と再現性**：同一バージョン・ランタイム・ステップ幅での再現性を保証し、クロスプラットフォーム誤差上限を明確化。
- **高周波ベンチマーク**：60 / 120 / 240 Hz および単一チェーン〜大規模多チェーンのテール遅延とメモリ負荷を継続計測。
- **モジュール分離**：モーション・リグ・サーフェス各コアのレンダラー非依存と独立パッケージ検証を維持。

---

## ライセンスと公開計画

- **無償利用**：個人開発者、学術研究、および **10 名以下の小規模チーム（≤ 10 名）** は無料。
- **商用ライセンス**：**10 名を超えるチーム・組織（> 10 名）** は商用契約が必要です。[@Paulzhang2023](https://github.com/Paulzhang2023) までご連絡ください。
- 正式な `LICENSE` ファイルと npm パッケージは、主要 API 契約の安定後にソースコードとともに公開予定です。
