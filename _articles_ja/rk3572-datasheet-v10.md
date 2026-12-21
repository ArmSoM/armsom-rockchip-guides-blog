---
title: RK3572データシートV1.1:仕様、インターフェイス、およびリビジョンの変更
description: V1.1 バルカン、DRAM 制限、ディスプレイポートおよびパッケージデータ、SoC 仕様とArmSoM Zero5 計画の明確な分離。
excerpt: V1.1 バルカン、DRAM 制限、ディスプレイポートおよびパッケージデータ、SoC 仕様とArmSoM Zero5 計画の明確な分離。
translation_key: rk3572-datasheet-v10
slug: rk3572-datasheet-v10
lang: ja
date: '2026-11-02'
author: ArmSoM 編集部
category: production
products: []
tags:
- RK3572
- ハードウェア設計
- ArmSoM
image: /assets/rk3572-hardware-20261119/rk3572-v11-block.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572 選択は CPU、NPU、マルチメディアおよびインターフェイスの組合せによって決まります。 メモリ、ストレージ、コネクタを選択する前に、チップ機能、PHY のマルチプレックスおよび基板実装を分離します。 このページは既存のURLを保持しながらV1.1に移動します。以前の参照は便利です。

## V1.0からV1.1に変更されたもの {#what-changed-from-v10-to-v11}

| アイテム | 仕様と限界 |
|---|---|
| GPU API の特長 | ヴァルカン1.2 → ヴァルカン1.4 |
| LPDDR4 / LPDDR4X | 制限を追加:ランク番号が2の場合、R17はサポートされません。 容量制限は、すべてのDRAM組織を検証しません。 |
| ビデオポート1 | 2048×1080 @ 60Hz、8ビット |

ソースは47ページ`Rockchip RK3572 Datasheet V1.1-20260413.pdf`です。 前回の記事ではV1.0(2026-03-24、51ページ)が使われていました。 ページのカウント変更はチップ機能の比例した変化を阻害しません。 新規の値と条件は優先されます。URLのv10はリンクの継続のみ保持されます。

[![RK3572機能ブロック図](/assets/rk3572-hardware-20261119/rk3572-v11-block.webp)](/assets/rk3572-hardware-20261119/rk3572-v11-block.webp)

*RK3572機能ブロック図*

## CPU、GPU、NPUおよび記憶 {#cpu-gpu-npu-and-memory}

| アイテム | 仕様と限界 |
|---|---|
| CPU | 2×Cortex-A73 + 6×Cortex-A53; ARMv8-A |
| CPUクラスター | 2× A73 / 4× A53 / 2×A53; L2: 512 / 512 / 256 KBそれぞれ |
| GPU | Mali-G310V2 MC1; OpenGL ES 3.2; OpenCL 3.0 フルプロファイル; Vulkan 1.4 |
| NPU | 4 TOPS (INT8のスパース); INT4/INT8/INT16;FP4/FP8/FP16/BF16;W4A16 |
| DRAM | LPDDR4/4X-4266;LPDDR5/5X-5500;32ビット;≤16 GB;≤4ランク |
| MCU | RISC-V Nuclei N320; 24 KB ILM; 8 KB Iキャッシュ; 8 KB Dキャッシュ |

4 TOPSをINT8 Sparseの資格とともに読みます。それはすべてのモデルのスループットではありません。 16 GB は、ゼロ5 メモリオプションではなく、アドレス制限です。 モデリング速度、メモリの帯域幅、冷却およびシステム電力は、特定のボード、ファームウェア、モデルで検証が必要です。

## ビデオコーデック、表示およびイメージの入力 {#video-codecs-display-and-image-input}

| アイテム | 仕様と限界 |
|---|---|
| 寸法: 265 / VP9 / AV1 / AVS2デコード | 8K @ 30 / 4K @ 120 |
| H.264デコード | 4K @ 60 |
| H.264 / H.265エンコード | 4K @ 40 |
| JPEG | 4K @ 60 |
| ISP | 12 の MP |
| ビデオポート0 | 4096 × 2160 @ 60 Hz; 10 ビット |
| ビデオポート1 | 2048の× 1080 @ 60のHz;8ビット |
| HDMI/eDP | HDMI 2.1/eDP 1.3 のコンボPHY;HDMI ≤4K @ 60 |
| MIPI DSI | 4レーン 2.5 Gbit/s/lane |
| MIPI CSI | 2×4レーンD-PHY; DVP |

出力・リンクの帯域幅と同時表示の最大デコードは別々の制限です。 V1.1ブロック図は、そのテキストリスト8K@30として、デコーダ4Kビデオデコーダをラベル付けします。 テキストコーデックとフレームレートの仕様を追っていきます。 ハードウェアガイドの事例は、4096×2160@60と2560×1600@60がデータシートのビデオポート1制限と競合します。 シリコン仕様の正式仕様と実際のBSPを検証するという約束はここにありません。

## 貯蔵、周辺機器およびパッケージ {#storage-peripherals-and-package}

| アイテム | 仕様と限界 |
|---|---|
| ストレージ | eMMC 5.1; UFS 2.0 HS-G3 ×2; SDMMC;FSPI 1/2/4/8ビット |
| 通信ネットワーク | 2×GMAC |
| USB | 2×USB 3.0 / USB 2.0 DRD |
| 低速 I/O | 12×UART、10×I2C、5×SPI、4×CAN、16×PWM |
| パッケージ | FCCSP550L; 14.3の× 15.5 mm;球0.25 mm;ピッチ0.42/0.52/0.65 mm |
| アセンブリ | MSL 3;SnAgCu |
| 接合温度 | <125 °C |
| 熱係数 | θJA / θJB / θJC / NOKJT: TBD |

インターフェイスのカウントは、mux の図を必要とします。 V1.1 は 2 つの PCIe/SATA/USB のコンボ インターフェイスおよび 1 つの PCIe/SATA のコンボ インターフェイスをリストします。 これらは3つの独立したコントローラーではなく、複数のマルチプレックス化されたPHYパスです。 ガイドでは、2つのPCIeコントローラー、2つのSATAコントローラーと3つの共有PHYについて説明します。 このシリーズの回路の記事は、コントローラマッピングに従っており、独立したポートとして代替のmux位置をカウントしません。 熱係数はTBDのままなので、熱沈着計算は発明された熱抵抗を使用しない。

## ArmSoM製品と次の手順 {#armsom-products-and-next-steps}

コンパクトなRK3572製品では、ArmSoMのゼロフォームファクタプランから始めて、ディスプレイ、ストレージ、ネットワーク、パワーインターフェイスをリストして設計ニーズを把握できます。 計画記事は、リリースされたモデル仕様や最終回路図ではありません。 利用可能なプラットフォームを選択してインターフェイスをチェックするときに、公式の製品カタログとドキュメントを使用します。

- [RK3572/ArmSoM Zero製品プラン](/ja/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM](https://www.armsom.org/category/all-products)・[ArmSoM Docs](https://docs.armsom.org/)

## このシリーズを通した読解パス {#reading-path-through-this-series}

- [RK3572データシート V1.1:仕様、インターフェイス、リビジョン変更](/ja/articles/rk3572-datasheet-v10/)
- [RK3572 ハードウェア設計:リファレンス選択からファーストボード検証まで](/ja/articles/rk3572-hardware-design-series/)
- [RK3572 最小システム:24 MHz クロック, リセット, ブートとUART 立ち上げ](/ja/articles/rk3572-minimum-system-bringup/)
- [RK3572 パワーデザイン:ドメイン、RK806-5、デュアルPMICオプション](/ja/articles/rk3572-power-domains-pmic/)
- [RK3572 DDRの設計:LPDDR4XおよびLPDDR5回路およびPCBの制約](/ja/articles/rk3572-ddr-circuit-pcb/)
- [RK3572 DDRBIN 構成: テンプレート、ADC 選択と複数のプロファイル](/ja/articles/rk3572-ddrbin-adc-configuration/)
- [RK3572 ストレージとブート: eMMC、UFS および FSPI 配線と電源](/ja/articles/rk3572-storage-boot-design/)
- [RK3572 USBとType-C:プログラミング、ロール、パワー検出](/ja/articles/rk3572-usb-typec-power-design/)
- [RK3572 PCIeとSATA:コンボPHYマルチプレックス、クロック、ルーティング](/ja/articles/rk3572-high-speed-interface-design/)
- [RK3572 ディスプレイとカメラ: HDMI、eDP、MIPI、電圧マッチング](/ja/articles/rk3572-display-camera-design/)
