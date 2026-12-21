---
title: RK3568アーキテクチャ:DDR、ディスプレイ、共有PHY
description: RK3568 V1.2メモリ、メディア、共有PHY:コントローラーのカウントは同時ボードポートカウントではありません。
excerpt: RK3568 V1.2メモリ、メディア、共有PHY:コントローラーのカウントは同時ボードポートカウントではありません。
translation_key: rk3568-architecture-phy-resource-planning
slug: rk3568-architecture-phy-resource-planning
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- データシート
- ハードウェア設計
- ArmSoM
image: /assets/datasheet-series-20261110/rk3568-datasheet-p19.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

この記事では、指定されたデータシートのリビジョンを使用します。 値は、ArmSoM測定ではなく、ベンダー仕様です。新しいハードウェア検証は行いません。 実際のシリコンリビジョン、基板スキーマティック、SDK/BSP、カーネル、ドライバを確認します。 説明と編集可能なテーブルは、読み出しを手助けします。 完全な仕様とビット定義については、元のPDFを参照してください。

RK3568・RockchipRK3568データシート V1.2-20210601.pdf・PDF 7–19.**


[![RK3568アーキテクチャ:DDR、ディスプレイ、共有PHY](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

※オリジナル英語図、ソースPDF p 日 時 分


## 計算、メモリ、起動 {#compute-memory-and-boot}

CPU、GPU、NPUは別々のリソースです。 NPU仕様は、モデルフレームレートを直接決定しません。 Sige3の展開には、モデル変換、ドライバー、帯域幅検証が必要です。 最大DDR容量は装着できません。

| アイテム | 仕様/ソースノート |
|---|---|
| CPU | 4×Cortex-A55・Armv8-A・ネオン |
| GPU | Mali-G52・1コア/2エンジン |
| NPU | 1 TOPS · INT8/INT16/FP16/BFP16 |
| DDR | 32ビット・≦8 GB |
| DDR3/DDR3L/LPDDR3 | ≤2133 Mbit/s |
| DDR4/LPDDR4/LPDDR4X | ≤3200 ビット/秒 |
| ランキング | DDR3/DDR3L/DDR4: 2; LPDDR3/LPDDR4/LPDDR4X: 4 |
| ECC | 8 bit · DDR3/DDR3L/DDR4 |
| eMMC | 5.1・HS200・コマンドキュー・1/4/8ビット |
| NAND | 8ビット・4バンク・ECC 70ビット/1 KB・DDRクロック ≤75 MHz |
| FSPI | 1/2/4ビットSDR・シリアルNOR/NAND/pSRAM/SRAM |
| SRAM | 64 KB + PMU(プム) 8 KB |



## コーデックとイメージパス {#codecs-and-image-paths}



| アイテム | 仕様/ソースノート |
|---|---|
| デコード | H.265 Main10 YUV420/H.264 Main10 YUV400/420/422/VP9 プロフィール 0/2:4096×2304 @60 |
| その他のデコード | VP8/VC-1/MPEG-4/2/1: 1920×1088 @60; H.263: 720×576 @60 |
| エンコーダ | H.264 BP/MP/HP L4.2: 1920×1080 @60; H.265 MP L4.1: 1920×1080 @60 か 4096×4096 @10 (タイル) |
| JPEG | 解読 ≤8176×8176/76 Mpixel/s; 符号化 ≤8192×8192/90 Mpixel/s |
| RGA | 入力 ≤8192×8192; 出力 ≤4096×4096; 1/16–16をスケーリング; 回転/ミラー |
| MIPI CSI | 1×4レーンまたは2×2レーン・1レーン当たり≦2.5Gbit/s |
| DVP | 8/10/12/16ビット・≦150 MHz |
| ISP | ≤4096×2304;2フレームHDR |
| VICAP | 4 枚の ID; 作物; NV16/NV12 |



## 3 ディスプレイの組み合わせの限界 {#limits-of-three-display-combinations}

3つの出力は異なる天井を持ちます。それらはすべて最高のものを割り当てることができません。 デュアルMIPIモードでは、LVDSは使用できません。 VOP ルーティング、ピクセルクロック、ピン共有、ソフトウェアを一緒にチェックします。

| アイテム | 仕様/ソースノート |
|---|---|
| VOP | 2クラスター+ 2エスマー+ 2スマート; 4096×2304/2048×1536/1920×1080 @60 |
| HDMI | 1080p120か4096×2304 @60 ·≤10ビット ·HDCP 1.4/2.2 |
| eDP | 1.3・4レーン×2.7 Gbit/s・2560×1600 @60・PSR |
| MIPI DSI | 2×4レーン・1車当たり≦2.5Gbit/s;シングル1080p60 / デュアル2560×1440 @60 |
| RGB/BT.1120 | 1920×1080 @60 · ≤150 MHz |
| EBC | ≤2200×1650 · 16ビット · 16 の灰色のレベル ·スキャンごとの≤256 フレーム |



## 共有PHYと別々のPCIe 3.0 {#shared-phys-and-separate-pcie-30}

共有PHYごとに1つの機能を選択します。 別々のPCIe 3.0レーンは、両方が一緒に追加されていない1 x2または2 x1リンクを形成します。 基板コネクタにチップの未到達リソースをオンにすることはできません。

| アイテム | 仕様/ソースノート |
|---|---|
| マルチPHY0 | USB 3.0 OTG/SATA0 |
| マルチPHY1 | USB 3.0 ホスト/SATA1/QSGMII-SGMII |
| マルチPHY2 | PCIe 2.1/SATA2/QSGMII-SGMII |
| PCIe 3.0 の | 2レーン・2.5/5/8 Gbit/s; x2:RC/EP; x1コントローラ:RC |
| SATA | 3つのコントローラー・1.5/3/6 Gbit/s・AHCI 1.3.1 |
| QSGMII | 1 PCS;2 GMIIのコントローラーだけ |
| イーサネット | 2 MAC・RGMII 10/100/1000 または RMII 10/100 |
| USB 2.0 ホスト | 2 · 480/12/15 Mbit/s |



## 制御、音声およびサンプリング {#control-audio-and-sampling}



| アイテム | 仕様/ソースノート |
|---|---|
| SPI | 4つのコントローラー |
| I2C | 6・7/10-bitアドレス・100/400kbit/s/1 Mbit/s |
| UART | 10 · TX/RX FIFO 64バイト・≦4 Mbit/s;フロー制御UART0/1/3/4/5 |
| PWM | 16×32ビット、IR PWM3/7/11/15 |
| SARADC | 10ビット・8入力・≦1 MS/s |
| TSADC | 2チャンネル・≦50 kS/s・−20...120 °C |
| OTP | 8 ビット; 7 キロビットは安全です |
| I2S0/1 | 8つのチャネル;I2S0 HDMI/I2S1の外面 |
| I2S2/3 | 2 チャンネル |
| I2S | 16～32ビット・≦192 kHz |
| PDM | 8チャンネル・16～24ビット・≦192 kHz |
| VAD | I2S/PDM入力、振幅検出、マルチマイクストレージ |



## ソースの問題とプロジェクトチェック {#source-issues-and-project-checks}

メモリとPHYを割り当て、コネクタをチェックし、実際のワークロードを検証します。 メモリヘディングはLPDDR2に言及していますが、そのサポートリストはそれを省略します。サポートはここに確認されていません。 PCIe 2.1セクションのベース仕様3.0参照は、そのx1 PHYに8 Gbit/sを確立しません。 CPU/GPU maximaは電気テーブルにTBDを維持します。実際のSKUとBSPを確認してください。

## ArmSoM製品とアプリケーション制限 {#armsom-products-and-application-limits}

Sige3 は RK3568B2 を使用します。 この記事では、一般的なRK3568 V1.2データシートを参照し、B2の注文バリアント、ボードリビジョン、および露出されたインタフェースをチェックする交換はしません。

- [Sige3](https://www.armsom.org/sige3)・[Docs](https://docs.armsom.org/armsom-sige3)

## データシートシリーズとオリジナルPDF {#datasheet-series-and-original-pdf}

- [RK3568の概要](/ja/articles/rk3568-datasheet-v12/)
- [RK3568 パッケージとピン:全636ボール代](/ja/articles/rk3568-package-pin-reference/)
- [RK3568アーキテクチャ:DDR、ディスプレイ、共有PHY](/ja/articles/rk3568-architecture-phy-resource-planning/)
- [RK3568電気・熱ガイド:供給、I/Oおよび熱抵抗](/ja/articles/rk3568-electrical-power-thermal/)
- [PDFファイルのダウンロード](/assets/datasheet-series-20261110/Rockchip-RK3568-Datasheet-V1.2-20210601.pdf)
