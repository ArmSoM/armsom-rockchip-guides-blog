---
title: Rockchip の試作から量産へ：工程要件と検査記録
description: 再フロー、ステンシル、ストレージの周囲と生産テスト、ArmSoMモジュールの統合からベアチップアセンブリを分離するためのRK3576とRK3588プロセス参照を比較します。
excerpt: 再フロー、ステンシル、ストレージの周囲と生産テスト、ArmSoMモジュールの統合からベアチップアセンブリを分離するためのRK3576とRK3588プロセス参照を比較します。
translation_key: rockchip-hardware-production-checklist
slug: rockchip-hardware-production-checklist
lang: ja
date: '2026-11-09'
last_modified_at: '2026-12-01'
author: ArmSoM 編集部
category: production
products:
- CM5
- CM7s
- AIM7
- LM7
- Sige7
tags:
- Rockchip
- ArmSoM
- ハードウェア設計
image: /assets/hardware-design-series/rockchip-hardware-production-checklist-en.svg
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Rockchip の試作から量産へ：工程要件と検査記録

![読書ガイド](/assets/hardware-design-series/rockchip-hardware-production-checklist-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3576_Production_Process_Requirements_V10_20240522_CN.pdf`・V1.0・§1–3

## モジュールアセンブリからの分離された破片の退潮 {#separate-chip-reflow-from-module-assembly}

チップリフロープロファイルは、パッケージのコンテキストに自動的に適用され、完全なCM5、CM7sまたはAIM7モジュールを再フローするわけではありません。 コネクター、熱材料およびエンクロージャは自身のアセンブリ条件を持っています。 モジュールは、SoCアセンブリの作業範囲を削減しますが、キャリアと製品品質はまだ独立した制御が必要です。

## ソースが指定するもの {#what-the-source-specifies}

セクション1.3は、プロセスエンジニアが、未処理の生産のレシピではなく、ボード、ペースト、機器に対して検証するための参考文献を提供します。

| アイテム | ソース参照 |
| --- | --- |
| ペースト | SAC305;フラックスの分率10%–11.5% |
| ライジング・ゲレンデ | 1–2℃/s |
| 150～180°Cの浸漬 | 60–90s |
| 20°C以上 | 60–80s |
| ピーク | 245±5℃; 15–30s |
| 秋の坂道 | 推薦された ≤2°C/s |

セクション 3.2.2 は r=0.05mm、側面 0.30–0.32mm およびステンシルの厚さ 0.1mm が付いている丸みのある正方形の開きを与えます。 これらは、すべてのパッケージではなく、RK3576のコンテキストに属しています。

## 貯蔵のwordingは明白を必要とします {#storage-wording-needs-clarification}

セクション2.2は、MSL 3、≤30°C/60%RHを状態し、開封後168時間以内に推奨使用を述べていますが、6時間のプレリフロードウェルについても言及しています。 MSL 1テーブル行は「≤300°C/85%RH」と言います。 これらは、未解決の条件や値を持つソースステートメントです。 貯蔵の助言として300°Cを使用するか、静かに6時間廃棄しないでください。 サプライヤーの明白を得、ロット ラベルおよび適当なプロセス指定に従って下さい。

## 工場の書類 {#documents-for-the-factory}

- スキーマティック、BOM、PCB、アセンブリおよびテスト ファイル。
- モジュールと周辺部数、リビジョン、置換ルールの完全化
- 確認されたプロセス変数、測定されたプロフィールおよび例外の処理。
- 画像チェックサム、プログラミング手順、シリアル番号の割り当てと結果報告。

別々の供給はテスト、ブート、インターフェイス機能および支えられた負荷を点検します。 パイロットビルド結果を使用してリリース基準を確立します。デスクトップのデモは工場出荷時の受け入れではありません。 プロセスやコンポーネントの変更後にレコードを見直し、再テストします。

## ソースの図 {#source-illustration}

[![ソースイラスト — 制作](/assets/localized/figures/en/c970b520b90854bb7042.webp)](/assets/localized/figures/en/c970b520b90854bb7042.webp)

中国語オリジナル、英語の数字が付属の素材にマッチしない 参照設計、ArmSoM板の回路図ではない。

`RK3576_Production_Process_Requirements_V10_20240522_CN.pdf`・PDF p. 7. .

## プラットフォームをマージすることなくRK3588プロセス参照を追加します。 {#add-the-rk3588-process-reference-without-merging-platforms}

このサプリメントは、8ページの`RK3588 Production Process Requirements V1.0_20230215.pdf`の技術的な体を使用しています。 各プラットフォームの値を別々に保ちながら、RK3576ガイドを拡張します。 これらは、完全なArmSoMモジュールまたはユニバーサルアセンブリのレシピを再フローする自動許可ではなく、プロセスレビュー参照です。

| パラメータ | RK3576の参照を主張する | RK3588 の参照を加えました |
| --- | --- | --- |
| ペースト合金/フラックス分岐 | SAC305; 10%–11.5% | SAC305; 10%–11.5% |
| ライジング・ゲレンデ | 1–2℃/s | 1–2℃/s |
| 150～180°Cの浸漬 | 60–90s | 60–120s |
| 20°C以上 | 60–80s | 60–90s |
| ピーク | 245±5℃; 15–30s | 245±5℃; 15–30s |
| 秋の坂道 | 推薦された ≤2°C/s | 推薦された ≤2°C/s |
| ステムの厚さ | 0.1mm | 0.1–0.12mm |

浸漬、液体とステンシルの厚さの上の時間が異なります。 最も広い間隔を選択すると、ソースがすべてのRockchipデバイスに与えるものではないルールが作成されます。



[![RK3588ベンダーリフロープロファイルイラスト](/assets/localized/figures/en/7d3a06c15dd5dd8e7cee.webp)](/assets/localized/figures/en/7d3a06c15dd5dd8e7cee.webp)

※RK3588 ベンダー再フロープロファイル図 — 元の中国図; 対応する英語図は、このバッチで見つかりませんでした。 `RK3588 Production Process Requirements V1.0_20230215.pdf`、PDF p。 必須項目



## 実際のアセンブリのプロファイルを検証する {#validate-the-profile-on-the-actual-assembly}

RK3588のソースは2〜10°Cでペースト冷凍を与え、3〜4hのために暖まる。 ロット指定と承認プロセスをクリアする。 オーブンの設定、コンベヤーの速度、板熱電対の位置および測定されたプロフィールを記録して下さい。 オーブンのセットポイントははんだ接合箇所の温度ではないです。

パッケージ、銅の重量、板厚さ、密度および熱固まりの変更の暖房。 パイロットビルドは、欠陥と一貫性を評価し、リワーク、リピート・リフロー、ロットレコードを保持する必要があります。 参照ボードプロファイルは、異なるPCBの検証を解除しません。

## 文言の曖昧さを保ちましょう {#retain-the-stencil-wording-ambiguity}



[![RK3588オリジナルステンシルアパーチャーイラスト](/assets/localized/figures/en/17fbb0e2adb1f2f05738.webp)](/assets/localized/figures/en/17fbb0e2adb1f2f05738.webp)

※RK3588オリジナルステンシル・アパーチャーイラスト — 原作図、対応する英数字はこのバッチに見つかりませんでした。 `RK3588 Production Process Requirements V1.0_20230215.pdf`、PDF p。 日 時



丸みのある角の`r=0.05mm`の正方形の開きは、0.1-0.12mmのステンシル厚さの「diameter=0.325~0.35mm」のサイズを、呼ぶ。 角径対角径があいまいです。 ガイドは、静かに横の長さに変えません。 正式なパッケージ/プロセス仕様に対するサプライヤーおよびステンシルメーカーで生産データを確認します。

## 湿気の処理およびベーキングは条件的です {#moisture-handling-and-baking-are-conditional}

ページの 7 リスト MSL 3、≤30°C/60%RH および 168h 開口部後、また退潮の前に 6h を述べている間。 MSL 1テーブルは`≤300℃/85%RH`を印刷します。 ストレージのアドバイスとして300°Cを使用しないでください。168hと6hの間の関係は明確化を必要とします。

同じページでは、`<20%RH`の下の湿気の暴露と乾燥貯蔵の後の `125±5℃ for 8–12h` を与えます。 これらは、ベアチップソースのコンテキストを記述します。 プラスチックコネクタ、バッテリー、接着剤などの部品を含むモジュールに直接適用しないでください。 パッケージラベル、多くの湿気の状態および承認されたプロセスを、開始、露出および焼く記録を保持して下さい。

## モジュールは依然として生産のトレーサビリティを必要とします {#modules-still-need-production-traceability}

AIM7かLM7はカスタム ボードのアセンブリの規模を変えますが、コネクター、はんだ付けする、キャリアおよびシステム条件を取除いません。 シリアル番号をハードウェア/ BOM、ファームウェアチェックサム、プログラミング結果、供給、DDR/ストレージ、ネットワーク/ディスプレイ、熱テストにリンクします。 失敗はたくさん追跡可能で、再現性のある再テスト可能であるべきです。

RK3588 の添加は、以前の RK3576 値と未解決のワーディングとは別々に残っています。 今回のアップデートでは、本番線の試用は行いません。

## 製品と開発リソース {#products-and-development-resources}

- **CM5** — [製品ページ](https://www.armsom.org/cm5)・[ドキュメント](https://docs.armsom.org/armsom-cm5)
- **CM7s** — [製品ページ](https://www.armsom.org/cm7s)・[ドキュメント](https://docs.armsom.org/armsom-cm7s)
- **AIM7** — [製品ページ](https://www.armsom.org/aim7)・[ドキュメント](https://docs.armsom.org/armsom-aim7)
- **LM7** — [製品](https://www.armsom.org/lm7)・[ドキュメント](https://docs.armsom.org/armsom-lm7)
- **Sige7** — [製品](https://www.armsom.org/sige7)・[ドキュメント](https://docs.armsom.org/armsom-sige7)

## このシリーズを続ける {#continue-this-series}

- [RK3576 ハードウェアの立ち上げ: 最小システムと最初の電源チェック](/ja/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 キャリアボードチェックリスト:電源、起動およびインターフェイスの計画](/ja/articles/019-cm5-carrier-production/)
- [RK3576高速インターフェース:回路図とPCBを一緒にレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3588S ハードウェア設計:参考回路から CM7s キャリアへ](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
