---
title: RK3576 の高速インターフェース：回路図と PCB を併せて確認
description: 単一のトレースの長さのルールではなく、リソース共有、電力、および完全な信号チャネルに関するインターフェイスレビューを作成してください。
excerpt: 単一のトレースの長さのルールではなく、リソース共有、電力、および完全な信号チャネルに関するインターフェイスレビューを作成してください。
translation_key: rk3576-high-speed-interface-design
slug: rk3576-high-speed-interface-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM5
- Sige5
tags:
- Rockchip
- ArmSoM
- ハードウェア設計
image: /assets/hardware-design-series/rk3576-high-speed-interface-design-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3576 の高速インターフェース：回路図と PCB を併せて確認

![読書ガイド](/assets/hardware-design-series/rk3576-high-speed-interface-design-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3576_Hardware_Design_Guide_V1.1_20240528_CN.pdf` · V1.1 · §2.1、§2–3

## 実際のエンドポイントを定義する {#define-the-real-endpoint}

ソースは、§2.3 のインタフェース回路、8GT/s の信号および§3.4 のモジュール固有の PCB の指導をカバーします。 周辺機器、動作モード、コネクタ、ケーブルから始まる。 チップ図に示されているリソースは、必ずしもすべての露出またはモジュールで同時に利用できるわけではありません。

リスト PHY共有、制御バス、供給およびソフトウェアの依存関係 カメラ、ディスプレイ、ストレージ、ネットワーク。 CM5モジュールピンまたは実際のSige5ボードリビジョンをオンにして、リソースを割り当てる前にチェックします。

## 回路図とレイアウトを一緒に確認する {#review-the-schematic-and-layout-together}

| エリア | シュケマティックレビュー | レイアウトレビュー |
| --- | --- | --- |
| 差分チャネル | 方向、カップリングおよび保護 | インピーダンス、参照平面、ビアスおよびパッドの不連続 |
| 周辺制御 | リセット、有効化、バスおよび電圧ドメイン | 分離およびアクセス可能なテスト ポイント |
| コネクタ | 正確な部分、ピンおよびシールド接続 | フットプリント、パスとオリエンテーション |
| パワー | ピーク電流とシーケンシング | 解凍、電流ループ、熱路 |

ガイドは、BGAパッド、ガラス織効果、差動バイス、カップリングコンデンサ、ESD部品、コネクタパッドについて議論しています。 ローカル参照プレーン無効化アドレス特定のパラシティック;任意の高速ルートの下に地面を分割する許可ではありません。

## 完全なチャネルを予算 {#budget-the-complete-channel}

モジュールの跡、コネクター、キャリア、ケーブルおよび周辺PCBを含んで下さい。 マッチングの長さは1つの制約だけである:スタブ、参照の変更および保護キャパシタンスは余白を減らすことができます。 関連するインタフェースモードと、ファクショナーのスタックアップ計算から数値制限を得られる。非関連バスではなく。

## 検証ループを閉じる {#close-the-validation-loop}

意図した速度で各インターフェイスをテストし、隣接するインターフェイスおよび適用concurrencyをテストして下さい。 結合された負荷の下の失敗はまた力の一時的な調査、熱、帯域幅およびドライバーを必要とします。 記録ケーブル、周辺機器、BSP、基板のリビジョン 速度を減らすことは診断を助けるかもしれませんが、元の速度の条件を渡しません。 CM5 または Sige5 プロトタイプをカスタム製品に移動するときに実際のチャンネルを無効化します。

## ソースの図 {#source-illustration}

[![ソースイラスト — rk3576](/assets/hardware-design-series/rk3576-en.webp)](/assets/hardware-design-series/rk3576-en.webp)

英語の原資料に掲載された図です。リファレンス設計を示すもので、ArmSoM ボードの回路図ではありません。

`RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf` · PDF p. 22.

## 製品と開発リソース {#products-and-development-resources}

- **CM5** — [製品ページ](https://www.armsom.org/cm5)・[ドキュメント](https://docs.armsom.org/armsom-cm5)
- **Sige5** — [製品ページ](https://www.armsom.org/sige5)・[ドキュメント](https://docs.armsom.org/armsom-sige5)

## このシリーズを続ける {#continue-this-series}

- [RK3576 ハードウェアの立ち上げ: 最小システムと最初の電源チェック](/ja/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 キャリアボードチェックリスト:電源、起動およびインターフェイスの計画](/ja/articles/019-cm5-carrier-production/)
- [RK3588S ハードウェア設計:参考回路から CM7s キャリアへ](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)


<!-- rk3576-hardware-v11-rest-20261109 -->

## RK3576高速インターフェース:インピーダンス、リターンパス、スタブ、チャンネルレビュー {#rk3576-high-speed-interfaces-impedance-return-paths-stubs-and-channel-review}

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §3.3–3.4

## 差分ペアは、すべての共有ルールはありません {#differential-pairs-do-not-all-share-one-rule}

参照値には、PCIeデータ85Ω、PCIe REFCLK 100Ω、eDP 90Ω、専用DP 100Ω、USB共有DP 95Ωが含まれます。 毎組から100Ωに設定するのではなく、ネットクラスで制約を定義します。 所要時間は、ビアスとパッケージが含まれます。 ペア間の対面マッチングとマッチングは、異なる制約です。 Wは、トレース幅と間隔を意味します。エアギャップではなく、センター距離を意味します。

## ネアット・メンダーズよりも継続的事項を返す {#return-continuity-matters-more-than-neat-meanders}

参照プレーンギャップを横断しないでください。一般的なガイダンスは、少なくとも40milの速い信号を平面エッジから保持します。 レイヤー変更時に、近くの地面を経由して追加します。 試験ポイント、コネクターおよびコンポーネントパッドは、スタブまたは中止を作成します。 大型パッドの下の局所救済は、参照ジオメトリとシミュレーションを必要とし、全体のペアの下にある地面の除去を必要としません。 12milを超えるスタブでSI評価をするためのガイド呼び出し。

## 回路図とレイアウトレビューを接続する {#connect-schematic-and-layout-reviews}

特定のインターフェイスのソース方向に応じてダンピングを配置します。, 一般的なTX / RXラベルルールではありません. 短絡経路でESDをエントリーに。 文書 SoC、パッケージ、PCB、保護、コネクタ、ケーブルおよび受信機を1つのチャネルとして;必要な場所をシミュレートし、プロトタイプをテストして下さい。 既存の高速記事を元のコンテンツを削除せずに拡張します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 参照平面の端の間隔 | ≥40mil |
| アスタブ評価閾値 | >12ミル |
| クロック抵抗器参照距離 | ≤400mil |
| データ/REFCLK PCIe | 85Ω / 100Ω |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576高速インターフェース:インピーダンス、パス、スタブ、チャンネルレビュー・3-18](/assets/rk3576-hardware-series-2/rk3576-en-p180.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p180.webp)

オリジナル・PDF 180・3-18

[![RK3576高速インターフェース:インピーダンス、パス、スタブ、チャンネルレビュー・3-29](/assets/rk3576-hardware-series-2/rk3576-en-p184.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p184.webp)

オリジナル・PDF 184・3-29

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 PCB スタックアップとファンアウト: 6/8 層および混合ピッチ BGA](/ja/articles/rk3576-pcb-stackup-fanout/)
- [RK3576 パワー PCB および PDN: RK806S-5、フィードバックおよび高電流ループ](/ja/articles/rk3576-power-pcb-pdn-design/)
