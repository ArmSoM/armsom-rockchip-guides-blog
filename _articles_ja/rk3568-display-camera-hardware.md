---
title: RK3568の表示およびカメラ:VOP、MIPI、HDMIおよび力
description: RK3568ディスプレイとカメラ:VOP、MIPI、HDMI、電源 — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。
translation_key: rk3568-display-camera-hardware
slug: rk3568-display-camera-hardware
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- ハードウェア設計
- PCB
image: /assets/localized/figures/en/1d618f8653d54f5299b2.webp
excerpt: RK3568ディスプレイとカメラ:VOP、MIPI、HDMI、電源 — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568の表示およびカメラ:VOP、MIPI、HDMIおよび力

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §2.3.9–2.3.10;§3.2.25–3.2.26 · EN PCB §1.4、§1.7、§1.9–1.10、§1.16–1.18**

## ディスプレイコントローラはコネクタカウントではありません {#display-controllers-are-not-connector-counts}

ソースVOPは、HDMI2.0、MIPI DSI、LVDS、eDP、RGBおよびBT1120/656パスを多重化するサブパスを供給する3つの出力ポートを持っています。 HDMI2.0 は 4096×2160@60Hz まで指定します。 DSI TX0は1920×1080@60Hzで、コンボPHYを1280×800@60Hzで指定するLVDS TXと共有します。 VOP ルーティングと BSP を同時出力するので、すべてのインタフェース名を追加するのではなく、同時出力を実現します。

## カメラのデータ、時計、レールをセットとして見直します {#review-camera-data-clocks-and-rails-as-a-set}

4レーンCSI RX PHYは、4レーンまたは2レーンのリンクをサポートしています。 分割モードD[1:0]では、CLK0とD[3:2]はCLK1を使用します。 実際のセンサーデータシートからAVDD/DOVDD/DVDD、PWDN、リセット、I2C、MCLKを選択します。 説明1.8V→1.2V→2.8Vのシーケンスは、ユニバーサルではなく、参照です。 同一のI2Cアドレスを持つ2つのセンサーは、競合処理が必要です。ガイドでは、I2Cバスを分離することをお勧めします。

## 保護および高速制約 {#protection-and-high-speed-constraints}

HDMI TMDS ESDの副産物キャパシタンスは≤0.4pFです;他の信号は推薦された≤1pFです。 rEXTは1620Ω、1%です。 HDMI PCBの対面誤差は<12milおよびクロック/データペアの不一致<480milです。 MIPI は、ペアと <36mil のデータからクロック内で <12mil を使用します。 コネクターの地上ピンと隣接する差分ペアを分離し、コネクタの近くでショートテストポイントスタブ付き。 バックライト、タッチ、センサーの製品を検証に含めます。

## VGAは橋を必要とします {#vga-requires-a-bridge}

RK3568は、ネイティブVGAを提供していません。 ソースは、RTD2166などの外部ブリッジを使用します。 ディスプレイ機能リストは、ネイティブVGAポートの証拠ではありません。 電源、リセット、HPD、5Vの同期、75Ωのビデオ終了およびコネクターTVSのための橋の設計に続いて下さい。 例えば、回路図を移植する際には、RTD2166 Pin32 100kΩプルダウンは、気に取り外しません。

## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| HDMI | 100Ω±10%;イントラ <12mil> CLK/データ <480mil |
| MIPI | 100Ω±10%;イントラ <12mil> データ/CLK <36mil> |
| LVDS | 100Ω±10%;イントラ <20mil> データ/CLK 60mil |
| eDP | 100Ω±10%; 逆 <12mil> 100nF±20% |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568ディスプレイとカメラ:VOP、MIPI、HDMI、パワー - 中国ハードウェアガイド、PDF 91](/assets/localized/figures/en/1d618f8653d54f5299b2.webp)](/assets/localized/figures/en/1d618f8653d54f5299b2.webp)

中国語のハードウェアガイド・PDF 91

[![RK3568ディスプレイとカメラ:VOP、MIPI、HDMI、パワー - 中国ハードウェアガイド、PDF 95](/assets/localized/figures/en/150a613d8cc7cc01aecc.webp)](/assets/localized/figures/en/150a613d8cc7cc01aecc.webp)

中国語のハードウェアガイド・PDF 95

[![RK3568ディスプレイとカメラ:VOP、MIPI、HDMI、電源 - 中国ハードウェアガイド、PDF 98](/assets/localized/figures/en/b32dbd3797614bf3b422.webp)](/assets/localized/figures/en/b32dbd3797614bf3b422.webp)

中国語のハードウェアガイド・PDF 98

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 イーサネット ハードウェア:デュアル GMAC、RGMIIおよびQSGMII](/ja/articles/rk3568-ethernet-rgmii-qsgmii-hardware/)
- [RK3568 音声と制御:I2S、UART、SPI、CAN、I2C](/ja/articles/rk3568-audio-control-interfaces-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
