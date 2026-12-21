---
title: RK3572 USBおよびタイプC:プログラミング、役割および力検出
description: RK3572 USB DRD、コンボPHY、VBUSの検出、タイプC力およびサービス アクセスを設計し、検証して下さい。
excerpt: RK3572 USB DRD、コンボPHY、VBUSの検出、タイプC力およびサービス アクセスを設計し、検証して下さい。
translation_key: rk3572-usb-typec-power-design
slug: rk3572-usb-typec-power-design
lang: ja
author: ArmSoM 編集部
category: production
products: []
tags:
- RK3572
- ハードウェア設計
- ArmSoM
date: '2026-11-19'
last_modified_at: '2026-12-01'
image: /assets/rk3572-hardware-20261119/guide-en-2-68.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572 USBの設計はデータおよび力ロールを調節しなければなりません。 Type-Cは、DP AltモードまたはUSB PDサポートの証明ではなく、コネクタ形式です。 DRDコントローラー、コンボPHY、VBUS、CCの検出およびプログラミングパスを個別にマップし、完全な外観が図れず、エンメレーションやフラッシュは行いません。

## 1. . USB3 DRDおよびコンボPHYの関係 {#1-usb3-drd-and-combo-phy-relationships}

RK3572 には 2 つの USB3 DRD パスがあります。 USB2 と パス内の SuperSpeed は、同じ HOST/DEVICE のロールを、反対のロールではなく使用しなければなりません。 コロンボPHY0はUSB3 DRD0、PCIe0 M0またはSATA0 M0を働かせることができます;PHY1はUSB3 DRD1、PCIe0 M1かSATA0 M1を役立つことができます。 異なるインタフェース名は、1つのPHYの同時使用を許可しません。

[![コロンボ PHY0 の多重交換](/assets/rk3572-hardware-20261119/guide-en-2-63.webp)](/assets/rk3572-hardware-20261119/guide-en-2-63.webp)

*Combo PHY0の多重交換*

[![USB3 DRD0の参照の関係](/assets/rk3572-hardware-20261119/guide-en-2-68.webp)](/assets/rk3572-hardware-20261119/guide-en-2-68.webp)

*USB3 DRD0 参照関係*

[![コロンボ PHY1 の多重交換](/assets/rk3572-hardware-20261119/guide-en-2-69.webp)](/assets/rk3572-hardware-20261119/guide-en-2-69.webp)

*Combo PHY1の多重交換*

[![USB3 DRD1の参照の関係](/assets/rk3572-hardware-20261119/guide-en-2-74.webp)](/assets/rk3572-hardware-20261119/guide-en-2-74.webp)

*USB3 DRD1 参照関係*

## 2. . プログラミングパスを保存 {#2-preserve-the-programming-path}

USBホスト製品でも、DRD0 DP/DM、VBUSDET、強制的なマスロムへのアクセスが必要です。 参照構成は、PCIe/SATAに割り当てられた高速PHYとUSB2 DRD0をペアリングしますが、選択されたmuxの図は、非アクティブSuperSpeed接続を保持するのではなく従わなければなりません。 スキーマとデバイスツリーの間に整数する DRD0/DRD1 をキープします。

[![USB2 DRD0およびサービス関係](/assets/rk3572-hardware-20261119/guide-en-2-75.webp)](/assets/rk3572-hardware-20261119/guide-en-2-75.webp)

※USB2 DRD0 およびサービス接続*

## 3. . VBUSDET、ID、5 V入力 {#3-vbusdet-id-and-the-5-v-input}

| アイテム | 設計要件 |
|---|---|
| ID | 内部プルアップ 約12 kΩ〜1.8 V; 保護と一致レベル |
| VBUSDET | 縦方向の40kΩ程度で、3 Vは2.7～3.3 Vを推奨。検出しきい値 >2.3 V |
| DP / DM | 2.2Ωシリーズ抵抗器 |
| 超高速TX/RX | TX: 100 nF、0201;RX:0Ω |

[![VBUS 検出の分岐器参照](/assets/rk3572-hardware-20261119/guide-en-2-76.webp)](/assets/rk3572-hardware-20261119/guide-en-2-76.webp)

*VBUS検出分岐参照*

VBUSDETに直接5 V VBUSを塗布しないでください。 ダイダー解析には、外部抵抗の2つだけでなく、内部で約40kΩのプルダウンと許容値が含まれている必要があります。 Type-C、Micro-USB、固定ホストの参照回路は異なります。 電源とロールトランジションをチェックする前に、定義されたトポロジーを選択して下さい。

## 4. . ホスト電流制限とタイプC CC検出 {#4-host-current-limiting-and-type-c-cc-detection}

[![USBホストの現在の限界参照](/assets/rk3572-hardware-20261119/guide-en-2-80.webp)](/assets/rk3572-hardware-20261119/guide-en-2-80.webp)

*USBホストの現在の限界参照*

ルートホスト 5 V 現在の制限スイッチを使用して、参照 3.3 V ドメインに対する GPIO 制御を確認します。 ガイドは22 μFと100 nFのdecouplingを与えます。 ポータブルドライブ例の大容量は、まだ急ぎ、電流制限、供給ヘッドルーム分析が必要です。 容量だけでは、大きさの供給を固定することはできません。 デュアルPMIC V1.4は、CCおよび共有アダプタ/ Type-C VDC処理用のHUSB311を使用しています。 代替GPIO検出はUSB PDではありません。

## 5. .. 一緒にESDとPCBの制約を選択します {#5-choose-esd-and-pcb-constraints-together}

[![タイプC保護参照](/assets/rk3572-hardware-20261119/guide-en-2-81.webp)](/assets/rk3572-hardware-20261119/guide-en-2-81.webp)

*C型保護基準*

| アイテム | USB 2.0 の | USB 3.xの |
|---|---|---|
| 差分インピーダンス | 90 Ω ±10% | 90 Ω ±10% |
| 対面スキュー | <3 ps / 20 mil | <1 ps / 6 mil |
| タイトル | <6 インチ | <6 インチ |
| 信号ビアス | プレッダー ≤4、最高 6 | ≤2 |
| 保護容量はここに使用しました | ≤1 pF | ≤0.2 pF |

回路の章は、USB2 および SuperSpeed 用の ≤0.25 pF の ≤3 pF の ESD 限界を与えます。PCB の章はより堅い ≤1 pF および ≤0.2 pF 限界を使用します。 この記事では、より厳しい値を使用して差を記録します。 実際の保護装置Sパラメータと全チャネル損失を確認します。 スーパースピードペアと連続参照面の4Wクリアランスを少なくともチェックしてください。

## 6. .. 1つの列を超えた検証 {#6-validate-beyond-one-enumeration}

USB2とSuperSpeedを別々にテストし、コネクタの向き、ホスト/デバイス遷移、コールドブート、ホットプラグ、ショートサーキットの電流制限、再開およびマスクロームフラッシュで取り付けられたデバイス。 録音ケーブル、周辺機器、BSP、デバイスツリーバージョン。 USB2専用操作では、PHY選択、SuperSpeedパスとオリエンテーション切り替えをチェックしてください。 列挙なし、VBUSDET、CC/ID、DP/DM、パワーで起動します。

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
