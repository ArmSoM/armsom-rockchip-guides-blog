---
title: RK3576 のハードウェア立ち上げ：最小システムと初回電源投入の確認
description: SoC設計とCM5キャリアボードの明確な境界を持つ、電力、クロック、リセット、ブートメディア、およびデバッグアクセスを介して繰り返し可能なパス。
excerpt: SoC設計とCM5キャリアボードの明確な境界を持つ、電力、クロック、リセット、ブートメディア、およびデバッグアクセスを介して繰り返し可能なパス。
translation_key: rk3576-hardware-bringup
slug: rk3576-hardware-bringup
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
image: /assets/hardware-design-series/rk3576-hardware-bringup-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3576 のハードウェア立ち上げ：最小システムと初回電源投入の確認

![読書ガイド](/assets/hardware-design-series/rk3576-hardware-bringup-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3576_Hardware_Design_Guide_V1.1_20240528_CN.pdf` · V1.1 · §2.1、§2–3

## 最小限のシステムを確立する {#establish-a-minimum-system}

セクション 2.1 RK3576ハードウェア設計ガイドV1.1は、クロック、リセット、ブート、JTAG、UART、メモリをカバーしています。 繰り返し起動する設定から、シリアルログと回復を許可します。 カメラ、ディスプレイ、高速周辺機器を1回ずつ追加し、故障が特定の変更に関連できるようにします。

DDR、クロック、レギュレータは、カスタムSoCボードの最小システムの一部です。 CM5 では、モジュールインターフェイスとキャリアのドキュメントから始めます。内部チップレールはモジュール供給入力ではありません。 Sige5はアプリケーションベースラインを確立できますが、他のボードの電気設計を検証しません。

## 初回起動を承諾する前に5つのチェック {#five-checks-before-accepting-first-boot}

| エリア | パワーの前に | 保持する証拠 |
| --- | --- | --- |
| パワー | BOM、電圧、極性、短距離および現在の限界 | 入出力電流、レール、起動トランジェント |
| 時計 | 水晶、負荷ネットワークおよびrouting | 適したプロービング方法と測定される頻度および波形 |
| リセット | 供給ドメイン、プル、リセットソース | レール安定化とリセットリリースのタイミング |
| ブート | メディア、構成抵抗器、積込み機および板修正 | カーネルを経由して完全なブートログ |
| デリバリー | UART、回復パス、テストポイント | 繰り返し可能なコールドブート、リセット、回復 |

セクション 2.1.1 は外的な 24MHz の水晶を使用して主要なクロック回路を記述します。 CM5キャリアデザイナーが回路を複製する指示はありません。 リセットとUART電圧レベルは、実際の信号ドメインにマッチする必要があります。

## スタートアップの失敗を絞り込む {#narrow-down-startup-failures}

サイレントシリアルポートでは、アダプターの電圧、地面、TX/RX、バウドレート、電源、リセットを点検し、画像を交換する前にチェックします。 Loaderが実行してもカーネルがない場合は、DDRの初期化、ストレージ、イメージ、およびデバイスツリーの互換性をチェックしてください。 Linux のブートが終わったら、周辺電力、ピン マルチプレックス、クロックおよびドライバーを別に調査して下さい。

一度に変数を1つ変更します。 回路図とモジュールのリビジョン、画像チェックサム、ログを記録します。 成功したブートは、繰り返しコールドスタート、パワーロス回復と負荷テストで続きます。 1つのブートは、生産受け入れテストではありません。

## ArmSoM でメソッドを適用します。 {#apply-the-method-with-armsom}

カスタムキャリアに移動する前に、CM5コンパニオンIOボードにソフトウェアベースラインを確立します。 Sige5では、周辺モデル、ケーブルおよび電源条件を記録します。 このワークフローは、ユニバーサルの電圧テーブルではなく、ボード固有のレビューの代替品であるエンジニアリングチェックリストです。

## ソースの図 {#source-illustration}

[![ソースイラスト — rk3576](/assets/hardware-design-series/rk3576-en.webp)](/assets/hardware-design-series/rk3576-en.webp)

英語の原資料に掲載された図です。リファレンス設計を示すもので、ArmSoM ボードの回路図ではありません。

`RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf` · PDF p. 22.

## 製品と開発リソース {#products-and-development-resources}

- **CM5** — [製品ページ](https://www.armsom.org/cm5)・[ドキュメント](https://docs.armsom.org/armsom-cm5)
- **Sige5** — [製品ページ](https://www.armsom.org/sige5)・[ドキュメント](https://docs.armsom.org/armsom-sige5)

## このシリーズを続ける {#continue-this-series}

- [ArmSoM CM5 キャリアボードチェックリスト:電源、起動およびインターフェイスの計画](/ja/articles/019-cm5-carrier-production/)
- [RK3576高速インターフェース:回路図とPCBを一緒にレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3588S ハードウェア設計:参考回路から CM7s キャリアへ](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)


<!-- rk3576-hardware-v11-deep-20261109 -->

## RK3576の最低システム:回路図のレビューから反復可能な初回起動まで {#rk3576-minimum-system-from-schematic-review-to-repeatable-first-boot}

最小限のシステムは、繰り返し冷房を行わなければならない、完全なログを提供し、回復を許可します。 ディスプレイ、カメラ、高速周辺機器を追加する前に、電源、クロック、リセット、DDR、ブートストレージ、およびデバッグアクセスを確立します。 既存の立ち上げワークフローを特定の設計ガイド制約で拡張します。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1–2.2

## モジュールキャリアからSoCボードを分離 {#separate-soc-boards-from-module-carriers}

RK3576ボードは、内部レール、DDR、PMIC設計が必要です。 CM5 キャリアはモジュールの入力供給、コネクターおよび信号の定義に続いています; 想定されるモジュール ピンに内部 SoC の柵の電圧を適用しません。 Sige5は、他のPCBの電気的検証ではなく、ソフトウェア/周辺ベースラインを提供します。

## 失敗したブートのステージを探します {#locate-the-failing-boot-stage}

UART出力なし、地上、電圧、TX/RX、デフォルト1500000bps設定、24MHzおよびRESET_Lをチェックします。 LoaderがDDRの初期化障害を報告する場合、メモリ部分、レイアウトテンプレート、DDRファームウェアを確認します。 カーネルが起動した後、デバイスツリー、供給、クロック、ピンのマルチプレックスを調べます。 一度に変数を変更し、失敗したログを保持します。

## 検証を再現可能にする {#make-validation-reproducible}

レコード基板/BOM リビジョン、画像チェックサム、ローダー/DDRファームウェア、SDK/BSP、カーネル、入力供給および周辺機器。 一貫した参照ポイントを使用して供給/リセット波形を保存します。コールドブート、ソフトウェアの再起動、中断された電力と回復のダウンロードを練習します。 これらはArmSoMハードウェアでテストを行っており、ユニバーサルの繰り返し数が規定されていません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| 主要な時計 | 24MHz | 水晶および負荷を点検して下さい;参照のコンデンサーは普遍的なではないです |
| リセットリリース | ≥1ms | 最後の柵が落ちた後;脈拍幅と明白 |
| 回復アクセス | USB2_OTG0_DP/DM + VBUSDET | ホスト専用の製品でもご予約 |
| DDRアドレス/データ | DQ/CA | 任意のスワップはありません。テンプレートとメモリ定義に従ってください |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・1-2/1-3](/assets/rk3576-hardware-series/rk3576-en-p22.webp)](/assets/rk3576-hardware-series/rk3576-en-p22.webp)

オリジナル・PDF 22・1-2/1-3

## ArmSoM製品開発パス {#armsom-products-and-development-path}

CM5は、カスタムキャリアに統合コンピューティングをもたらします。 Sige5は、初期のLinuxと周辺評価をサポートしています。 SoCインターフェース機能では製品が露出するわけではありません。 購入やレイアウト前にコネクタ、ボードリビジョン、システムイメージをチェックします。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## シリーズ読書注文 {#series-reading-order}

- [RK3576 ハードウェア設計シリーズ:最小システムから DDR および USB](/ja/articles/rk3576-hardware-design-series/)
- [RK3576時計設計:24MHzクリスタル、32kHzスタンバイと周辺クロック](/ja/articles/rk3576-clock-circuit-design/)
- [RK3576 リセット設計: NPOR、RK806S-5、ウォッチドッグおよびサーマルシャットダウン](/ja/articles/rk3576-reset-watchdog-design/)
- [RK3576 ブートおよびデバッグの設計: ストラップ、Maskrom、UART および JTAG](/ja/articles/rk3576-boot-debug-design/)
- [RK3576 レールとデカップリング: CPU、GPU、NPU、および LOGIC の供給計画](/ja/articles/rk3576-power-domain-design/)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
